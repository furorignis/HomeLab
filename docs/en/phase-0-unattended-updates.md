# Phase 0.8 – Unattended updates for the router and the host

*29 November – 1 December 2026 · [Versione italiana](../it/phase-0-unattended-updates.md)*

**TL;DR** – The Proxmox host and the OPNsense router that runs on it now update themselves every Sunday at 07:00. Before anything changes there is a protected backup of the router, a set of checks that refuse to start when something is already wrong, and a Telegram message when the run starts and when it ends. Nothing is rolled back automatically: when a step fails, the run stops before touching the next layer and sends the exact restore command. A daily check reports security updates for the host and known vulnerabilities in the router's packages. The first real run updated both in 8 minutes, with two outages of about a minute. Along the way: an HTTP 400 caused by one header, a reboot that would have been misread as a failure, and a parser that refused to say "all clear" when it did not understand the answer.

## How an update run works

```mermaid
flowchart TD
  T["Sunday 07:00 timer<br/>or by hand"] --> PF{"Pre-flight checks<br/>router VM, internet, backup disk,<br/>no backup running, apt sane"}
  PF -->|"a check fails"| BL["Stop, nothing changed<br/>Telegram: why"]
  PF -->|"nothing to update"| Q["Silent"]
  PF -->|"ok"| BK["Protected backup of the router VM<br/>checked with zstd -t"]
  BK --> OPN["OPNsense update through the API<br/>(major: 30 days after first seen)"]
  OPN --> W["Wait for the router to go down,<br/>then for new version and internet"]
  W -->|"not back, or same version"| STOP["Stop before the host<br/>Telegram: restore command"]
  W -->|"ok"| APT["Proxmox full-upgrade"]
  APT --> K{"New kernel?"}
  K -->|"no"| R["Final report"]
  K -->|"yes"| RB["Note on disk, reboot"]
  RB --> V["Verification at boot<br/>final report"]
```

## Choosing the approach

The host is also the home router, so a failed update does not mean "a service is down": it means "the house has no internet", possibly while nobody is at home.

- **Three levels, decided first.** (1) Know that updates exist: the Monday summary now lists OPNsense next to Proxmox. (2) One command that does everything safely, with a person present. (3) Only then the same command on a timer. The timer adds no new logic: it runs code that had already done a real update.
- **A time window instead of remote access.** There is no VPN yet, so the run happens on Sunday at 07:00, shortly before I am usually up and at home: if something breaks I fix it the same morning, if nothing breaks nobody notices. If the server is off at that time the run is skipped (`Persistent=false`) instead of starting later at an unpredictable moment.
- **Minor versions every week, major versions after 30 days.** OPNsense ships two major versions a year, and the first release usually gets fixes in the following weeks. A major version is recorded the first time it is seen and upgraded automatically 30 days later, only when no minor update is pending. Proxmox major releases need a repository change and their own checklist: the script never attempts them.
- **Not the router's own auto-update.** OPNsense's scheduled tasks had no firmware job (checked in its configuration), and an update started by the firewall itself could not take a backup of its own VM first.
- **A second API user.** Reading the firmware status needs the *System: Firmware* privilege, which also allows updates and reboots; there is no read-only variant. Instead of extending the monitoring user, whose key is used every minute, the updates have their own user and key. Each key does one job, and the damage of a leaked key stays limited.

## What I built and why

- **`opnsense-updates`** talks to the OPNsense firmware API: a check that prints one line (or JSON for other scripts), `--run update|upgrade` to start an update and follow it, `--audit` for `pkg audit`. Python with `urllib`, so the key never appears in the arguments of a process.
- **`homelab-update`** is the maintenance run. Pre-flight checks can block it: single instance, router VM running, ping and DNS, backup disk mounted with room for two backups, no backup or restore task, OPNsense answering, `apt` not wanting to remove packages. Then: protected backup of the router VM checked with `zstd -t`; OPNsense update through the API; wait for the router to go down and come back with a new version and working internet; `apt full-upgrade` on the host, keeping the existing configuration files; reboot only for a new kernel. `--dry-run` shows the plan and changes nothing.
- **The verification after the reboot** is a systemd unit that runs only if the script left a note before rebooting, after the VMs have started, and sends the final report.
- **`homelab-security-check`** runs every day: upgrades pending from Debian-Security on the host, `pkg audit` on the router and, when something is vulnerable, whether an update is out. It writes only when something changes, and it skips its run while an update holds the lock, because an audit would replace the firmware log that the update is following.
- **Protected backups, but not forever.** Without protection the nightly pruning would delete the last backup of the old version after about a week; with protection alone they would pile up. The script keeps only its two newest protected backups and never touches the ones protected by hand.

## What went wrong and how I fixed it

- **HTTP 400 on every status call.** The first version sent `Content-Type: application/json` with every request. OPNsense then tries to read a JSON body, and a `GET` has none. The run failed after exactly 3 seconds, which pointed at the first poll after the `POST`. The header now goes only with requests that have a body, and every error message names the call that failed.
- **A reboot that looked like a failure.** When OPNsense finishes an update it announces a reboot, but the network stays up for a few more seconds. Reading the version right away would return the old one and stop the run with a false failure. The script waits for the router to disappear from the management bridge before waiting for it to come back. Found while designing it, confirmed by the first real run: down at 23:54:58, back at 23:56:13 with the new version.
- **A parser that did not understand the answer.** On OPNsense 26.7, `pkg audit` printed "2 problem(s) in 2 package(s) found", not the wording the parser expected. Since an unrecognised summary is an error by design, the check reported "result not recognised" instead of "no vulnerabilities". One optional word in a regular expression fixed it.
- **An empty search is not an answer.** Looking for OPNsense's scheduled tasks in its configuration returned nothing, although at least one task existed: the XML tag carried attributes and my pattern did not allow them. The corrected search showed one task and no firmware job.
- **A unit that would never have run.** The verification service was installed but `disabled`: `install.sh` enables an explicit list of units, not everything it installs. Caught by checking `is-enabled` before relying on it; the unit is now in the list.

## How it was verified

| Test | Result |
|---|---|
| Real run, 30 November 2026 | OPNsense 26.7.9_3 → 26.7.10p1 (46 packages), 43 host packages (7 from Debian-Security, Proxmox VE 9.2 → 9.3), kernel 7.0.14-31: 8 minutes in all |
| Internet during the run | router reboot about 1 minute; host online again 50 s after boot |
| Verification at boot, real reboot with a test note | started the same second the VMs finished starting; report sent, note removed |
| Unattended run with the backup disk unmounted | stopped, reason sent, nothing changed |
| Unattended run with nothing to update | silent |
| Major version, simulated (`--dry-run` only) | seen today: date of the automatic upgrade; seen 31 days ago: in the plan |
| Second instance; security check during an update | refused; skipped |
| Missing key file, unreachable API | an explanatory line, never a crash |

## Still open

- **The first major upgrade has not happened yet.** The waits are generous on purpose (30 minutes for internet), and I plan to run the first one by hand with `--major` to watch it.
- **Two packages on the router with known vulnerabilities** (`python313`, `zstd`) and no fix released on 1 December 2026; the daily check will say when an update is out.
- **No rollback for the host.** It runs on ext4 without snapshots: a broken host update means the emergency procedure.
- **`install.sh` enables the update timers on every host**, while the scripts assume the router VM on the same machine: to be made conditional before a second server.
- **Too many SSH login notices** during working sessions, one per command: to be grouped.
- Old kernels pile up in `/boot`; whether to add `apt autoremove` is still to be decided.

## Skills

Patch management and change automation · pre-flight checks and failing safe · backup before change and restore planning · REST API integration with least privilege · vulnerability management (`pkg audit`, Debian security updates) · systemd units and timers · testing with simulated faults · operational documentation

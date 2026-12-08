# Miniserver scripts: alerts and updates

Health checks, Telegram alerts and unattended updates for the Proxmox VE host
that also runs the home router (OPNsense as a VM). Everything here runs on the
host as root, from `/usr/local/bin` and systemd units.

## What it does

| Component | Trigger | Purpose |
|---|---|---|
| `tg-notify` | called by the others | Sends `[hostname] message` to a Telegram bot. |
| `homelab-check` | `homelab-check.timer`, every 5 min | Proxmox storage state and usage, root disk of running containers, LVM thin pool, SMART, disk temperatures, failed systemd units. |
| `opnsense-check` | `opnsense-check.timer`, every minute | Router VM running, OPNsense API, PPPoE session, WAN gateway status from dpinger, public IP changes. |
| `homelab-weekly` | `homelab-weekly.timer`, Mondays 09:00 | Summary: uptime, kernel, pending Proxmox and OPNsense updates, storage, NAS usage and free space, container disks, disks, failed units. |
| `homelab-boot-notify` | `homelab-boot-notify.service`, at boot | Boot notice, with how long internet took to come back. |
| `ssh-login-notify` | PAM (`pam_exec`) | Notice for every SSH login: user and source address. |
| `opnsense-updates` | called by the others | OPNsense firmware through its API: check for updates (`--json` for scripts), run an update or a major upgrade (`--run`), security audit with `pkg audit` (`--audit`). |
| `homelab-update` | by hand, or `homelab-update-auto.timer`, Sundays 07:00 | Maintenance run: pre-flight checks, protected backup of the router VM, OPNsense update, Proxmox `full-upgrade`, reboot only for a new kernel. |
| `homelab-update-verify.service` | at boot, only after a reboot made by `homelab-update` | Checks router VM, internet, OPNsense API, running kernel and failed units, then sends the final report. |
| `homelab-security-check` | `homelab-security-check.timer`, daily 17:27 | Upgrades pending from Debian-Security on the host; known vulnerabilities in OPNsense packages and whether an update is out. |

## Design choices

- **Alerts on state changes only.** Each open problem is a file in the state directory: one ⚠️ when it appears, one ✅ when it clears, nothing in between. The state is updated only after Telegram has accepted the message, so a failed send is retried on the next run.
- **Two levels for disk space, with a margin.** Storages and container root disks alert at 85 % (⚠️) and again at 95 % (🔴, act now); messages give the free space in GiB and what the storage holds. An open alert clears only 2 points below its threshold, so usage hovering around it does not send an alert every five minutes.
- **Outages survive the loss of internet.** When the router is down the host cannot reach Telegram: `opnsense-check` saves the outage at once and, as soon as it can, sends cause, time windows and duration.
- **Honest outage times.** A check runs every minute, so the start is only known to lie between the last check that passed and the first that failed: the alert reports that window, not a single time. While the outage lasts the run checks again every 10 s. It ends only when OPNsense looks fine *and* the host itself reaches internet over HTTPS (DNS through Unbound, then `deb.debian.org` or `download.proxmox.com`, sites the host already uses for updates). The end is saved before Telegram is tried, so a failed send does not stretch the duration, which is reported as a range.
- **Secrets stay in `/etc/homelab/`.** Bot token, chat ID and the OPNsense API keys live in `*.env` files (mode 600) on the host; this repository only has empty examples. Credentials reach `curl` through a config on stdin (`-K -`), never as arguments, so they do not show up in the process list; `opnsense-updates` keeps them inside Python (`urllib`) and starts no other process with them.
- **Least privilege for the router API.** A dedicated OPNsense user with only the two privileges the checks need, reached over an isolated management bridge (`vmbr1`) with no physical port.
- **No public IP on disk.** Only its SHA-256 hash is stored to detect changes; messages never contain it.
- **Messages in Italian, code in English.** The alerts are read by the owner on a phone.

### Updates

- **One key per purpose.** The OPNsense privilege that reads the firmware status (*System: Firmware*) can also update and reboot the router, and there is no read-only variant. It belongs to a second API user with its own key (`opnsense-update.env`); the key used every minute by `opnsense-check` stays limited to gateways and interfaces.
- **Unattended, never blind.** Every run starts with checks that block it: single instance (`flock`), router VM running, ping and DNS, backup storage mounted with room for two VM backups, no backup or restore task, OPNsense API answering, and `apt` not wanting to remove packages (the classic sign of a broken Proxmox repository setup). An unattended run that is blocked reports why and changes nothing.
- **Backup before touching the router.** A `vzdump` of the OPNsense VM, checked with `zstd -t` and marked protected, so the nightly pruning cannot delete the last copy of the old version; only the two newest protected by the script stay protected.
- **Router first, host second.** If OPNsense does not come back with a new version and working internet, the run stops before the host is touched.
- **No automatic rollback.** Restoring the VM deletes its current disk first, and the cause may be elsewhere (a provider outage, PPPoE): the run stops and the message carries the exact restore command, so the decision stays with a person.
- **Waiting for a reboot the right way.** When OPNsense announces a reboot the network stays up for a few more seconds: the script waits for it to go down (ping on the management bridge) before waiting for it to come back, or it would read the old version and report a failure.
- **Major versions wait 30 days.** An OPNsense major version is upgraded automatically only 30 days after it was first seen, when fixes for the first release are out, and only with no minor update pending; `homelab-update --major` does it earlier. Proxmox major releases are never done here: they need a repository change and their own checklist, not a `full-upgrade`.
- **Unknown output is never "all clear".** If the `pkg audit` summary cannot be parsed, the check reports an error. On OPNsense 26.7 the wording was not the one the parser expected, and its first version reported an error instead of no vulnerabilities.
- **Updates and audits do not overlap.** `homelab-security-check` skips its run while `homelab-update` holds the lock: an audit would replace the firmware log that the update is following.

## Layout

```
bin/        scripts, installed to /usr/local/bin
systemd/    units, installed to /etc/systemd/system
env/        empty examples for /etc/homelab/*.env
pam/        line to add to /etc/pam.d/sshd
install.sh  installs or checks all of the above
```

State and logs on the host: `/var/lib/homelab-check/`, `/var/lib/opnsense-check/`, `/var/lib/homelab-update/` (verify note, first sighting of a major version), `/var/lib/homelab-security-check/`, `/var/log/homelab-update/` (one log per run, kept for a year). All mode 700.

## Installation

On the host, as root:

1. Create `/etc/homelab/telegram.env` (and `opnsense.env` where an OPNsense VM is monitored, `opnsense-update.env` where it is also updated) from `env/`, then `chmod 600` them.
2. Run `./install.sh`. It installs only new or changed files, reloads systemd, restarts changed timers and enables them; `opnsense-check.timer` only where `opnsense.env` exists. It never touches secrets or PAM.
3. For SSH login alerts, append the line in `pam/sshd.snippet` to `/etc/pam.d/sshd` (keep a backup of the original).

From a workstation, without leaving files on the host:

```sh
tar -C scripts/miniserver -cf - bin systemd install.sh |
  ssh miniserver 'd=$(mktemp -d); tar -C "$d" --no-same-owner -xf -; "$d/install.sh"; rc=$?; rm -rf "$d"; exit $rc'
```

`./install.sh --check` only reports differences between this directory and the host (exit 1 if any). The repository is the source of truth: nothing is edited on the server directly.

## Updating by hand

```sh
ssh miniserver homelab-update --dry-run      # checks and plan, nothing changed
ssh miniserver 'systemd-run --unit=homelab-update-run --collect /usr/local/bin/homelab-update --yes'
ssh miniserver 'tail -n +1 -F "$(ls -1t /var/log/homelab-update/*-run.log | head -n 1)"'
```

`systemd-run` keeps the update running if the SSH session drops (a dropped session would kill a script started from it, possibly in the middle of `apt`). `Ctrl+C` stops only the log view. Without `--yes`, `homelab-update` asks for confirmation after showing the plan.

## Testing

Each change in the history was tested on the host before and after. Checks that can be repeated:

- **Outage simulation**, without touching the router or the real state:
  `t=$(mktemp -d); OPNSENSE_CHECK_STATE=$t opnsense-check` records a passing check; `OPNSENSE_CHECK_STATE=$t OPNSENSE_CHECK_VMID=999 OPNSENSE_CHECK_MAX_RUN=1 opnsense-check` reports a stopped VM and sends a real alert with the start window; `OPNSENSE_CHECK_STATE=$t opnsense-check` then sends the recovery with start and end windows and the duration range. Remove `$t` afterwards.
- **Router fine, internet not:** during an open simulated outage, `OPNSENSE_CHECK_STATE=$t OPNSENSE_CHECK_PROBE=https://192.0.2.1 OPNSENSE_CHECK_MAX_RUN=1 opnsense-check` must keep the outage open (`192.0.2.1` is a documentation address that never answers).
- **Space alerts**, without filling a disk or touching the real state: `t=$(mktemp -d)`, then `HOMELAB_CHECK_STATE=$t HOMELAB_CHECK_WARN_PCT=<w> HOMELAB_CHECK_CRIT_PCT=<c> homelab-check` with thresholds just below the current usage of a storage or container (⚠️ and 🔴), the same run again (no duplicates), thresholds raised by 1 point (still open: margin), then above usage + 2 (✅). Remove `$t` afterwards.
- **Failed unit:** `systemd-run --unit=test-fail --property=Type=oneshot /bin/false`, run `homelab-check` (alert), then `systemctl reset-failed test-fail.service` and run it again (recovery).
- **Secrets out of the process list:** put a wrapper named `curl` first in `PATH` that checks its own arguments for the token and then calls the real `curl`.
- **Blocked update:** unmount the backup storage and run `homelab-update --auto`: it stops, reports the reason on Telegram and changes nothing. Mount it again.
- **Major version rule**, only possible with `--dry-run` (the hook is ignored otherwise): `HOMELAB_UPDATE_FAKE_MAJOR=27.1 homelab-update --dry-run` shows the date of the automatic upgrade; with `27.1 <epoch of 31 days ago>` in `/var/lib/homelab-update/major-seen` the upgrade appears in the plan. Delete that file afterwards.
- **Verify at boot:** write a test note (`START=<epoch>`, `OPN_FROM=TEST`, `OPN_TO=`, `PKGS=0`, `ARCHIVE=test`) to `/var/lib/homelab-update/verify-pending` and reboot: the report arrives by itself and the note is removed.
- **No overlap:** `flock /run/homelab-update.lock sleep 5 &` and then `homelab-security-check` must skip its run.

## Requirements

Proxmox VE (`pvesm`, `qm`, `lvs`, `vzdump`, `pvesh`), `smartmontools`, `curl`, `python3`, `zstd`, a Telegram bot, and for the update scripts an OPNsense API user with only the *System: Firmware* privilege.

## Known limits

- While internet is down nothing can be sent: the outage alert and the recovery arrive together when it comes back.
- A crash of `homelab-check` itself cannot be reported by it: it appears in the weekly summary under failed units.
- An update takes internet down twice for about a minute (router reboot, then host reboot for a new kernel); longer for an OPNsense major version. A start message with no final report means the run stopped where nothing could be sent: the log is in `/var/log/homelab-update/`.
- The Proxmox host has no rollback: it runs on ext4 without snapshots, so a broken host update means the emergency procedure.
- The OPNsense API says that an update is available, not whether it fixes the packages flagged by `pkg audit`.
- `homelab-update` and `homelab-security-check` assume the router VM (VMID 100) on the same host, but `install.sh` enables their timers on every host: to be made conditional before installing on a second server.

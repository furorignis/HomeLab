# Phase 3 – Cut-over: OPNsense becomes the home router

*24–25 October 2026, restore test 9 November 2026, alert fix 3 December 2026 · [Versione italiana](../it/phase-3-cutover.md)*

**TL;DR** – The fibre line moved from the old router to OPNsense in one afternoon, one unknown at a time, with the old router left untouched as the way back. Everything was then verified (DHCP, DNS, MTU, Wi-Fi, a full reboot), the router got real gateway monitoring and Telegram alerts through a least-privilege API user, and its configuration was backed up encrypted. Two weeks later the router VM was restored in place from a fresh backup: the house was offline for under two minutes.

## Final layout

```mermaid
flowchart LR
  ONT["Fibre ONT"] -->|"PPPoE over VLAN 835"| WAN
  subgraph host["Proxmox host"]
    subgraph vm["VM 100 · OPNsense"]
      WAN["igc0 · vlan01 · pppoe0<br/>WAN"]
      LAN["igc1 · LAN<br/>192.168.178.1/24"]
      MGMT["vtnet0 · MGMT<br/>10.99.0.1/24"]
    end
    BR["vmbr1 · isolated bridge<br/>emergency access"]
    HN["onboard NIC · vmbr0<br/>host 192.168.178.3"]
  end
  MGMT --- BR
  LAN --- SW["Switch .2"]
  HN --- SW
  SW --- PC["Workstation .10"]
  SW --- PR["Printer .4"]
  SW --- AP["FRITZ!Box as access point .5<br/>Wi-Fi only, DHCP off"]
  AP -.- WL["Phones and laptops<br/>DHCP .100–.254"]
```

## The plan: one unknown at a time

1. The old router was left **unchanged and switched off** during the cut-over: going back meant moving one cable.
2. **PPPoE first**, the only thing the lab could not test: the prepared `pppoe0` device was assigned to the WAN, and the session checked (address, gateway, internet) before anything else changed.
3. **Then the LAN**: renumbered from the lab subnet to `192.168.178.1/24`, DHCP pool `.100–.254`, workstation reservation, lease raised from about an hour to one day.
4. **The old router came back** only as an access point, configured in isolation first (below).

## What I built and why

- **Fibre straight into the firewall.** The ONT connects to OPNsense's WAN port, and PPPoE runs over VLAN 835 on that port. The physical port is assigned as an interface with no address (`WANPHY`): a VLAN only comes up if its parent device is enabled.
- **The old router as a plain access point.** FRITZ!Box in "IP client" mode with a fixed address (`.5`), DHCP and NAT off, IPv6 off, uplink on one of its LAN ports. It does Wi-Fi on two bands and nothing else.
- **Management outside the router's path.** The host's onboard NIC goes straight to the switch with a fixed address, so Proxmox stays reachable with OPNsense off; the isolated management bridge stays as an emergency route to the router's GUI.
- **IPv6 deliberately off for now.** Doing it properly doubles firewall rules, DNS filtering, VPN and IDS analysis, and one wrong rule can expose devices to the internet. It gets its own phase.

## What went wrong and how I fixed it

**Two DHCP servers is one too many, so I proved there was only one.** The FRITZ!Box was configured as an access point on an isolated cable, with my workstation on a temporary profile without a default route and internet from a phone hotspot. Before plugging it into the LAN I checked that its DHCP server was off with `nmap --script broadcast-dhcp-discover` (no answer). After the cut-over, the same test on the LAN gets exactly one offer, from OPNsense.

**The address I had planned was taken.** I meant to put the access point on `.4`. Pings to `.4` came back with two different TTLs, 64 and 255: two devices were answering. The web page on `.4` was the printer's, which had a static address set on the device itself, invisible in any DHCP table. The access point went to `.5`, and before assigning a static address I now scan the LAN with `arp-scan`, which flags duplicates.

**The boot notice that never arrived.** After the cut-over, the host's "back online" Telegram message failed on every reboot: it ran once at boot, but internet now comes from a VM on the same host, which isn't up yet. The notice now retries every 15 s for up to 15 minutes without holding up the boot, and reports how long internet took to come back (57 s on the test reboot).

**A green light that measured nothing.** The WAN gateway showed as online, but its monitoring was disabled: the icon wasn't measuring anything. I enabled `dpinger` towards a public resolver (`9.9.9.9`) rather than the PPPoE peer, which may not answer pings and only proves the first hop. With a single WAN, gateway switching stays off, so a false "down" can never change routing.

**API privileges that didn't stick.** For the alerts I created a dedicated OPNsense API user with only two privileges (gateway status, interface status). Set from the user form they were not saved, and the API kept answering `403`; assigned from the privileges page they worked, confirmed in `config.xml`. The status codes told the story: `302` (redirect to the login page) without credentials, `403` with credentials but without the privilege.

## How it was verified

- `192.168.178.1` answers with the MAC of the LAN port passed through to the VM;
- exactly one DHCP offer on the LAN, from OPNsense (domain `home.arpa`, one-day lease);
- the WAN has a public address and the provider's gateway;
- **MTU 1492** (PPPoE): `ping -M do -s 1464 1.1.1.1` passes, and with 1465 OPNsense answers "mtu = 1492";
- HTTPS and DNS from the workstation; package updates and a Telegram message from the host;
- Wi-Fi on 2.4 and 5 GHz from two phones and a laptop, all with addresses from `.100` up and gateway and DNS on `.1`;
- full reboot of the host: OPNsense comes back by itself, PPPoE reconnects, internet 57 s after boot.

## After the cut-over

- **Router alerts on Telegram** (`opnsense-check`, see [`scripts/miniserver/`](../../scripts/miniserver/)): VM stopped, API silent, PPPoE down, gateway down or degraded, public IP changed. As soon as internet is back, an outage is reported with a window for its start and for its end, and its duration as a range (see below).
- **Backups:** OPNsense configuration exported **encrypted**, and the old unencrypted lab export, with the PPPoE credentials in clear, deleted; access-point configuration exported; a *protected* VM backup as a fixed restore point; a second copy of these files on the host's backup disk, verified with SHA-256.
- **Runbook** extended to the router: no internet, DNS only, DHCP, PPPoE, broken configuration, VM restore, VM lost with no usable backup, access point reset. After a reset it would come back as a router with DHCP on `.1`, OPNsense's address: unplug it first.

## In-place restore test (9 November 2026)

Phase 2 had restored the router VM only to a copy that was never started, because the two passed-through NICs cannot serve two VMs. The real test is replacing the live router with its backup, which takes the whole house offline, so I did it on purpose, at a chosen time, with every command and every fallback written down beforehand: during the outage there is no internet to look anything up.

1. **A fresh backup**, taken with the VM running like the nightly job (730 MB, 10 s), checked with `zstd -t` and with its notes set. Not the protected backup: it predates an OPNsense update and would have rolled the router back a version.
2. **The VM configuration saved** to a file, to compare after the restore.
3. **One command** on the host: clean shutdown, `qmrestore --force 1`, start, `diff` of the configuration, with `set -e` so a failed shutdown would stop everything before touching the disks.
4. **One check loop** on the workstation: wait for internet, then ping, a blocked and an allowed domain through the router's DNS, and HTTPS.

| | Time |
|---|---|
| Router shut down | 22:44:21 |
| VM restored and started | 22:44:46 (restore about 20 s) |
| Host back on internet (recovery alert sent) | by 22:45:37 |
| Internet back on the workstation | about 22:46 |

The configuration differed only in `vmgenid`, regenerated on restore; passthrough mappings, autostart order and the serial console were identical. DNS filtering, DHCP leases and the PPPoE session came back by themselves, because they all live on the VM's disk. The SSH session to the host never dropped: management really is outside the router's path.

**What I learned:**

- **`qmrestore --force` deletes the old disks before writing the new ones.** With a corrupted archive there would be no VM left, so the runbook now says: check the archive first, and keep a second backup to fall back on.
- **The backup does not freeze the filesystem** (no guest agent in OPNsense): it is the equivalent of pulling the power. The restore proves that is enough for this VM.
- **The alert looked wrong, but the weaker measurement was mine.** Telegram said 1 min 4 s, and I first compared it with "about 1 min 45 s" seen from the workstation. Rereading the journal on 3 December told another story: the first failing check started within about 15 s of the shutdown, and the recovery alert went out during the check that ended at 22:45:37, so the host was back on internet by then: at most about 1 min 16 s. The 1 min 45 s came from watching the workstation minute by minute.
- **The alert was still imprecise by design.** With one check a minute the start could be up to about a minute late, and so could the end; a failed Telegram send also moved the end forward on every retry. Fixed in `opnsense-check` (3 December 2026): the start is a window between the last passing and the first failing check; during an outage the host checks every 10 s; the outage ends only when the host itself reaches internet over HTTPS; the end is saved before Telegram is tried; the duration is a range. Tested before and after with a simulated outage on a temporary state directory, including the case where OPNsense looks fine but internet does not work.

## Still open

- **IPv6** (own phase) and **VPN** (Phase 5): the public IP is dynamic, so DDNS comes with the VPN. DNS filtering is done: [Phase 4](phase-4-dns-filter.md).

## Skills

Change management and rollback planning · disaster-recovery testing · PPPoE over VLAN · DHCP and addressing on a live network · network troubleshooting (TTL, ARP, MTU) · monitoring and least-privilege API access

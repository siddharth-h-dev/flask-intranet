---
homelable: 1
title: Hydra Master
device: a4810c72-8a86-481b-8614-47a951f43880
type: proxmox
tags: []
criticality: medium
review_every: 6m
created: 2026-12-26
---

# Hydra Master

> _A host for Personal and Dev VMs. The name originated from an old project for privacy on the internet._

## Device Information

| | |
|---|---|
| Type | proxmox |
| Vendor / Model | Tower Business PC - Frankenstined |
| Hostname | hydra-master.flask.dedyn.io |
| IP | 10.1.10.75 |
| MAC | — |
| IEEE | — |
| OS | proxmox |
| First discovered | 2026-12-26 (arp, canvas) |
| Status check | `ping` → `10.1.10.75` |

### Hardware

| CPU | RAM | Disk |
|---|---|---|
| i5-3570 | 16GB DDR3 | 500GB SSD, 1TB HDD |

## Services

### SSH — `22/tcp`

- **Category** — remote
- **Purpose** — _…_
- **Credentials** — _…_ _(where they are kept — never the secret itself)_
- **Depends on** — _…_

### Proxmox VE — `8006/tcp`

- **URL** — <http://10.1.10.75:8006>
- **Category** — hypervisor
- **Purpose** — _…_
- **Credentials** —_…_
- **Depends on** — _…_

## Network

- **Subnet / VLAN** — 10.1.10.0/24
- **Connected to** — `Firegate Dev VM`, `Omada (TP-LINK) ES208G`, `Personal VM (Arch Linux)`
- **DNS names** — _…_
- **Firewall / exposure** — _…_
- **Reverse proxy** — _…_

### Physical location


Rack **Back Space**, U1–U10, 4/12 wide.

## Configuration

_How it is set up, where the config lives, what is not default, and what
would be needed to rebuild it from scratch._

## Operations

### Start / stop

Check if PSU switch is I for "I am on", then press power button.

### Backup

THis IS the backup machine. For its own stuff, backup to itself is automatic.

### Update procedure

Web GUI

### Monitoring and alerts

_…_

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| _…_ | _…_ | _…_ |

## Dependencies

- **Depends on** — [[600VA UPS]] for power. [[JioFiber Home Gateway]], [[Powerhouse]] and [[Omada (TP-LINK) ES208G]] for internet.
- **Used by** — Me

## Changelog

| Date | Change |
|---|---|
| 2026-12-26 | Document created |

## Notes

_Anything worth remembering about this device._

---
homelable: 1
title: Jellyfin Media Server
device: b5845a1d-4443-4cdb-8491-81307262e283
type: lxc
tags: []
criticality: medium
review_every: 6m
created: 2026-12-26
---

# Jellyfin Media Server

> _One line: what this device is for. Replace this quote._

## Device Information

| | |
|---|---|
| Type | lxc |
| Vendor / Model | — |
| Hostname | jellyfin-media1 |
| IP | 10.1.10.15 |
| MAC | — |
| IEEE | — |
| OS | — |
| First discovered | 2026-12-26 (arp, canvas) |
| Status check | `ping` → `10.1.10.15` |

### Hardware

| CPU | RAM | Disk |
|---|---|---|
| — | — | — |

## Services

### Jellyfin — `8096/tcp`

- **URL** — <http://media.flask.dedyn.io>
- **Purpose** — _…_
- **Credentials** — _…_ _(where they are kept — never the secret itself)_
- **Depends on** — _…_

## Network

- **Subnet / VLAN** — 10.1.10.0/24
- **Connected to** — `OPNSense`
- **DNS names** — _…_
- **Firewall / exposure** — _…_
- **Reverse proxy** — _…_

## Configuration

_How it is set up, where the config lives, what is not default, and what
would be needed to rebuild it from scratch._

## Operations

### Start / stop

_…_

### Backup

_…_

### Update procedure

Use *update* command

### Monitoring and alerts

_…_

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| _…_ | _…_ | _…_ |

## Dependencies

- **Depends on** — _…_
- **Used by** — _…_

## Changelog

| Date | Change |
|---|---|
| 2026-12-26 | Document created |

## Notes

_Anything worth remembering about this device._

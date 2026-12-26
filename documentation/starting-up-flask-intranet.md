---
homelable: 1
title: Starting up Flask Intranet
template: runbook
tags: []
created: 2026-12-26
---

# Starting up Flask Intranet

## Trigger

_…_

## Preconditions
- [[600VA UPS]] should be running.
- For internet connectivity, [[JioFiber Home Gateway]] should be running.

## Steps

1. Connect the power cables of [[Powerhouse]], [[Omada (TP-LINK) ES208G]] and [[TP-LINK Archer C6]]. Everything should start automatically.
2. Wait for Powerhouse to boot to login screen.

### Unlocking encrypted drive
1. Login with user admin.
2. Open terminal and type *sudo /root/files.sh*
3. Enter admin password for sudo permissions.
4. Enter encryption key to unlock drive.

## Verification

1. Login with user admin.
2. Open Firefox ESR.
3. Go to localhost:8006
4. Login with root.
5. Check if all containers and VMs (Except [[Jellyfin Media Server]] and [[SMB Server]] if encrypted drive is not unlocked) are running.

## Rollback

If Powerhouse somehow breaks, follow these steps:-
1. Install Proxmox VE
2. Setup network to the previous config.
3. Do other config.
4. Backup VMs, LXCs and data from [[Hydra Master]]

## Escalation

_…_

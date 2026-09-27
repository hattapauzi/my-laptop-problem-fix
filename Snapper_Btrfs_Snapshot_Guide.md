# Snapper Btrfs Snapshot Guide

Date: 2026-09-27
System: CachyOS, Btrfs, Limine, snapper + snap-pac

## Overview

This machine uses Snapper to snapshot the **root subvolume `@` only**. Snapshots are created automatically around **pacman** transactions, not on a clock. Rollback is through **Limine** snapshot boot entries (`limine-snapper-sync`), restore method `replace`.

`/home` (`@home`) is a separate subvolume and is **not** snapshotted. Snapper here is for “an update broke the OS,” not for recovering user files.

Related: [Hibernation Configuration Guide](./Hibernation_Configuration_Guide.md) — the swapfile must live on `@swap`, not on `@`, or Snapper cannot create snapshots.

## Layout

Btrfs UUID: `8efc9d88-2fc9-47f9-9496-2efa0f934be6`  
Default subvolume: FS_TREE (ID 5). Boot uses `rootflags=subvol=/@`.

| Mount | Subvolume | In root snapshots? |
|-------|-----------|--------------------|
| `/` | `@` | yes (this is what Snapper snapshots) |
| `/home` | `@home` | no |
| `/root` | `@root` | no |
| `/srv` | `@srv` | no |
| `/var/cache` | `@cache` | no |
| `/var/tmp` | `@tmp` | no |
| `/var/log` | `@log` | no |
| `/swap` | `@swap` | no (required — active swapfile blocks snapshots of its subvolume) |
| `/tmp` | tmpfs | no |
| `/boot` | FAT32 ESP | no |

Snapper store: nested `@/.snapshots` (not in fstab). Config name: `root` → `SUBVOLUME="/"`.

## Why snapshots were broken (May–Sep 2026)

On **2026-05-19** a 32G swapfile was created at `/swapfile` **on `@`**. Btrfs refuses to snapshot a subvolume that has an active swapfile:

```text
BTRFS warning: cannot snapshot subvolume with active swapfile
Creating snapshot failed.
```

snap-pac still ran (pacman.log shows `==> root:` with an empty number). Last successful numbered snapshot was **#136** on 2026-05-17. Cleanup later deleted those; only installer snapshot **#6** survived (no cleanup algorithm, `important=yes`).

**Fix (2026-09-27):** move swap to sibling subvolume `@swap`, mounted at `/swap`. Snapshots of `@` work again. Hibernation still uses the 32G file. zram stays as high-priority runtime swap.

Do not put an active swapfile back on `@`.

## How snapshots are created

**Only via snap-pac** (pacman alpm hooks):

- `05-snap-pac-pre.hook` → pre snapshot
- `zz-snap-pac-post.hook` → post snapshot (paired)

Covers install, upgrade, and remove. Cleanup algorithm: `number`.

Skip one transaction:

```bash
SNAP_PAC_SKIP=1 pacman -Syu
```

Config: `/etc/snap-pac.ini` (defaults; only `root` is snapshotted).

**Not used:**

- `TIMELINE_CREATE=no` — no hourly/daily snapshots
- `snapper-timeline.timer` — disabled
- `snapper-boot.timer` — disabled
- `/etc/cron.hourly/snapper` — present but cronie is not installed
- No snapper config for `home`
- `snapper-backup` / `snbk` — not configured

Manual snapshot before risky non-pacman work:

```bash
sudo snapper -c root create -d "before messing with X"
```

## Retention (what we keep)

In `/etc/snapper/configs/root` (set 2026-09-27):

| Key | Value | Meaning |
|-----|-------|---------|
| `NUMBER_LIMIT` | `20` | keep ≤ 20 snapshots with cleanup `number` (~10 pacman pre/post pairs) |
| `NUMBER_LIMIT_IMPORTANT` | `5` | extra cap for `important=yes` numbered snapshots |
| `NUMBER_MIN_AGE` | `1800` | 30 minutes before cleanup may delete |
| `EMPTY_PRE_POST_CLEANUP` | `yes` | drop identical pre/post pairs after 30 min |
| `TIMELINE_CREATE` | `no` | no clock snapshots |

Installer snapshot **#6** has **no** cleanup algorithm → never auto-deleted.

Hourly `snapper-cleanup.timer` only **deletes** to those limits. It does not create snapshots.

20 is enough for rolling back a few updates. 50 (CachyOS default) was leftover noise. Disk (~560G free) and ESP (4G, mostly empty) can hold more; the cap is for a usable Limine snapshot list.

## Boot and restore

Packages: `limine-snapper-sync`, plugin `/usr/lib/snapper/plugins/10-limine-snapper-sync`.

- On create/delete, Limine snapshot entries are updated.
- `limine-snapper-sync.service` is enabled but exits: `inotify-tools` is not installed. The snapper **plugin** still syncs. Optional: install `inotify-tools` if you want the watcher.
- Initramfs hook `sd-btrfs-overlayfs` (from `/etc/mkinitcpio.conf.d/10-limine-snapper-sync.conf`) boots a read-only snapshot with a writable overlay.
- Restore: `RESTORE_METHOD=replace` in `/etc/limine-snapper-sync.conf` — new subvolume from the snapshot, replace `@`. Fast; changes subvolume ID; drops Snapper parent tracking. Not openSUSE `snapper rollback`.

GUI: `btrfs-assistant`. Desktop notify: `limine-snapper-notify`.

## This machine — current values (2026-09-27)

After the `@swap` move:

```text
# │ Type   │ Date                         │ Cleanup │ Description
6 │ single │ Fri 15 May 2026 20:43:58 +08 │         │ Fresh CachyOS Installation  (important=yes)
7 │ single │ Sun 27 Sep 2026 13:29:04 +08 │ number  │ after @swap move
```

Swap / hibernate:

- File: `/swap/swapfile` (32G, NODATACOW)
- `resume=UUID=8efc9d88-2fc9-47f9-9496-2efa0f934be6`
- `resume_offset=109726120` (from `btrfs inspect-internal map-swapfile -r /swap/swapfile`)
- Kernel cmdline source: `/etc/default/limine` then `sudo limine-update`

Hibernate only **after a reboot** that picked up the new `resume_offset`. The session that created `@swap` still had the old offset in `/proc/cmdline`.

## Useful commands

```bash
# list
sudo snapper -c root list
sudo snapper -c root get-config

# create / delete
sudo snapper -c root create -d "reason"
sudo snapper -c root delete <id>

# timers
systemctl list-timers '*snapper*'
systemctl status snapper-cleanup.timer

# confirm swap is not on @
findmnt -T /swap/swapfile
swapon --show
```

If create fails with “cannot snapshot subvolume with active swapfile”, the swapfile is on `@` again.

## What this does not cover

- `/home` and user files — use the extra disks (restic/borg/rsync), not Snapper
- `/boot` kernel files except what Limine copies for snapshot boot entries
- Docker data on `@` (`/var/lib/docker`) **is** in root snapshots and can bloat them if Docker churns a lot

Do not enable root timeline unless you often edit `/etc` without pacman. Do not add a `home` snapper config unless you explicitly want “undelete from last Tuesday” and accept size from Downloads/VMs/build dirs.

## Key files

- `/etc/snapper/configs/root` — retention and timeline flags
- `/etc/conf.d/snapper` — `SNAPPER_CONFIGS="root"`
- `/etc/snap-pac.ini` — pacman hook behaviour
- `/etc/limine-snapper-sync.conf` — Limine sync / restore
- `/etc/default/limine` — `resume` / `resume_offset` / cmdline
- `/etc/fstab` — `@` mounts including `@swap`
- `/usr/share/libalpm/hooks/05-snap-pac-pre.hook`
- `/usr/share/libalpm/hooks/zz-snap-pac-post.hook`

## Packages

`snapper`, `snap-pac`, `cachyos-snapper-support`, `limine-snapper-sync`, `limine-mkinitcpio-hook`, `btrfs-assistant`

## References

- [Arch Wiki - Snapper](https://wiki.archlinux.org/title/Snapper)
- [Arch Wiki - snap-pac](https://wiki.archlinux.org/title/Snapper#Wrapping_pacman_transactions_in_snapshots)
- [Arch Wiki - Btrfs swap file](https://wiki.archlinux.org/title/Btrfs#Swap_file)
- [limine-snapper-sync](https://gitlab.com/Zesko/limine-snapper-sync)

## Changelog

- **2026-09-27**: Initial documentation
  - Diagnosed snap-pac failures: swapfile on `@` since 2026-05-19
  - Created `@swap`, moved 32G hibernation swapfile to `/swap/swapfile`
  - Updated `resume_offset=109726120`, fstab, `limine-update`
  - Confirmed Snapper create (snapshot #7)
  - Set `NUMBER_LIMIT=20`, `NUMBER_LIMIT_IMPORTANT=5`
  - Kept timeline off; home remains unsnapshotted

---
name: SSD-to-HDD system migration
description: Clone Ubuntu from failing M.2 SATA SSD to healthy 1 TB HDD on ASUS K501UW
type: migration
created: 2026-05-10
priority: high
---

# SSD-to-HDD System Migration Design

## Context

The ASUS K501UW laptop (`asus`, 192.168.1.7) has a failing 128 GB M.2 SATA SSD (sdb) that serves as the boot drive. The drive exhibits 8,355 cumulative uncorrectable errors, 47 reallocated blocks, and runs at ~15% of expected sequential read speed (72 MB/s vs ~450 MB/s expected). Degradation was caused by 125 unexpected power-loss events on an SSD without power-loss protection.

A healthy 1 TB 5400 RPM HDD (sda, Seagate ST1000LM035) is available with old Windows data confirmed safe to wipe. This migration moves the OS to sda as a temporary bridge until SSD replacement (if at all).

## Current State

| Drive | Model | Size | Partitions | Role |
|---|---|---|---|---|
| **sdb** | SK hynix HFS128G39TND (M.2 SATA, failing) | 128 GB | sdb1: 1 GB EFI (FAT32), sdb2: 118 GB root (ext4, 19 GB used) | Active boot drive |
| **sda** | Seagate ST1000LM035 (2.5" SATA, healthy) | 1 TB | sda1: 931 GB NTFS (mounted at `/media/ikka/DATA`) | Data drive, to be repurposed |

- **Bootloader**: GRUB (EFI mode)
- **OS**: Ubuntu 24.04 LTS (Noble Numbat), kernel 6.8.0-36-generic
- **Boot order**: UEFI firmware, GRUB on sdb

## Target State

| Drive | Model | Size | Partitions | Role |
|---|---|---|---|---|
| **sda** | Seagate ST1000LM035 | 1 TB | sda1: 512 MB EFI (FAT32), sda2: ~931 GB root (ext4) | New boot drive |
| **sdb** | SK hynix HFS128G39TND | 128 GB | Unchanged | Offline, removed from boot order |

## Approach: Partition-Level Clone (rsync)

We chose rsync-based partition cloning over dd-based sector cloning because:
- Only ~19 GB of actual data needs copying (not 128 GB)
- Leaves ~980 GB free on the HDD for future use
- Safer — sdb is left untouched, rollback is a boot order change in BIOS
- Reversible — when/if SSD is replaced, repeat process in reverse

## Pre-Flight Checklist

- [ ] Data on `/media/ikka/DATA` confirmed expendable (old Windows files)
- [ ] Critical data on sdb backed up (if any)
- [ ] SSH session open with `ikka@asus`
- [ ] sda unmounted: `sudo umount /media/ikka/DATA`
- [ ] Power adapter connected (avoid power loss during migration)

## Detailed Steps

### Step 1: Repartition sda

Destroy existing NTFS partition and create GPT layout:

```bash
sudo fdisk /dev/sda
# Inside fdisk:
#   o    → create new GPT partition table
#   n    → new partition, default type, start at 2048, size +512M
#   t    → change type to 1 (EFI System Partition)
#   n    → new partition, default type, use rest of disk
#   p    → print to verify
#   w    → write and exit
```

Verify ESP flag is set (review finding #6):
```bash
sudo parted /dev/sda print
# Confirm sda1 shows "boot, esp" flags
# If not: sudo parted /dev/sda set 1 esp on
```

### Step 2: Format partitions

```bash
sudo mkfs.vfat -F32 /dev/sda1
sudo mkfs.ext4 -L ubuntu /dev/sda2
```

### Step 3: Mount new partitions

```bash
sudo mount /dev/sda2 /mnt
sudo mkdir -p /mnt/boot/efi
sudo mount /dev/sda1 /mnt/boot/efi
```

### Step 4: Copy root filesystem

Use robust exclude patterns (review finding #8) and `--partial` for fail-resilience (review finding #12):

```bash
sudo rsync -aAXv --info=progress2 --partial \
  --exclude=/dev \
  --exclude=/proc \
  --exclude=/sys \
  --exclude=/run \
  --exclude=/media \
  --exclude=/mnt \
  / /mnt/
```

### Step 5: Verify rsync completed

Check all critical boot files are present (review finding #5):

```bash
test -f /mnt/boot/vmlinuz && \
test -f /mnt/boot/initrd.img && \
test -f /mnt/boot/grub/grub.cfg && \
test -f /mnt/boot/efi/EFI/ubuntu/shimx64.efi && \
test -f /mnt/boot/efi/EFI/ubuntu/grubx64.efi && \
echo "All critical boot files present" || \
echo "WARNING: Missing boot files"
```

### Step 6: Fix dangling /etc/resolv.conf symlink (review finding #9)

On Ubuntu 24.04 with systemd-resolved, `/etc/resolv.conf` symlinks to `/run/...` which was excluded from rsync:

```bash
if [ -L /mnt/etc/resolv.conf ] && [ ! -e /mnt/etc/resolv.conf ]; then
  rm /mnt/etc/resolv.conf
  sudo cp /etc/resolv.conf /mnt/etc/resolv.conf
fi
```

### Step 7: Mount virtual filesystems for chroot

Mount all required pseudo-filesystems (review findings #2 and #7):

```bash
sudo mount --bind /dev /mnt/dev
sudo mount --bind /dev/pts /mnt/dev/pts
sudo mount --bind /proc /mnt/proc
sudo mount --bind /sys /mnt/sys
```

### Step 8: Chroot and configure boot

```bash
sudo chroot /mnt
```

Inside the chroot:

#### 8a: Update `/etc/fstab` with new UUIDs

```bash
blkid
# Note the UUIDs of /dev/sda1 and /dev/sda2

nano /etc/fstab
# Replace old sdb UUIDs with new sda UUIDs:
#   /dev/sda2 → UUID=<new-root-uuid> / ext4
#   /dev/sda1 → UUID=<new-efi-uuid> /boot/efi vfat
```

#### 8b: Regenerate initramfs (review finding #3)

The initramfs contains the old root filesystem UUID — it must be rebuilt:

```bash
update-initramfs -u -k all
```

#### 8c: Disable OS prober (review finding #4)

Prevent GRUB from detecting the old Ubuntu installation on sdb:

```bash
sed -i 's/GRUB_DISABLE_OS_PROBER=.*/GRUB_DISABLE_OS_PROBER=true/' /etc/default/grub
```

#### 8d: Reinstall GRUB for EFI (review finding #1)

```bash
grub-install --target=x86_64-efi \
  --bootloader-id=ubuntu \
  --efi-directory=/boot/efi \
  --recheck
```

Verify shim is present for Secure Boot (review finding #6):
```bash
ls /boot/efi/EFI/ubuntu/shimx64.efi
ls /boot/efi/EFI/ubuntu/grubx64.efi
```

#### 8e: Regenerate GRUB config

```bash
update-grub
```

#### 8f: Set EFI boot order (review finding #4)

```bash
efibootmgr
# Note the new boot entry (e.g., Boot0004 ubuntu)
# Set it as first in boot order
NEW_ID=$(efibootmgr | grep -i ubuntu | tail -1 | awk '{print $1}' | tr -d 'Boot')
CURRENT_ORDER=$(efibootmgr | grep 'BootOrder:' | awk '{print $2}')
NEW_ORDER="${NEW_ID},${CURRENT_ORDER}"
efibootmgr --bootorder ${NEW_ORDER}
efibootmgr  # verify new order
```

#### 8g: Final delta sync (review finding #12)

Sync any files changed during chroot setup:

```bash
exit  # exit chroot
```

```bash
sudo rsync -aAXv --partial \
  --exclude=/dev \
  --exclude=/proc \
  --exclude=/sys \
  --exclude=/run \
  --exclude=/media \
  --exclude=/mnt \
  / /mnt/
```

### Step 9: Unmount and reboot

```bash
sudo umount /mnt/sys
sudo umount /mnt/proc
sudo umount /mnt/dev/pts
sudo umount /mnt/dev
sudo umount /mnt/boot/efi
sudo umount /mnt
sudo reboot
```

### Step 10: Verify

After reboot:
```bash
df -h /              # should show /dev/sda2
mount | grep sda     # should show sda2 on /, sda1 on /boot/efi
cat /etc/fstab       # should reference sda UUIDs
systemctl status     # all services running
ping -c 1 google.com # network/DNS working
```

## Rollback Plan

If the system fails to boot from sda:

1. Enter BIOS/UEFI setup (press F2 at boot)
2. Set sdb (SK hynix SSD) as first boot device
3. Boot — the original system on sdb is untouched

If sdb is completely dead and sda clone fails:
- Use Ubuntu live USB to chroot into sda and repair GRUB/initramfs
- sda's data is intact from the rsync copy

## Review Findings Incorporated

| # | Issue | Severity | Fix Applied |
|---|---|---|---|
| 1 | GRUB command wrong for EFI target | Critical | Use `--efi-directory=/boot/efi` |
| 2 | Missing `/dev`, `/proc`, `/sys` bind-mounts | Critical | Added bind-mounts in Step 7 |
| 3 | Missing initramfs regeneration | Critical | Added `update-initramfs -u -k all` in Step 8b |
| 4 | Dual-disk GRUB conflict | Suggestion | Added `GRUB_DISABLE_OS_PROBER=true` in Step 8c |
| 5 | Incomplete boot file verification | Suggestion | Expanded check to include shim, grubx64.efi, grub.cfg in Step 5 |
| 6 | Secure Boot not addressed | Suggestion | Added shim verification in Step 8d |
| 7 | Missing `/dev/pts` bind mount | Critical | Added `/dev/pts` bind-mount in Step 7 |
| 8 | Fragile rsync exclude patterns | Critical | Changed `/dev/*` to `/dev` (entire directory) in Step 4 |
| 9 | Dangling `/etc/resolv.conf` symlink | Critical | Added symlink check and fix in Step 6 |
| 10 | EFI boot order not set | Suggestion | Added `efibootmgr --bootorder` in Step 8f |
| 11 | ESP partition flag not verified | Suggestion | Added `parted` verification in Step 1 |
| 12 | No `--partial` / delta sync | Suggestion | Added `--partial` flag and final delta sync in Step 4/8g |

## Post-Migration Tasks

- [ ] Run `sudo apt update && sudo apt full-upgrade`
- [ ] Verify all user data and services
- [ ] Optionally: set BIOS boot order to prefer sda permanently
- [ ] When/if SSD replaced: repeat this process in reverse (sda → new SSD)

## Assumptions & Constraints

- SSH session remains stable throughout (operation can be interrupted and resumed)
- Power adapter is connected (critical — avoid power loss)
- The 1 TB HDD is healthy (confirmed via SMART)
- No data on sda1 needs to be preserved (confirmed)
- User has sudo access on `asus` (confirmed — NOPASSWD: ALL configured)

# How to Migrate Ubuntu from a Failing M.2 SATA SSD to a Healthy 1 TB HDD

> A practical guide based on a real migration on an ASUS K501UW laptop. From diagnosing the failing SSD to booting successfully from the replacement HDD — including the pitfall that almost broke everything.

**System:** ASUS K501UW (K501UW), Ubuntu 24.04 LTS, GRUB/UEFI boot
**Source:** SK hynix HFS128G39TND — 128 GB M.2 SATA SSD (failing)
**Target:** Seagate ST1000LM035 — 1 TB 5400 RPM HDD (healthy)
**Date:** 2026-05-10

---

## Table of Contents

- [Why Migrate?](#why-migrate)
- [Diagnosing the Failing Drive](#diagnosing-the-failing-drive)
- [Prerequisites](#prerequisites)
- [The Migration](#the-migration)
  - [Step 1: Preflight Checks](#step-1-preflight-checks)
  - [Step 2: Repartition the Target Drive](#step-2-repartition-the-target-drive)
  - [Step 3: Format Partitions](#step-3-format-partitions)
  - [Step 4: Mount and Copy](#step-4-mount-and-copy)
  - [Step 5: Verify Boot Files](#step-5-verify-boot-files)
  - [Step 6: Chroot Setup and fstab](#step-6-chroot-setup-and-fstab)
  - [Step 7: Regenerate initramfs](#step-7-regenerate-initramfs)
  - [Step 8: Install and Configure GRUB](#step-8-install-and-configure-grub)
  - [Step 9: Unmount (No Delta Sync)](#step-9-unmount-no-delta-sync)
  - [Step 10: Reboot and Verify](#step-10-reboot-and-verify)
- [What Almost Broke It](#what-almost-broke-it)
- [Rollback](#rollback)
- [Post-Migration](#post-migration)
- [Troubleshooting](#troubleshooting)
- [Appendix: Diagnosing Drive Health](#appendix-diagnosing-drive-health)

---

## Why Migrate?

The SK hynix HFS128G39TND SSD serving as the boot drive on an ASUS K501UW was degrading. SMART diagnostics showed:

- **8,355 cumulative uncorrectable read errors**
- **47 retired NAND blocks**
- **Sequential read speed at 72 MB/s** (~15% of expected 450-500 MB/s)
- **SMART self-tests failing** with read failures at LBA 34272
- **125 unexpected power-loss events** — the root cause

The power loss events corrupted NAND cells on an SSD that had no power-loss protection capacitor. Each sudden power cut during a write operation risked corrupting active cells. Over ~2,000 power-on hours, this accumulated into significant degradation.

A healthy 1 TB 5400 RPM HDD was available as a replacement boot drive.

---

## Diagnosing the Failing Drive

### Quick Health Check

```bash
# Overall health
sudo smartctl -H /dev/sdX

# Full details
sudo smartctl -a /dev/sdX

# Self-test log (look for failures)
sudo smartctl -l selftest /dev/sdX

# Sequential read benchmark (1 GB sample)
sudo dd if=/dev/sdX2 of=/dev/null bs=1M count=1024 status=progress
```

### What to Look For

| SMART Attribute | Good | Concerning | Critical |
|---|---|---|---|
| `Reallocated_Block_Count` | 0 | < 10 | > 20 |
| `Reported_Uncorrect` | 0 | < 100 | > 1000 |
| `Offline_Uncorrectable` | 0 | < 10 | > 50 |
| Self-test status | Passed | Completed with warnings | Read failure |
| Sequential read | >80% of spec | 40-80% of spec | <40% of spec |

### Root Cause Identification

Check for power-loss events:
```bash
sudo smartctl -a /dev/sdX | grep -i "power.loss\|retract"
```

An entry-level M.2 SATA SSD (like the SK hynix HFS series) typically has no backup capacitor. Repeated power loss during write operations is the most common cause of NAND degradation on laptops.

---

## Prerequisites

1. **SSH access** to the machine (or console/terminal)
2. **Passwordless sudo** configured:
   ```bash
   # Run on the target machine:
   echo 'ikka ALL=(ALL) NOPASSWD: ALL' | sudo tee /etc/sudoers.d/sysinfo
   sudo chmod 0440 /etc/sudoers.d/sysinfo
   ```
3. **Power adapter connected** — absolutely critical during migration
4. **Target drive confirmed healthy** via SMART
5. **Data on target drive expendable** — the target will be wiped
6. **Rollback plan** — the source SSD is left untouched throughout

### Required Tools (pre-installed on Ubuntu)

`fdisk`, `mkfs.vfat`, `mkfs.ext4`, `rsync`, `grub-install`, `update-initramfs`, `efibootmgr`, `blkid`, `smartctl`

---

## The Migration

### Step 1: Preflight Checks

```bash
# Unmount target drive
sudo umount /media/ikka/DATA

# Verify power
cat /sys/class/power_supply/BAT*/status
cat /sys/class/power_supply/AC*/online  # should be 1

# Verify source SSD is readable
sudo smartctl -l selftest /dev/sdb

# Record current state for rollback
blkid
efibootmgr
```

Save the `blkid` and `efibootmgr` output — you'll need it if rollback is required.

### Step 2: Repartition the Target Drive

Create a GPT partition table with an EFI System Partition and a root partition:

```bash
sudo fdisk /dev/sda
```

Inside fdisk:
```
g     → create GPT partition table
n     → new partition (sda1), default start, +512M
t     → change type to 1 (EFI System Partition)
n     → new partition (sda2), use rest of disk
w     → write and exit
```

Verify the ESP flag is set:
```bash
sudo parted /dev/sda print
# sda1 should show "boot, esp" flags
# If not: sudo parted /dev/sda set 1 esp on
```

### Step 3: Format Partitions

```bash
sudo mkfs.vfat -F32 -n EFI /dev/sda1
sudo mkfs.ext4 -L ubuntu /dev/sda2
```

Record the new UUIDs:
```bash
sudo blkid /dev/sda1 /dev/sda2
```

### Step 4: Mount and Copy

```bash
sudo mount /dev/sda2 /mnt
sudo mkdir -p /mnt/boot/efi
sudo mount /dev/sda1 /mnt/boot/efi
```

Copy the filesystem using rsync with robust exclude patterns:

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

**Important notes about the rsync command:**
- `-aAX` preserves permissions, ACLs, and extended attributes
- `--partial` keeps partially transferred files (fail-resilience on a failing disk)
- `--exclude=/dev` (not `--exclude=/dev/*`) — exclude the entire directory, not just direct children
- Excludes are mounted filesystems and virtual filesystems that shouldn't be copied

**Duration:** ~10-15 minutes for ~19 GB over SATA.

### Step 5: Verify Boot Files

```bash
test -f /mnt/boot/vmlinuz && \
test -f /mnt/boot/initrd.img && \
test -f /mnt/boot/grub/grub.cfg && \
test -f /mnt/boot/efi/EFI/ubuntu/shimx64.efi && \
test -f /mnt/boot/efi/EFI/ubuntu/grubx64.efi && \
echo "All critical boot files present" || \
echo "WARNING: Missing boot files"
```

### Step 6: Chroot Setup and fstab

Mount virtual filesystems needed by the chroot:

```bash
sudo mkdir -p /mnt/dev /mnt/proc /mnt/sys /mnt/run
sudo mount --bind /dev /mnt/dev
sudo mount --bind /dev/pts /mnt/dev/pts
sudo mount --bind /proc /mnt/proc
sudo mount --bind /sys /mnt/sys
```

Fix the dangling `/etc/resolv.conf` symlink (systemd-resolved symlinks to `/run/...` which was excluded from rsync):

```bash
if [ -L /mnt/etc/resolv.conf ] && [ ! -e /mnt/etc/resolv.conf ]; then
  sudo rm /mnt/etc/resolv.conf
  sudo cp /etc/resolv.conf /mnt/etc/resolv.conf
fi
```

Enter the chroot and update fstab:

```bash
sudo chroot /mnt

# Get new UUIDs
blkid /dev/sda1 /dev/sda2

# Update fstab — replace old UUIDs with new ones
nano /etc/fstab
# Change root partition UUID to sda2's UUID
# Change EFI partition UUID to sda1's UUID
```

**Do not exit the chroot yet** — the remaining steps are done inside it.

### Step 7: Regenerate initramfs

The initramfs contains the root filesystem UUID baked into the kernel boot image. If this isn't updated, the system will drop to an initramfs emergency shell:

```bash
# (inside chroot)
update-initramfs -u -k all
```

This rebuilds all installed kernel initramfs images with the new root UUID from fstab.

### Step 8: Install and Configure GRUB

Disable OS prober to prevent GRUB from detecting the old Ubuntu installation on the source SSD:

```bash
# (inside chroot)
sed -i 's/GRUB_DISABLE_OS_PROBER=.*/GRUB_DISABLE_OS_PROBER=true/' /etc/default/grub
grep -q '^GRUB_DISABLE_OS_PROBER=true' /etc/default/grub || \
  echo 'GRUB_DISABLE_OS_PROBER=true' >> /etc/default/grub
```

Install GRUB to the new EFI partition:

```bash
# (inside chroot)
grub-install --target=x86_64-efi \
  --bootloader-id=ubuntu \
  --efi-directory=/boot/efi \
  --recheck
```

The "EFI variables cannot be set" warning is normal when `efivars` isn't mounted in the chroot — we'll set the boot entry outside the chroot.

Regenerate GRUB config:

```bash
# (inside chroot)
update-grub
```

Verify the output shows only one Ubuntu entry and references the correct root UUID.

Exit the chroot:

```bash
exit
```

Copy EFI files from the source SSD and set the boot entry (outside chroot):

```bash
# Copy EFI files from source SSD
sudo mkdir -p /mnt2
sudo mount /dev/sdb1 /mnt2
sudo rsync -a /mnt2/EFI/ubuntu/ /mnt/boot/efi/EFI/ubuntu/
sudo umount /mnt2
rmdir /mnt2

# Set EFI boot order (target drive first)
sudo efibootmgr --create \
  --disk /dev/sda \
  --part 1 \
  --label 'ubuntu-sda' \
  --loader '\EFI\ubuntu\shimx64.efi'
efibootmgr  # verify new entry is first in BootOrder
```

### Step 9: Unmount (No Delta Sync)

⚠️ **Do not run a delta rsync at this point.** See [What Almost Broke It](#what-almost-broke-it) below.

```bash
sudo umount -R /mnt
```

### Step 10: Reboot and Verify

```bash
sudo reboot
```

Wait for the system to come back online (~60-120 seconds on first HDD boot), then verify:

```bash
# Root should be on sda2
df -h /

# Mount points
mount | grep sda

# fstab references sda UUIDs
cat /etc/fstab

# Network/DNS
ping -c 1 google.com

# System status
systemctl is-system-running

# No sdb references in GRUB
grep -c sdb /boot/grub/grub.cfg || echo "No sdb references - OK"
```

---

## What Almost Broke It

The original plan included a **delta rsync** after the chroot operations to sync any files changed during initramfs regeneration and GRUB installation. This was a mistake:

```bash
# DON'T DO THIS:
sudo rsync -aAXv --exclude=... / /mnt/
```

The delta sync copied the **live system's `/etc/fstab`** (which still referenced the old sdb UUIDs) back onto sda, overwriting the corrected fstab that was set inside the chroot. The result: fstab on sda pointed to the old SSD's UUIDs, initramfs was built with the correct UUIDs, but at boot time the kernel couldn't find the root filesystem as described in fstab and fell back to the old SSD.

### How to Avoid This

**Option A (recommended):** Do all modifications inside the chroot. The chroot sees `/` as the target filesystem, so `update-initramfs` and `grub-install` write directly to sda. No delta sync needed.

**Option B:** If you must run delta sync, exclude fstab:
```bash
sudo rsync -aAXv --partial \
  --exclude=/dev --exclude=/proc --exclude=/sys --exclude=/run \
  --exclude=/media --exclude=/mnt \
  --exclude=/etc/fstab \
  / /mnt/
```

### How It Was Fixed

The system booted from sdb instead of sda, so the fix was done from the running sdb system:

1. Mount sda2 and sda1
2. Fix fstab again with correct UUIDs
3. Mount virtual filesystems and re-enter chroot
4. Re-run `update-initramfs -u -k all`
5. Re-run `update-grub`
6. Copy EFI files from sdb1 to sda1
7. Recreate EFI boot entry with `efibootmgr`
8. Unmount — **without delta sync**
9. Reboot — success

---

## Rollback

The source SSD is completely untouched throughout the migration. Rollback is a single BIOS change:

1. Enter BIOS/UEFI setup (F2 at boot)
2. Set the original SSD as first boot device
3. Boot — the original system starts normally

The EFI boot entries are also preserved:
```
Boot0000* ubuntu-sda    → HDD (new)
Boot0002* Ubuntu        → SSD (original, untouched)
```

If you need to permanently remove the HDD boot entry later:
```bash
sudo efibootmgr --bootnum 0000 --delete-bootnum
```

---

## Post-Migration

### Update Packages
```bash
sudo apt update && sudo apt full-upgrade
```

### Verify Disk Usage
```bash
df -h /
# Expected: sda2 with ~32 GB used of 916 GB (~4%)
```

### Consider Swap
The swap file (`/swap.img`) is on the HDD. For an HDD system, consider increasing swap size or adding a swap partition:
```bash
# Current swap file
cat /etc/fstab | grep swap
```

### When SSD is Replaced
Repeat this process in reverse:
1. Install new SSD
2. Create EFI + ext4 partitions on SSD
3. rsync from HDD → SSD
4. Chroot, update fstab, initramfs, GRUB
5. Set EFI boot order: SSD first
6. Reboot

---

## Troubleshooting

### System drops to initramfs emergency shell

The initramfs can't find the root filesystem. Causes:
- **fstab has wrong UUID** — check `cat /etc/fstab` and `blkid /dev/sda2`
- **initramfs not regenerated** — mount sda2, chroot, run `update-initramfs -u -k all`
- **GRUB config has wrong root UUID** — check `grep 'root=' /boot/grub/grub.cfg`

### GRUB menu shows duplicate Ubuntu entries

OS prober detected both installations. Fix:
```bash
sudo nano /etc/default/grub
# Set: GRUB_DISABLE_OS_PROBER=true
sudo update-grub
```

### "No bootable device" / "Boot Device Not Found"

EFI boot entry is missing or wrong:
```bash
# Create boot entry manually
sudo efibootmgr --create \
  --disk /dev/sda \
  --part 1 \
  --label 'ubuntu' \
  --loader '\EFI\ubuntu\shimx64.efi'
```

### Network doesn't work after migration

Dangling resolv.conf symlink:
```bash
# Check
ls -la /etc/resolv.conf
# Fix
sudo rm /etc/resolv.conf
sudo ln -s /run/systemd/resolve/stub-resolv.conf /etc/resolv.conf
```

### SSH disconnects during reboot and doesn't reconnect

Wait at least 60 seconds. HDD boot is slower than SSD boot, especially the first time when snaps initialize loop devices. Check the machine's power LED to confirm it powered on.

---

## Appendix: Diagnosing Drive Health

### Full SMART Report
```bash
sudo smartctl -a /dev/sdX
```

### Key Attributes to Watch

**HDDs (rotational):**
| Attribute | Meaning | Concerning if... |
|---|---|---|
| `Reallocated_Sector_Ct` | Bad sectors remapped | > 0 |
| `Current_Pending_Sector` | Sectors waiting remap | > 0 |
| `Offline_Uncorrectable` | Uncorrectable errors | > 0 |
| `UDMA_CRC_Error_Count` | Cable/connection errors | > 100 |
| `Load_Cycle_Count` | Head park/unpark cycles | > 300,000 (wear indicator) |

**SSDs:**
| Attribute | Meaning | Concerning if... |
|---|---|---|
| `Retired_Block_Count` | Bad NAND blocks | > 10 |
| `Reported_Uncorrect` | Uncorrectable reads | > 100 |
| `Wear_Leveling_Count` | Erase cycle variance | > 50% deviation from min |
| `Unexpect_Power_Loss_Ct` | Power loss events | > 50 (risk factor) |
| `Total_Writes_GB` | Total data written | Near rated TBW |

### Sequential Speed Benchmark
```bash
# Read speed (1 GB sample)
sudo dd if=/dev/sdX2 of=/dev/null bs=1M count=1024 status=progress

# Expected results:
# SATA SSD: 400-550 MB/s
# NVMe SSD: 1000-3500 MB/s
# 5400 RPM HDD: 90-150 MB/s
# 7200 RPM HDD: 120-200 MB/s
```

### Self-Test
```bash
# Short test (~2 minutes)
sudo smartctl -t short /dev/sdX

# Extended test (~1-2 hours for HDD, ~10 minutes for SSD)
sudo smartctl -t long /dev/sdX

# Check results
sudo smartctl -l selftest /dev/sdX
```

---

## Lessons Learned

1. **Always do chroot modifications inside the chroot.** The chroot sees `/` as the target filesystem, so tools write to the right place.

2. **Never run delta rsync after chroot modifications.** It will overwrite your chroot changes with the live system's files.

3. **Verify fstab twice.** Once before chroot, once after — and compare UUIDs with `blkid` output.

4. **Keep the source drive untouched.** It's your rollback path.

5. **Test boot before decommissioning the source.** Don't wipe the old drive until you've confirmed the new one boots cleanly for a few days.

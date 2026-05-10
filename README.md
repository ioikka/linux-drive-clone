# linux-drive-clone

Clone an entire Linux system from one drive to another using `rsync` and `chroot`. No proprietary tools, no live USB required — just the standard tools already on your system.

## What This Is

A practical, step-by-step guide for migrating a booting Linux installation from a failing or undersized drive to a new one. It covers:

- Diagnosing drive health (SSD and HDD)
- Partitioning, formatting, and copying the filesystem
- Updating `fstab`, `initramfs`, and GRUB so the system boots from the new drive
- Verifying the result and rolling back if something goes wrong

The guide is rooted in a **real migration**: Ubuntu 24.04 from a failing 128 GB M.2 SATA SSD to a healthy 1 TB HDD. But the procedure is general — it applies to SSD→HDD, HDD→SSD, HDD→HDD, or any combination of drive types.

## Why Not `dd`?

| | `dd` (sector clone) | `rsync` (filesystem clone) |
|---|---|---|
| **Time** | Copies every sector (128 GB → 128 GB of IO) | Copies only used data (19 GB → 19 GB of IO) |
| **Target size** | Must be ≥ source | Can be any size ≥ used space |
| **Safety** | Zero tolerance for read errors | `--partial` keeps partially transferred files |
| **Rollback** | Source untouched | Source untouched |
| **Flexibility** | Exact copy, no resize | Resize partitions, change layout, format differently |

`dd` is fine for quick, exact duplicates. For migrating to a different-sized drive or when the source has read errors, `rsync` is the better tool.

## Quick Start

```bash
# 1. Partition the target drive
sudo fdisk /dev/sdX          # GPT, EFI + root

# 2. Format
sudo mkfs.vfat -F32 /dev/sdX1
sudo mkfs.ext4 -L ubuntu /dev/sdX2

# 3. Mount
sudo mount /dev/sdX2 /mnt
sudo mount /dev/sdX1 /mnt/boot/efi

# 4. Copy
sudo rsync -aAXv --info=progress2 --partial \
  --exclude=/dev --exclude=/proc --exclude=/sys \
  --exclude=/run --exclude=/media --exclude=/mnt \
  / /mnt/

# 5. Chroot and fix
sudo chroot /mnt
# → update /etc/fstab, initramfs, GRUB

# 6. Reboot
```

For the full procedure with explanations, warnings, and troubleshooting, see the guides below.

## Guides

| Guide | Covers |
|---|---|
| [How-to: SSD to HDD Migration](docs/how-to-ssd-to-hdd-migration.md) | Step-by-step walkthrough of a real migration, from diagnosis to post-migration verification |
| [Migration Design & Planning](docs/migration-design.md) | Pre-migration checklist, partition layout planning, and the 12 review findings that shaped the procedure |

## Prerequisites

- **Linux running on the source drive** — the system must be able to read its own filesystem
- **Root access** — `sudo` on the running system
- **Power adapter connected** — power loss during migration is the number one cause of drive degradation
- **Target drive healthy** — verify with `smartctl -H /dev/sdX`

### Tools (pre-installed on most distros)

| Tool | Purpose | Install (if missing) |
|---|---|---|
| `fdisk` or `parted` | Partition management | `sudo apt install fdisk` |
| `mkfs.vfat`, `mkfs.ext4` | Format partitions | `sudo apt install dosfstools e2fsprogs` |
| `rsync` | Filesystem copy | `sudo apt install rsync` |
| `grub-install`, `update-grub` | Bootloader | `sudo apt install grub-efi` |
| `update-initramfs` | Kernel initramfs | `sudo apt install initramfs-tools` |
| `efibootmgr` | EFI boot entries | `sudo apt install efibootmgr` |
| `smartctl` | Drive health | `sudo apt install smartmontools` |
| `blkid` | UUID lookup | `sudo apt install util-linux` |

## Critical Warning

**Never run a delta `rsync` after chroot modifications.**

After updating `fstab` and regenerating `initramfs` inside the chroot, you might be tempted to run another `rsync` to sync any files changed during the chroot session. **Don't.**

The live system's `/etc/fstab` still references the *old* drive's UUIDs. A delta sync will copy it onto the new drive, overwriting the corrected `fstab` you just wrote. The system will fail to boot.

Either:
- **Do everything inside the chroot** (recommended — `update-initramfs` and `grub-install` write directly to the target), or
- **Exclude `/etc/fstab`** from any delta sync: `--exclude=/etc/fstab`

See [What Almost Broke It](docs/how-to-ssd-to-hdd-migration.md#what-almost-broke-it) for the full story.

## Scope

**Tested on:** Ubuntu 24.04 LTS, GRUB/UEFI, single ext4 root partition

The procedure works for any drive type combination (SSD↔HDD, SATA↔NVMe) on Debian-family distros. The core steps — partition, format, `rsync`, chroot, update boot — are universal. Only the distro-specific commands differ:

| Step | Command in this guide | What to substitute |
|---|---|---|
| Initramfs | `update-initramfs -u -k all` | Your distro's initramfs tool |
| GRUB config | `update-grub` | Your distro's GRUB config generator |
| Package manager | `apt` | Your distro's package manager |

This guide is Debian/Ubuntu only. Guides for other distros are welcome as contributions.

## License

[CC BY-SA 4.0](LICENSE) — share and adapt, give credit, share alike.

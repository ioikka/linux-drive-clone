# Contributing to linux-drive-clone

## Adding a Guide for Another Distro

The core procedure is distro-agnostic. Only three steps use distro-specific commands:

1. **Initramfs regeneration** — `update-initramfs` (Debian/Ubuntu), `dracut` (Fedora), `mkinitcpio` (Arch)
2. **GRUB config regeneration** — `update-grub`, `grub2-mkconfig`, `grub-mkconfig`
3. **Package management** — `apt`, `dnf`, `pacman`

To add a guide:

1. Copy `docs/how-to-ssd-to-hdd-migration.md` to `docs/how-to-<distro>.md`
2. Replace distro-specific commands throughout
3. Update the README table of contents
4. Mark the guide with distro version, tested date, and any distro-specific gotchas

## Reporting Issues

- Use GitHub Issues for bugs, missing steps, or clarifications
- Include: distro version, drive types, and where the procedure failed

## Style

- Commands are copy-paste ready — no placeholders like `<device>` in production commands
- Warnings use `⚠️` and are placed immediately before the risky step
- Real-world examples are preferred over abstract descriptions

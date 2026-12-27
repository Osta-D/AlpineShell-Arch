# AlpineShell-Arch

Trimmed Arch Linux ARM (aarch64) root filesystem for the Alpine Shell
Android app. The app downloads `ArchARM-v2.tar.gz` from this
repository's releases, verifies its SHA-256, and runs it with proot as
an optional second environment next to Alpine Linux.

This repository contains only the Arch root filesystem archive and this
README. It does not contain the Alpine Shell app source code.

## Source

Built from the official Arch Linux ARM aarch64 root filesystem
(`ArchLinuxARM-aarch64-latest.tar.gz`) from
[mirror.archlinuxarm.org](http://mirror.archlinuxarm.org/). The
official archive's MD5 checksum was verified before trimming.

## What was removed

To make the download phone-sized (about 141 MB instead of about
791 MB), the following were removed:

- Kernel, boot files and kernel modules
- Firmware (the single largest part of the official archive)
- systemd units and other init/service files (systemd libraries are
  kept, because packages depend on them)
- Documentation and man pages
- Locales other than English and Persian
- Compile headers, static libraries, udev/hwdata and caches

pacman, bash, coreutils, glibc and the base system are kept.

Since v2, the local pacman database entries for the removed kernel,
firmware and initramfs packages (`linux-aarch64`, `linux-firmware` and
its split packages, `mkinitcpio`, `mkinitcpio-busybox`) are removed as
well, and `pacman.conf` carries an `IgnorePkg` line for them (plus
`hwdata` and `linux-api-headers`). Without this, `pacman -Syu` would
reinstall the kernel and firmware even though they cannot be used
under proot.

## Configuration

- `pacman.conf`: `DisableSandbox` is set (pacman's sandbox cannot run
  under proot), `ParallelDownloads = 5`, no `DownloadUser`, and an
  `IgnorePkg` line keeps the kernel, firmware and initramfs packages
  (plus `hwdata` and `linux-api-headers`) from coming back on upgrade.
- DNS: `1.1.1.1` and `8.8.8.8` in `/etc/resolv.conf`.
- Mirror: the official Geo-IP mirror from the upstream mirrorlist.
- Shell prompt: `[arch \w]$ ` so it is clear when a session is Arch.
- `/workspace`, `/sdcard` and `/downloads` mount-point directories are
  present; the app bind-mounts them at session start.
- No pacman keyring is shipped. The app runs `pacman-key --init` and
  `pacman-key --populate archlinuxarm` on the device after install, so
  every install gets its own keyring.
- No logs, shell history, machine-id or package caches are included.

## Archive

- File: `ArchARM-v2.tar.gz`
- Size: 140386732 bytes
- SHA-256:
  `2e4f4e66b08cb34beffcb60b6ba1c5e36a8648b46607e0daae19ec777fd4c664`

The same checksum is pinned inside the Alpine Shell app and verified
before extraction.

## Licenses

Arch Linux ARM packages are distributed under their own licenses; see
`/usr/share/licenses` inside the root filesystem and
[archlinuxarm.org](https://archlinuxarm.org/). Arch Linux and Arch
Linux ARM names and trademarks belong to their respective owners. This
project is not affiliated with or endorsed by Arch Linux or Arch Linux
ARM.

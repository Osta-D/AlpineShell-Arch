# AlpineShell-Arch

Trimmed Arch Linux ARM (aarch64) root filesystem for the Alpine Shell
Android app. The app downloads `ArchARM-v3.tar.gz` from this
repository's releases, verifies its SHA-256, and runs it with proot as
an optional second environment next to Alpine Linux.

This repository contains only the Arch root filesystem archive, a signed
update manifest (`manifest.json` + `manifest.json.sig`) and this README. It does not contain the Alpine Shell app source code.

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
well, and `pacman.conf` carries an `IgnorePkg` line for them. Without
this, `pacman -Syu` would reinstall the kernel and firmware even
though they cannot be used under proot.

Since v3, the systemd/sshd pacman hooks that cannot work under proot
(daemon reload, sysctl, udev reload, dbus reload, depmod, sshd restart
marking and friends) are disabled via `/etc/pacman.d/hooks` symlinks to
`/dev/null`, so upgrades no longer print hook errors. `hwdata` and
`linux-api-headers` are no longer ignored; they upgrade normally.

## Configuration

- `pacman.conf`: `DisableSandbox` is set (pacman's sandbox cannot run
  under proot), `ParallelDownloads = 5`, no `DownloadUser`, and an
  `IgnorePkg` line keeps the kernel, firmware and initramfs packages
  from coming back on upgrade.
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

- File: `ArchARM-v3.tar.gz`
- Size: 140418847 bytes
- SHA-256:
  `bacbd8413ca7a361acefdbdf43386b1342f11552c39f49bb9a078e0a94b0342d`

The same checksum is pinned inside the Alpine Shell app and verified
before extraction.

## Update manifest

`manifest.json` on the main branch tells the app the latest archive
version, its download URL, SHA-256 and size, plus the existing-install
patch rules (IgnorePkg additions/removals, disabled pacman hooks and
removed database packages), so future archive updates do not need a
new app version. The manifest is signed with an ECDSA P-256 key; the
detached base64 signature is in `manifest.json.sig` and the app
verifies it against a public key embedded in the app before trusting
the manifest. On any failure (offline, bad signature, malformed or
older than the bundled archive) the app falls back to the archive
values bundled in the app. The private signing key is not in this
repository.

## Licenses

Arch Linux ARM packages are distributed under their own licenses; see
`/usr/share/licenses` inside the root filesystem and
[archlinuxarm.org](https://archlinuxarm.org/). Arch Linux and Arch
Linux ARM names and trademarks belong to their respective owners. This
project is not affiliated with or endorsed by Arch Linux or Arch Linux
ARM.

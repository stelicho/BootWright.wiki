# Deploying ISOs

BootWright can add two kinds of ISO to your TFTP root, each getting a
`sanboot`-based entry in the generated boot menu.

## A custom ISO

When prompted, give BootWright a local path to an `.iso` file and a folder
name to place it under (e.g. `mycustomrom`). It's copied (not moved) into
`<tftp_root>/<folder_name>/`. If a file with the same name already exists
there, the copy gets a numeric suffix (`-1`, `-2`, ...) instead of
overwriting it -- a custom ISO is a one-off asset, so a name collision is
treated as accidental, not an intentional update.

## The catalogued Linux ISO downloader

BootWright can also download any number of known-good Linux installer ISOs
directly. When prompted, pick by comma-separated number or type `all`.
Each one is downloaded into `<tftp_root>/<subdir>/` (skipped if that exact
file is already there) and gets its own boot menu entry.

| Key | Label | Architecture |
| --- | --- | --- |
| `debian-amd64` | Debian 13 (trixie) netinst | amd64 |
| `debian-arm64` | Debian 13 (trixie) netinst | arm64 |
| `ubuntu-amd64` | Ubuntu Server 24.04.5 LTS (Noble Numbat) | amd64 |
| `fedora-amd64` | Fedora Server 43 netinst | x86_64 |
| `fedora-arm64` | Fedora Server 43 netinst | aarch64 |
| `rocky-amd64` | Rocky Linux 9.8 minimal | x86_64 |
| `rocky-arm64` | Rocky Linux 9.8 minimal | aarch64 |
| `almalinux-amd64` | AlmaLinux 9 minimal (latest) | x86_64 |
| `almalinux-arm64` | AlmaLinux 9 minimal (latest) | aarch64 |
| `opensuse-leap-amd64` | openSUSE Leap 15.6 network installer | x86_64 |
| `archlinux-amd64` | Arch Linux (latest) | x86_64 |
| `alpine-amd64` | Alpine Linux 3.24.2 standard | x86_64 |

### A note on staleness

Most of these URLs are pinned to a specific point release, so they'll go
stale as new releases ship upstream -- if a download 404s, that's almost
certainly why. `almalinux-*` and `archlinux-amd64` are exceptions: they use
each project's own self-updating "latest" alias, so those two stay current
without needing an update here.

If an entry does go stale, it's a one-line fix in
`src/BootWright/tftp.py`'s `LINUX_ISO_CATALOG` dict -- update the `url`
(and `label`, if the version number is in it) to the new release. PRs
welcome; see the [ROADMAP](https://github.com/stelicho/BootWright/blob/main/ROADMAP.md)
for the longer-term plan to track staleness automatically and let you point
at an arbitrary URL without a code change.

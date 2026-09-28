# Troubleshooting

## "No 'gcc' found on PATH; required to build '<target>'."

The build target you picked needs a compiler BootWright couldn't find --
either the host's native `gcc` (BIOS, UEFI32, UEFI64) or a cross-compiler
(`arm-linux-gnueabihf-gcc` for ARM32, `aarch64-linux-gnu-gcc` for ARM64).
Run `python3 -m BootWright.dependencies` to check, or `--install` to have
BootWright attempt an install. See [Installation](Installation).

## `PermissionError` when creating the TFTP root

The default TFTP root (`/private/tftpboot`, `/srv/tftpboot`, `C:\tftpboot`,
or `/tftpboot`) lives directly under a directory that needs elevated
privileges to write to. BootWright doesn't escalate automatically -- when
this happens you're prompted for an alternate path, or you can re-run
`bootwright` with `sudo`/as Administrator, or pass `--tftp-root` to point
at a directory you already have write access to.

## A Linux ISO download 404s

Most `LINUX_ISO_CATALOG` entries are pinned to a specific point release, so
they go stale as new releases ship upstream. See
[Deploying ISOs](Deploying-ISOs) for the current list and how to fix a
stale entry.

## macOS's built-in TFTP service won't start

The built-in `tftpd` only serves `/private/tftpboot` -- its `launchd` plist
is hardcoded to that path and `/System` is SIP-sealed, so it can't be
repointed. If you used `--tftp-root` to pick somewhere else, either move
back to the default or set up a third-party TFTP daemon (e.g. via
Homebrew) pointed at your custom root instead.

## The built image doesn't show the boot menu

Check that `IMAGE_SCRIPT` was enabled for that build -- the embedded
bootstrap script that auto-chains to `boot.ipxe` depends on it. If it was
disabled, rebuild with it on, or load `boot.ipxe` manually from the iPXE
shell (`SHELL_CMD` must be enabled for that -- it is by default):

```
chain tftp://<next-server>/boot.ipxe
```

## A boot menu background image doesn't render

`CONSOLE_FRAMEBUFFER` and `IMAGE_PNG` both need to be enabled for the
picture to actually render (see
[Features and Build Targets](Features-and-Build-Targets)). BootWright will
still write the menu with the image referenced even if they're off, so
it's ready the next time you rebuild with them enabled -- you just won't
see it until then.

## Re-running BootWright didn't pick up my new dependency-install choices

The dependency check only runs automatically once per machine (it leaves a
marker file behind in the installed package directory). Either pass
`--install` when running `python3 -m BootWright.dependencies` directly, or
delete the marker file to force `bootwright` to re-check on next run.

## Still stuck?

Check the [ROADMAP](https://github.com/stelicho/BootWright/blob/main/ROADMAP.md)'s
"Known limitations" section -- some gaps (e.g. automatic TFTP service setup
only covering macOS and Debian/Ubuntu) are current, known scope
limitations rather than bugs. Otherwise, open an issue on the
[GitHub repo](https://github.com/stelicho/BootWright).

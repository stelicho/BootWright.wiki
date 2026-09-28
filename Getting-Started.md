# Getting Started

Run:

```sh
bootwright
```

### Command-line flags

| Flag | Effect |
| --- | --- |
| `--no-depends` | Skip the build-dependency check/install step entirely |
| `--tftp-root PATH` | Use `PATH` instead of the platform-default TFTP root |
| `--yes` / `-y` | Assume yes for dependency-install confirmation prompts |

## The end-to-end flow

1. **Dependency check.** Skipped after the first run on a given machine (or
   with `--no-depends`). See [Installation](Installation).
2. **Sync iPXE source.** Clones (or `git pull --ff-only`s) iPXE into
   `vendor/ipxe/` inside the installed package.
3. **Select features.** A yes/no prompt per iPXE feature macro -- download
   protocols, network protocols, console type, boot commands, image
   formats. See [Features and Build Targets](Features-and-Build-Targets).
4. **Select build targets.** Comma-separated pick from the available
   platforms (BIOS, UEFI32, UEFI64, ARM32, ARM64). Exits early if you pick
   none.
5. **Build.** Runs iPXE's own Makefile for each selected target, embedding a
   small bootstrap script that auto-chains to the generated boot menu.
6. **Resolve the TFTP root.** Uses `--tftp-root`, or the platform default
   (`/private/tftpboot` on macOS, `/srv/tftpboot` on Linux, `C:\tftpboot` on
   Windows, `/tftpboot` elsewhere). If it can't be created (usually a
   permissions problem), you're prompted for administrator/root privileges
   or an alternate path.
7. **Select images to deploy.** Comma-separated or `all` pick from what was
   just built. UEFI outputs are all literally named `ipxe.efi`, so they get
   renamed per-target (e.g. `ipxe-uefi-x86_64.efi`) to avoid collisions in
   the shared TFTP root.
8. **Assemble the boot menu.** Starts with "Boot from local disk"; adds
   "iPXE shell" if the shell command feature was enabled.
9. **Optionally add a custom ISO.** See [Deploying ISOs](Deploying-ISOs).
10. **Optionally download catalogued Linux ISOs.** See
    [Deploying ISOs](Deploying-ISOs).
11. **Optionally set a boot menu background image.** A local file or a URL.
12. **Write the boot menu** (`boot.ipxe`) into the TFTP root.
13. **Optionally enable a TFTP service, start an HTTP fallback server, and
    get WinPE guidance.** See [Services and DHCP](Services-and-DHCP) and
    [WinPE and Windows Install](WinPE-and-Windows-Install).
14. **Print DHCP configuration advice** -- the TFTP server IP, which boot
    filename to hand out per client architecture, and a pointer to your DHCP
    server's iPXE-chainloading docs. BootWright never touches a DHCP server
    itself.

Re-running `bootwright` is safe: re-deploying a built image overwrites the
previous one under the same stable filename (so a fixed DHCP boot-filename
config keeps working after a rebuild), while re-adding a custom ISO or
background image gets a numeric suffix instead of clobbering what's there.

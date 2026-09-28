# Features and Build Targets

## iPXE feature toggles

During feature selection, BootWright asks a yes/no question per macro,
grouped by category. Your answers get written to iPXE's
`src/config/local/general.h` as explicit `#define`/`#undef` lines, so the
result doesn't depend on iPXE's own defaults.

| Category | Macro | What it enables | Default |
| --- | --- | --- | --- |
| Download protocols | `DOWNLOAD_PROTO_HTTP` | HTTP downloads | On |
| | `DOWNLOAD_PROTO_HTTPS` | HTTPS downloads | On |
| | `DOWNLOAD_PROTO_TFTP` | TFTP downloads | On |
| | `DOWNLOAD_PROTO_FTP` | FTP downloads | Off |
| | `DOWNLOAD_PROTO_NFS` | NFS downloads | Off |
| Network protocols | `NET_PROTO_IPV6` | IPv6 support | On |
| | `NET_PROTO_LLDP` | Link Layer Discovery Protocol | On |
| Console | `CONSOLE_FRAMEBUFFER` | Graphical framebuffer console | Off |
| | `CONSOLE_SERIAL` | Serial console | On |
| | `CONSOLE_SYSLOG` | Remote syslog console | Off |
| Commands | `SHELL_CMD` | Interactive iPXE shell | On |
| | `SANBOOT_CMD` | `sanboot` command (boot from SAN) | On |
| | `MENU_CMD` | `menu`/`item`/`isset` boot menu commands | On |
| | `PING_CMD` | `ping` command | Off |
| | `VLAN_CMD` | `vcreate`/`vdestroy` VLAN commands | Off |
| Image formats | `IMAGE_PNG` | PNG image decoding | Off |
| | `IMAGE_GZIP` | gzip-compressed image support | Off |
| | `IMAGE_SCRIPT` | iPXE scripting (`.ipxe` files) | On |

A few dependencies worth knowing about:

- **`IMAGE_SCRIPT`** must stay enabled for the embedded bootstrap script to
  run -- if you disable it, the built image won't auto-chain to `boot.ipxe`
  and you'll need another way to load the menu.
- **A background image** (see [Getting Started](Getting-Started)) needs
  both `CONSOLE_FRAMEBUFFER` and `IMAGE_PNG` enabled to actually render. You
  can still set one without them; BootWright writes the menu with it
  referenced anyway, ready for the next rebuild.
- **`SHELL_CMD`** controls whether "iPXE shell" appears as a boot menu
  option.

This list is a curated subset of iPXE's full `general.h` macro set -- see
`vendor/ipxe/src/config/general.h` in the cloned source for everything
else iPXE supports.

## Build targets

| Target | Label | Notes |
| --- | --- | --- |
| `bios` | BIOS (x86 / x86_64) | A single legacy-BIOS PXE ROM covers both x86 and x86_64 -- BIOS always starts in 16-bit real mode regardless of the CPU, so there's no separate "BIOS x86_64" build |
| `uefi-i386` | UEFI32 (i386) | |
| `uefi-x86_64` | UEFI64 (x86_64) | |
| `uefi-arm32` | ARM32 (UEFI) | Needs an `arm-linux-gnueabihf-` cross-compiler unless building natively on ARM32 |
| `uefi-arm64` | ARM64 (UEFI) | Needs an `aarch64-linux-gnu-` cross-compiler unless building natively on ARM64 |

There's no "ARM BIOS" target: legacy BIOS is an x86-only 16-bit real-mode
firmware interface ARM hardware has never implemented, so ARM targets are
UEFI-only by nature.

Each target produces the raw TFTP-served PXE image(s) only (`ipxe.pxe` /
`undionly.kpxe` for BIOS, `ipxe.efi` for UEFI). Removable-media images
(`.dsk`, `.iso`, `.usb`) are out of scope for a TFTP boot environment and
are never built, so you don't need mtools/xorriso/syslinux just to serve
PXE -- see [Installation](Installation).

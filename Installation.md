# Installation

## Requirements

- Python 3.11+
- Git (BootWright clones iPXE's source itself)
- A supported package manager, if you want BootWright to install missing
  build tools for you: Homebrew or MacPorts (macOS); Chocolatey, Scoop,
  winget, or Cygwin (Windows); apt, dnf, pacman, zypper, apk, emerge, or
  xbps (Linux); pkg (FreeBSD)
- A working GNU-style `gcc`/`binutils` toolchain for the platform(s) you
  intend to build for. Cross-compiling ARM images from a non-ARM host needs
  an ARM cross-compiler on `PATH` (e.g. `aarch64-linux-gnu-gcc` for ARM64,
  `arm-linux-gnueabihf-gcc` for ARM32)

## Installing BootWright

```sh
pip install bootwright
```

This installs a `bootwright` console command.

### From source / for development

```sh
git clone https://github.com/stelicho/BootWright.git
cd BootWright
pip install -e ".[dev]"
```

The `dev` extra adds `pytest` and `pylint`, matching what CI runs. See the
[README](https://github.com/stelicho/BootWright#testing) for the exact test
commands.

## Build dependencies

BootWright doesn't install iPXE's build dependencies (gcc, binutils, make,
perl, liblzma, mtools, an ISO mastering tool, syslinux) as Python
dependencies -- they're system packages, checked and optionally installed by
`bootwright` itself on first run. You can also run that check on its own:

```sh
python3 -m BootWright.dependencies          # check only
python3 -m BootWright.dependencies --install # check, then offer to install
```

The dependency check only runs automatically once per machine (it leaves a
marker file behind); pass `--no-depends` to `bootwright` to always skip it,
or delete the marker to force a re-check.

Some dependencies are only needed for specific outputs and may show as
missing even on a fully working setup:

- **mtools** -- only needed for `bin/ipxe.usb`, which BootWright doesn't
  build (see [Features and Build Targets](Features-and-Build-Targets))
- **ISO mastering tool** (`xorrisofs`/`mkisofs`/`genisoimage`) and
  **syslinux** -- only needed for `bin/ipxe.iso`, which BootWright also
  doesn't build

Missing gcc, binutils, make, perl, or liblzma will actually block a build,
so make sure those show `[OK]`.

# BootWright

BootWright is a Python CLI that automates building a PXE boot environment on
top of [iPXE](https://ipxe.org): checking build dependencies, compiling iPXE
for whichever platforms you need, deploying the results into a TFTP root,
adding installer ISOs, and (optionally) turning on the network services that
serve all of it.

This wiki is the user guide. The [README](https://github.com/stelicho/BootWright#readme)
covers a quick summary and how to run the test suite; the
[ROADMAP](https://github.com/stelicho/BootWright/blob/main/ROADMAP.md) tracks
what's implemented versus planned.

## Pages

- **[Installation](Installation)** -- installing BootWright and its build
  dependencies
- **[Getting Started](Getting-Started)** -- walking through `bootwright`
  end to end
- **[Features and Build Targets](Features-and-Build-Targets)** -- the iPXE
  feature toggles and platforms you can compile
- **[Deploying ISOs](Deploying-ISOs)** -- custom ISOs and the built-in Linux
  installer catalog
- **[WinPE and Windows Install](WinPE-and-Windows-Install)** -- network-booting
  Windows PE and installing Windows from a fileshare
- **[Services and DHCP](Services-and-DHCP)** -- turning on TFTP/HTTP and
  wiring up your DHCP server
- **[Troubleshooting](Troubleshooting)** -- common problems and fixes

## At a glance

```sh
pip install bootwright
bootwright
```

`bootwright` walks you through: dependency check -> feature selection ->
build target selection -> build -> TFTP root setup -> image deployment ->
boot menu assembly (custom/catalogued ISOs, background image) -> optional
TFTP/HTTP services and WinPE guidance -> DHCP configuration advice.

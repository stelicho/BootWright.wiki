# WinPE and Windows Install

BootWright can print a step-by-step walkthrough for network-booting Windows
PE and installing a full Windows onto a client from a fileshare, based on
[iPXE's own wiki](https://ipxe.org/howto/winpe). During the interactive
flow, say yes to "Would you like guidance on setting up a WinPE network
boot and a Windows install fileshare?" and it prints the steps below,
tailored to your host OS for the fileshare step.

**This is guidance only.** BootWright doesn't download anything, generate
any files, or touch your system for this feature -- unlike the TFTP/HTTP
service setup, it only prints instructions. Two reasons:

1. Actually building the WinPE image requires Microsoft's Windows ADK
   (`copype`, `DISM`, `ImageX`), which only runs on Windows -- there's
   nothing cross-platform to automate here.
2. Setting up a persistent fileshare is a bigger, more permanent system
   change than anything else BootWright touches automatically (compare to
   [Services and DHCP](Services-and-DHCP), where BootWright *does* offer to
   configure TFTP/HTTP).

## 1. Generate WinPE images

On a Windows machine, install the Windows ADK (or the older AIK), then:

```
mkdir C:\temp\winpe
copype x86 C:\temp\winpe\x86
copype amd64 C:\temp\winpe\amd64
```

## 2. (Optional) Inject network drivers

If Windows PE doesn't already include a driver for your network card, add
it with ImageX and DISM (also part of the ADK/AIK):

```
imagex /mountrw C:\temp\winpe\amd64\media\sources\boot.wim 1 C:\temp\winpe\amd64\mount
dism /image:C:\temp\winpe\amd64\mount /add-driver /driver:C:\temp\winpe\drivers /recurse
imagex /unmount /commit C:\temp\winpe\amd64\mount
```

## 3. Host the WinPE files over HTTP

Copy each `C:\temp\winpe\<arch>\` tree to a web-accessible directory --
either BootWright's own optional HTTP server (see
[Services and DHCP](Services-and-DHCP)) or an existing Apache/IIS server.
Also download [wimboot](https://github.com/ipxe/wimboot/releases) into
that same directory. Booting Windows PE via HTTP is much faster than
TFTP-based methods like WDS.

## 4. Write the auto-install scripts

`install.bat`, pointing at the fileshare from step 6:

```
wpeinit
net use \\myserver\installers
\\myserver\installers\win11\setup.exe
```

`winpeshl.ini`, alongside it, to auto-run `install.bat` on boot:

```
[LaunchApps]
"install.bat"
```

## 5. Add a boot.ipxe entry

Loads WinPE via wimboot, picking the right architecture at boot time:

```
cpuid --ext 29 && set arch amd64 || set arch x86
kernel wimboot
initrd install.bat                     install.bat
initrd winpeshl.ini                    winpeshl.ini
initrd ${arch}/media/Boot/BCD          BCD
initrd ${arch}/media/Boot/boot.sdi     boot.sdi
initrd ${arch}/media/sources/boot.wim  boot.wim
boot
```

## 6. Set up the fileshare

Holding your Windows installation media (the extracted contents of a
Windows ISO), reachable at the path `install.bat` connects to:

**Windows host** -- share the folder in PowerShell (as Administrator):

```powershell
New-SmbShare -Name installers -Path C:\installers -FullAccess Everyone
```

**macOS host** -- System Settings -> General -> Sharing -> File Sharing:
add the folder and enable "Share files and folders using SMB". Or from the
command line: `sharing -a /path/to/installers -s 001` (SMB only).

**Linux host** -- install and configure Samba, e.g. in `/etc/samba/smb.conf`:

```
[installers]
  path = /srv/installers
  read only = yes
  guest ok = yes
```

then `sudo systemctl restart smbd`.

Whichever host you use, copy the Windows installer files under that folder
(e.g. `installers/win11/`) so `setup.exe` ends up reachable as
`\\<server>\installers\win11\setup.exe`, matching `install.bat`.

## What happens next

Once WinPE boots and connects, `setup.exe` installs a full Windows onto the
local disk -- or onto an iSCSI target, if that's what you `sanboot`'d into
instead.

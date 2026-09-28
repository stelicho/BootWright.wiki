# Services and DHCP

After the boot menu is written, BootWright offers to turn on the network
services that actually serve it, then prints what you still need to
configure on your DHCP server.

Every command that modifies system state here is printed before it runs
and only runs after you confirm -- these are real, persistent system
changes (enabling launchd/systemd services, editing
`/etc/default/tftpd-hpa`), not something to run unconditionally.

## TFTP service

| Platform | Support |
| --- | --- |
| macOS | Enables/starts the built-in `tftpd` via `launchctl` -- but only if your TFTP root is exactly `/private/tftpboot`. macOS's built-in daemon is hardcoded to that path (`/System` is SIP-sealed, so the plist can be enabled but never edited); a different root gets printed guidance instead. |
| Debian/Ubuntu | Installs `tftpd-hpa` if missing, writes `/etc/default/tftpd-hpa` with your TFTP root, and enables it via `systemctl`. |
| Everything else | Prints manual guidance -- pointed at your TFTP root, but not automated. |

## HTTP fallback server

Prefers [`darkhttpd`](https://unix4lyfe.org/darkhttpd/) if it's on `PATH`,
otherwise falls back to Python's own `http.server` module (no extra
install needed, works identically everywhere Python runs). Runs in the
background for the rest of your session -- no service unit is created, so
it doesn't survive a reboot. BootWright prints the PID so you can `kill` it
later.

This is also what [WinPE and Windows Install](WinPE-and-Windows-Install)
guidance points at for hosting Windows PE files over HTTP.

## DHCP configuration advice

BootWright can't safely modify a DHCP server it doesn't control, so this
step only prints what needs configuring -- in terms general enough to apply
to dnsmasq, ISC dhcpd, router-based DHCP, pfSense, and similar:

- **next-server** (the TFTP server's IP) -- best-effort guessed via a UDP
  "connect" that picks a route without sending any packets, so it works
  even without real internet access.
- **Boot filename(s)** to hand out per client architecture (DHCP option 93 /
  vendor-class, per RFC 4578), matching whichever images you deployed.
- **iPXE-aware chainloading**: many DHCP servers (dnsmasq, ISC dhcpd) can
  detect that a client is already running iPXE -- it identifies itself
  distinctly on its second request -- and, only then, hand out `boot.ipxe`
  instead of the binary again. That lets the same config serve plain PXE
  ROMs on the first request and the generated menu on the second. Since
  BootWright doesn't know which DHCP server you're running, you'll need to
  wire this up yourself; consult your DHCP server's own iPXE-chainloading
  docs.
- The HTTP fallback URL, if you started one.

Either way, `<tftp_root>/boot.ipxe` is already there and ready once the
first-stage binary loads it.

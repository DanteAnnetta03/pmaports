# Samsung Galaxy M12 (SM-M127F, Exynos 850 / 3830)

This document describes the current state of this device port, how to
build and flash it, and the non-obvious gotchas that were hit while
getting it to a stable, daily-usable state. It only covers what is
required to get postmarketOS booting and stable on this device (kernel,
device package, boot process). It does **not** document any desktop
environment or user-space software installed on top afterwards (window
manager, shell, NetworkManager frontend, etc.) — that part is
straightforward once the device boots reliably and is not
device-specific.

## Status

- Boots to a stable console / lightweight X11 window manager (tested
  with i3). No crashes or reboots once the fixes below are applied.
- Working: WiFi (via NetworkManager), audio (ALSA/PulseAudio), console
  and X11 screen rotation, Latin American keyboard layout, battery
  status, USB.
- **No GPU acceleration, no Wayland.** `CONFIG_DRM` is not set in this
  kernel (downstream vendor kernel, no mainlined DRM/KMS driver exists
  for this SoC's display controller). This rules out every Wayland
  compositor (phosh, sxmo, plasma-mobile, etc.) permanently, unless
  someone does the work of porting/writing a DRM driver. X11 works via
  `xf86-video-fbdev` (pure framebuffer, no acceleration, no dynamic
  rotation — see "Known issues" below).
- Docker/containerd: daemon starts but cannot create the default bridge
  network, see "Known issues".
- No camera. The camera/ISP kernel driver stack was intentionally
  stripped (see "Why the kernel config was changed").

## Prerequisites / build tooling notes

This device was built with `pmbootstrap` `3.0.0_alpha`. At the time of
this port, that specific version had a handful of bugs that prevented a
full device build from completing. If you hit any of the following
while building, these are pmbootstrap-side issues, not pmaports issues,
and may already be fixed in a newer pmbootstrap release — check before
patching:

- `apk_static.py`: a false "downgrade attack" detection triggers on
  perfectly valid `pkgrel` bumps (e.g. `1.0-r5` vs `1.0`), aborting the
  build.
- `helpers/apk.py`: `_compute_progress` fails to parse newer apk's
  progress-fd output, which appends a word (e.g. `install`) after the
  byte count on some lines.
- `build/init.py`: `pigz` is not installed into the native chroot,
  which crossdirect's compression wrapper needs.
- `install/partition.py`: occasional partition-table race condition
  right after partitioning (before `mkfs`); running `partprobe` /
  `udevadm settle` helps but did not fully eliminate the need to
  manually clean up stale loop devices and bind mounts between retries.
- apk intermittently reports a bare `1 error` with zero diagnostic
  detail during device package installs, even when every requested
  package installs successfully (verified by checking the installed
  db). Cause not found; can be worked around by treating it as
  non-fatal.

## Build & flash

Large file transfers over USB (both `heimdall` and Odin4) to this
device were unreliable — writing the full rootfs (`userdata.img`,
1.7GB+) consistently failed partway through regardless of cable/port.
The approach that worked reliably:

1. Build normally with `pmbootstrap install` targeting the
   `heimdall-bootimg` flash method.
2. Flash only the small partitions (`boot.img`, `dtbo.img`,
   `vbmeta.img`) via Odin4 (AP/BOOT/DTBO/VBMETA_SYSTEM slots). These
   are small (tens of MB) and transfer reliably.
3. Write the rootfs to an external SD card instead of internal
   `USERDATA`, using `dd` directly from a PC (`dd if=... of=/dev/sdX
   bs=4M status=progress`). Set `deviceinfo_external_storage="true"`
   (already set) and boot with the SD card inserted.
4. AVB verification must be disabled for the `VBMETA_SYSTEM` partition
   (matches `deviceinfo_flash_heimdall_partition_vbmeta`), since the
   generated boot image is not signed with Samsung's keys:
   `avbtool make_vbmeta_image --flags 2 ...` (flag 2 = verification
   disabled).

`boot.img` must fit within the `BOOT` partition's size (read the exact
size from the PIT table via `heimdall print-pit`, sectors × 512 bytes —
do not assume a round number). Two changes were needed to make it fit
after adding all the packages this port depends on:

- `deviceinfo_initfs_compression="lzma"` (not `xz` or `zstd:best` —
  those are not valid values for postmarketos-mkinitfs and are silently
  rejected/ignored).
- Stripping the camera/ISP kernel driver stack (see below).

## Why the kernel config was changed

- **Camera/ISP stack disabled** (`CONFIG_MEDIA_CAMERA_SUPPORT`,
  `CONFIG_VIDEO_EXYNOS_PABLO_ISP`, and ~40 related `CONFIG_CAMERA_CIS_*`
  / `CONFIG_CAMERA_ACT_*` / `CONFIG_CAMERA_FLASH_*` / postprocess
  options, plus `CONFIG_LEDS_SM5714`). This was purely to shrink
  `vmlinuz`/`Image` enough for `boot.img` to fit the `BOOT` partition.
  There is currently no camera support in this port as a result — if
  someone wants a working camera, these need to be re-enabled and
  another way found to reduce boot.img size (e.g. moving to an
  initramfs-less boot or a bigger custom partition layout).
- **`CONFIG_DEBUG_INFO` disabled**: tried as another potential size
  reduction. Confirmed this has **zero effect** on `vmlinuz`/`Image`
  size (it only affects the separate, non-flashed `vmlinux` debug
  binary). Kept disabled since it doesn't hurt, but don't expect it to
  help if you're chasing image size on a similar device.
- **`build-base` added to `makedepends`**: was missing a host
  compiler/`make` to build the kernel at all.

## Why the device package was changed

- **`watchdog` (package + default-runlevel service): this is the fix
  for a hard bootloop.** This device's bootloader/TrustZone starts the
  hardware watchdog before Linux boots
  (`CONFIG_WATCHDOG_HANDLE_BOOT_ENABLED` /
  `CONFIG_S3C2410_WATCHDOG`), and nothing pets it without a userspace
  daemon — the device hard-reboots a few seconds after reaching
  userspace. Without this, the device does not boot at all, regardless
  of what desktop/window manager is or isn't installed.
- **NetworkManager instead of raw `wpa_supplicant` + `dhcpcd`**:
  `networkmanager`, `-openrc`, `-wifi`, `-cli`, `-tui` added, with its
  own service enabled at default runlevel. `dhcpcd` is still a
  dependency (pulled in transitively) but its own service is
  intentionally **not** enabled, since it would otherwise fight
  NetworkManager over interface control.
- **`kbd` + `kbd-legacy` + `font-terminus`**: console keymap
  (`la-latin1`) and a larger console font (`ter-132b`), applied at boot
  via the `loadkeys`/`consolefont` OpenRC services.
  **Gotcha:** `kbd-bkeymaps` (which shows up first in a lot of generic
  guides) does **not** contain usable console keymaps — its `.bmap.gz`
  files are X11's binary keymap format. The package with real
  `.map.gz` console keymaps (including `la-latin1`) is `kbd-legacy`.
  Also note the OpenRC service that `kbd-openrc` ships is named
  `loadkeys`, not `keymaps`.
  The actual `/etc/conf.d/loadkeys` and `/etc/conf.d/consolefont` files
  are owned by `kbd-openrc`/`openrc` respectively, so this port edits
  them in place from `.post-install` (`sed -i`) instead of packaging
  its own copies — packaging a file that another package already owns
  causes a silent apk install failure.
- **Screen rotation**: `/etc/local.d/rotate.start` writes
  `3` to `/sys/class/graphics/fbcon/rotate_all` at boot.
  **Gotcha:** `fbcon=rotate:N` on the kernel cmdline has **no effect**
  on this simple-framebuffer driver — don't waste time on it. Also,
  writing to `/sys/class/graphics/fbcon/rotate` (without `_all`) only
  rotates whichever virtual terminal is active at the moment it's
  written, not the others — you need `rotate_all`.
- **`losetup` symlink fix** (`.post-install`): this build has no
  usr-merge, so the `losetup` package installs the binary to
  `/sbin/losetup`, but `mkinitfs`'s file hooks look for it at
  `/usr/sbin/losetup`. Symlinked in `.post-install` rather than
  packaged, to avoid an ownership conflict with the `losetup` package.
- **`wpa_supplicant` standalone service disabled** (`.post-install`):
  `wpa_supplicant-openrc` (pulled in as a dependency) adds itself to
  the default runlevel on its own. If both it and NetworkManager are
  running, the standalone daemon grabs the wifi interface first and
  NetworkManager reports the device as `unmanaged`
  (`nmcli device show` reason: "the device's type is unmanaged" — this
  message is misleading; it is not an actual udev/NetworkManager
  config exclusion, just a symptom of losing the interface to the
  other daemon). Fixed by removing
  `/etc/runlevels/default/wpa_supplicant` in `.post-install`.
- **`pigz` added to `makedepends`**: required by crossdirect's
  compression wrapper during the build.

## Known issues

- **Docker cannot start containers.** `dockerd` fails during bridge
  network setup:
  ```
  failed to add jump rules to ipv4 NAT table ... iptables failed:
  Warning: Extension addrtype revision 0 not supported, missing kernel module?
  ```
  Root cause: `CONFIG_NETFILTER_XT_MATCH_ADDRTYPE` and
  `CONFIG_BRIDGE_NETFILTER` are both disabled in the current kernel
  config. Everything else Docker needs (`NF_NAT`, `NF_TABLES`,
  `IP_NF_NAT`, `IP_NF_IPTABLES`) is already enabled. **Not yet fixed**
  in this kernel config — enabling those two options and rebuilding
  should resolve this specific error, but Docker's full kernel feature
  requirements (cgroups, namespaces, overlayfs) have not been
  exhaustively verified beyond this point, since the daemon fails
  before reaching them.
- **No GPU/Wayland**, see "Status" above — not fixable without a real
  DRM driver port.
- **`xf86-video-fbdev` has no dynamic RandR rotation support at all**
  (confirmed in the driver's own docs) — `xrandr --rotate` fails
  outright ("cannot use rotation... reflection none"). Screen rotation
  in X11 must be set statically via an `xorg.conf.d` snippet:
  ```
  Section "Device"
      Identifier "Framebuffer0"
      Driver "fbdev"
      Option "Rotate" "CCW"
  EndSection
  Section "Screen"
      Identifier "Screen0"
      Device "Framebuffer0"
  EndSection
  Section "ServerLayout"
      Identifier "Layout0"
      Screen "Screen0"
  EndSection
  ```
  A bare `Device` section without the `Screen`/`ServerLayout` sections
  wiring it in is silently ignored by Xorg's auto-configuration. Also,
  on this build Xorg only reads `/usr/share/X11/xorg.conf.d/` —
  `/etc/X11/xorg.conf.d/` is not consulted (confirmed via the Xorg
  log); check `Xorg.0.log` on any similar build rather than assuming.
- **Battery reporting is unreliable via generic tools that assume
  `BAT0`/`BAT1` naming** — this device's `power_supply` class device is
  named plain `battery`
  (`/sys/class/power_supply/battery/uevent`). Also, its
  `POWER_SUPPLY_CHARGE_NOW` field reports a near-zero bogus value
  while `POWER_SUPPLY_CAPACITY` is correct — any tool that computes
  percentage from charge_now/charge_full instead of reading `CAPACITY`
  directly will show 0%.

## Credits

Based on the initial `samsung-m12: new device` groundwork already
present in this fork
([Dust417/pmaports](https://gitlab.com/Dust417/pmaports), branch
`samsung-m12`), which itself branches from
[postmarketOS/pmaports](https://gitlab.com/postmarketOS/pmaports).

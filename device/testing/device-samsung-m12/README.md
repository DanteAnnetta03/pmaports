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

## Status: what works / what doesn't

**Works:**

- Stable boot (console and X11), no crashes or reboots once the fixes
  in this document are applied.
- WiFi, via NetworkManager.
- Audio playback (ALSA/PulseAudio).
- Console and X11 screen rotation (landscape).
- Latin American console keyboard layout, larger console font.
- Battery status reporting.
- USB (data).
- A lightweight X11 window manager (tested with i3; anything that
  doesn't need GPU acceleration should work the same way).

**Doesn't work / not supported:**

- **No camera.** The camera/ISP kernel driver stack was intentionally
  disabled to shrink the kernel image (see "Why the kernel config was
  changed"). Re-enabling it is possible but requires finding another
  way to fit `boot.img` in the `BOOT` partition.
- **Docker / containerd cannot create containers.** The daemon starts
  but fails setting up the default bridge network. Root cause and TODO
  below.
- **No GPU acceleration, no Wayland**, and no acceleration in X11
  either. Root cause and implications below.

**TODO: Docker support.** `dockerd` fails with:
```
failed to add jump rules to ipv4 NAT table ... iptables failed:
Warning: Extension addrtype revision 0 not supported, missing kernel module?
```
`CONFIG_NETFILTER_XT_MATCH_ADDRTYPE` and `CONFIG_BRIDGE_NETFILTER` are
both disabled in `config-samsung-m12.aarch64`; everything else Docker's
default bridge network needs (`NF_NAT`, `NF_TABLES`, `IP_NF_NAT`,
`IP_NF_IPTABLES`) is already enabled. Enabling those two options and
rebuilding the kernel should fix this specific error. **Not done yet**
in this fork — pending because it needs a full kernel
rebuild + reflash cycle to verify, and because Docker's kernel
requirements beyond basic networking (cgroups, namespaces, overlayfs
for image layers) have not been checked yet, since the daemon never
gets that far currently. Whoever picks this up should enable both
options, rebuild, retest `dockerd` in the foreground to see the next
error (if any), and iterate.

**TODO / unlikely to ever be fixed: no DRM/KMS, no GPU, no Wayland.**
`CONFIG_DRM` is not set anywhere in this kernel — confirmed by reading
the actual `.config`, not assumed from a symptom. This is a downstream
vendor (Samsung/Exynos) kernel with no mainlined, upstreamable DRM
driver for this SoC's display controller (Exynos 850 / 3830). Concretely
this means:
- No Wayland compositor can ever run on this kernel as-is (phosh, sxmo,
  plasma-mobile, wlroots-based anything — all require DRM/KMS). This is
  not a missing-package problem, it's a missing-driver problem.
- X11 only works through `xf86-video-fbdev`, a pure software
  framebuffer driver with **no 2D/3D acceleration of any kind** and no
  dynamic rotation support (see "Known issues" for the static rotation
  workaround).
- Any video playback, browser, or app that expects GPU-accelerated
  rendering will be slow or may not render at all; this is a hardware
  driver limitation, not something fixable by installing a different
  package.
- The only way to actually change this is porting or writing a real
  DRM/KMS driver for the Exynos 850 display controller (a large,
  separate kernel development effort, out of scope for this port).

## Dependencies

To build and flash this port from scratch you need, on your PC:

- **A patched `pmbootstrap`.** Plain upstream `pmbootstrap 3.0.0_alpha`
  has a handful of bugs that block a full device build from
  completing (see "pmbootstrap bugs hit during this port" below). This
  fork was built against
  [Dust417/pmbootstrap](https://gitlab.com/Dust417/pmbootstrap), branch
  `heimdall-dtbo`, with those bugs patched. These may already be fixed
  in a newer official pmbootstrap release — check the currently
  released version's changelog before assuming you need the patches.
- **`heimdall` >= 2.2.2, built from source.** Distro-packaged versions
  (e.g. `2.0.2` on Debian/Ubuntu) fail with libusb errors talking to
  this device. Build from
  [git.sr.ht/~grimler/Heimdall](https://git.sr.ht/~grimler/Heimdall);
  needs `libusb-1.0-0-dev` (or your distro's equivalent) to build.
- **Odin4** (Samsung's official Linux flashing tool). Used to flash
  `boot.img`/`dtbo.img`/`vbmeta.img` to the phone's internal
  partitions. Runs natively on Linux; needs the right udev rules to see
  the device in download mode (Odin4's own installer/docs cover this).
- **`avbtool`** (from Android's AVB tooling — e.g. `pip install
  avbtool`, or use the copy bundled with a Samsung/postmarketOS
  `devicepkg-dev`/mkbootimg toolchain if you already have one). Needed
  to build a `vbmeta.img` with verification disabled, since the kernel
  isn't signed with Samsung's keys.
- **A PC with an SD card reader.** Large transfers to this device over
  USB (both `heimdall` and Odin4) are unreliable — writing a full
  rootfs image (`userdata.img`, 1.7GB+) consistently failed partway
  through in this port regardless of cable/port. Writing the rootfs to
  an external SD card with `dd` from a PC, instead of flashing it to
  internal storage, avoids this entirely (see steps below).

### pmbootstrap bugs hit during this port

If you use plain upstream pmbootstrap and hit any of these, they are
pmbootstrap-side issues (not pmaports), fixed on the
`Dust417/pmbootstrap` `heimdall-dtbo` branch referenced above:

- `pmb/chroot/apk_static.py`: a false "downgrade attack" detection
  triggers on perfectly valid `pkgrel` bumps (e.g. `1.0-r5` vs `1.0`),
  aborting the build.
- `pmb/helpers/apk.py` (`_compute_progress`): fails to parse newer
  apk's progress-fd output, which appends a word (e.g. `install`)
  after the byte count on some lines.
- `pmb/build/init.py`: `pigz` is not installed into the native chroot,
  which crossdirect's compression wrapper needs.
- `pmb/install/partition.py`: occasional partition-table race
  condition right after partitioning (before `mkfs`); running
  `partprobe` / `udevadm settle` helps but did not fully eliminate the
  need to manually clean up stale loop devices and bind mounts between
  retries (`umount` any leftover `chroot_native/dev/install*` mounts
  and `losetup -d` the associated loop device before retrying if
  `mkfs` fails with exit code 1).
- `pmb/chroot/apk.py` (`install_run_apk`): apk intermittently reports a
  bare `1 error` with zero diagnostic detail during device package
  installs, even when every requested package installs successfully
  (verified by checking the installed db afterwards). Cause not found;
  worked around by treating it as non-fatal instead of aborting.

## Building the images

1. Clone the patched `pmbootstrap` (`heimdall-dtbo` branch) and this
   pmaports fork (`samsung-m12` branch).
2. `pmbootstrap init` — pick vendor `samsung`, codename `m12`, the
   `testing` channel, and no UI (or any UI that doesn't need GPU
   acceleration — see "Status" above for why).
3. `pmbootstrap install` — this builds `linux-samsung-m12` and
   `device-samsung-m12` (and their dependencies) and produces, inside
   the pmbootstrap work directory: a `boot.img` (kernel + initramfs,
   Android boot image format), a `dtbo.img`, and a raw rootfs image.
4. Build `vbmeta.img` with verification disabled, targeting the
   `VBMETA_SYSTEM` partition (matches
   `deviceinfo_flash_heimdall_partition_vbmeta`):
   `avbtool make_vbmeta_image --flags 2 -o vbmeta.img` (flag `2` =
   verification disabled; adjust padding/size to match the
   `VBMETA_SYSTEM` partition's actual size from your device's PIT
   table, see next step).
5. Read the real partition sizes with `heimdall print-pit` (size in
   sectors × 512 bytes — do not assume round numbers, they vary by
   firmware region/revision). `boot.img` must fit within the `BOOT`
   partition; this port needed `deviceinfo_initfs_compression="lzma"`
   (`xz`/`zstd:best` are not valid postmarketos-mkinitfs values and are
   silently ignored) plus stripping the camera/ISP kernel driver stack
   (see "Why the kernel config was changed") to fit.
6. Package `boot.img`, `dtbo.img`, and `vbmeta.img` into a `.tar.md5`
   for Odin4 (a plain tar with a trailing md5sum line appended).
   **Gotcha:** the md5sum line inside the file must reference the
   short relative filename (e.g. `mypackage.tar`), not a full/absolute
   path, or Odin4 fails to parse the file and rejects it.
7. Flash that `.tar.md5` with Odin4 (AP slot) — this writes
   `boot.img`→`BOOT`, `dtbo.img`→`DTBO`, `vbmeta.img`→`VBMETA_SYSTEM`,
   per the `deviceinfo_flash_heimdall_partition_*` mapping.
8. Write the rootfs image produced in step 3 directly to an SD card
   from your PC: `dd if=<rootfs image> of=/dev/sdX bs=4M
   status=progress` (double-check the device node — this overwrites
   the entire card). `deviceinfo_external_storage="true"` is already
   set, so the device looks for a bootable rootfs on external storage.
9. Insert the SD card and boot.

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

For Docker and the DRM/GPU/Wayland situation, see the TODO items under
"Status: what works / what doesn't" above.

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

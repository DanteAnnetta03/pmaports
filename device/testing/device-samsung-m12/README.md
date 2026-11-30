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
- Running from the phone's internal storage (`USERDATA`, ~110 GB), no SD
  card needed. See "Installing to internal storage".
- **Touchscreen**, on the ILITEK ILI7806S panel (`lcdtype=0xAA7250`),
  which is the one confirmed on the author's unit. See "Touchscreen".
- WiFi, via NetworkManager.
- Console keyboard layout (`la-latin1`), larger console font.
- Battery status reporting.
- USB (data).
- A lightweight X11 window manager (tested with i3, and with XFCE +
  LightDM once the kernel compatibility patches below are applied;
  anything that doesn't need GPU acceleration should work the same way).
- The screen runs in its native **portrait** orientation. Rotation was
  removed on purpose, see "Why the device package was changed".

**Not verified on the other panel variants:** the M12 ships with one of
several panels, each with its own touch controller (Novatek NT36525 /
NT36675, or ILITEK). Only the ILITEK one has been tested on real
hardware. See "Touchscreen".

**Doesn't work / not supported:**

- **No audio for now.** The ALSA PCMs exposed by `samsung-abox` crash
  the kernel (`__memset` in `snd_pcm_hw_params`) as soon as PipeWire's
  WirePlumber probes them, and the phone reboots (`reset_reason=4`).
  Workaround while the broken PCM is not identified: disable WirePlumber's
  ALSA monitor with
  `/etc/wireplumber/wireplumber.conf.d/51-m12-disable-alsa.conf`
  (`monitor.alsa = disabled`). Not yet part of the device package.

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

- **`pmbootstrap` 3.11.1 or newer (official).** The bugs listed under
  "pmbootstrap bugs hit during this port" were found on
  `3.0.0_alpha`, and the old `heimdall-dtbo` fork based on it
  ([DanteAnnetta03/pmbootstrap](https://github.com/DanteAnnetta03/pmbootstrap))
  no longer works against current Alpine edge (the install fails with
  `var/run: Is a directory`). Use the official release, which already
  supports `heimdall-bootimg` with a dtbo partition and
  `deviceinfo_flash_sparse`. Its `pmbootstrap.py` runs straight from a
  checkout (`git checkout 3.11.1`).
- **`heimdall` >= 2.2.2, built from source.** Distro-packaged versions
  (e.g. `2.0.2` on Debian/Ubuntu) fail with libusb errors talking to
  this device. Build from
  [git.sr.ht/~grimler/Heimdall](https://git.sr.ht/~grimler/Heimdall);
  needs `libusb-1.0-0-dev` (or your distro's equivalent) to build.
- **Odin4** (Samsung's official Linux flashing tool). Used to flash
  `boot.img`/`dtbo.img`/`vbmeta.img` to the phone's internal
  partitions. Runs natively on Linux; needs the right udev rules to see
  the device in download mode (Odin4's own installer/docs cover this).
- **`avbtool`**: use `avbtool.py` from AOSP's
  [`platform/external/avb`](https://android.googlesource.com/platform/external/avb)
  (`python3 avbtool.py`). The PyPI `avbtool` package is not the same
  tool. Needed to build a `vbmeta.img` with verification disabled, since
  the kernel isn't signed with Samsung's keys. Its output flag is
  `--output`, not `-o`.
- **`lz4`, `simg2img`** (`android-tools` / `android-sdk-libsparse-utils`):
  used by `scripts/m12-pack.sh` and to turn the sparse rootfs back into
  a raw image for `dd`.

### pmbootstrap bugs hit during this port

These were hit on the old `3.0.0_alpha` pmbootstrap and are kept for
reference only. They are pmbootstrap-side issues (not pmaports), worked
around on the old `heimdall-dtbo` fork. The current official 3.11.1
release is what this port is built with now and does not need them (the
fork's "treat `1 error` as non-fatal" workaround in particular hides real
failures with current Alpine edge, so do not use it):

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

1. Clone the official `pmbootstrap` (tag `3.11.1` or newer) and this
   pmaports fork (branch `samsung-m12-main`, which is rebased on
   current upstream `main`).
2. `pmbootstrap init` — pick vendor `samsung`, codename `m12`, the
   `testing` channel, and no UI (or any UI that doesn't need GPU
   acceleration — see "Status" above for why; Sxmo's X11 flavour
   `postmarketos-ui-sxmo-de-dwm` is the recommended touch UI).
3. `pmbootstrap install` — this builds `linux-samsung-m12` and
   `device-samsung-m12` (and their dependencies). Because
   `deviceinfo_flash_sparse="true"` is set, the rootfs is produced as an
   Android **sparse** image. Run `pmbootstrap export <dir>` to get
   `boot.img`, `dtbo.img` and `samsung-m12.img` in one place.
4. Read the real partition sizes with `heimdall print-pit` (size in
   sectors × 512 bytes — do not assume round numbers, they vary by
   firmware region/revision). `boot.img` must fit within the `BOOT`
   partition, which is **44 MiB** on the author's unit; this port needed
   `deviceinfo_initfs_compression="lzma"` (`xz`/`zstd:best` are not valid
   postmarketos-mkinitfs values and are silently ignored) plus stripping
   the camera/ISP driver stack and unused touch firmware (see "Why the
   kernel config was changed") to fit.
5. Package the small images for Odin4 with the guide's
   `scripts/m12-pack.sh <export-dir> <out-dir>`. It checks that
   `boot.img` fits `BOOT`, builds a `vbmeta.img` with AVB verification
   disabled (`--flags 2`, the kernel isn't signed with Samsung's keys)
   and writes `m12-boot.tar.md5` (`boot.img`→`BOOT`, `dtbo.img`→`DTBO`,
   `vbmeta.img`→`VBMETA_SYSTEM`) and `m12-userdata.tar.md5`.
   **Gotcha:** the md5sum line inside a `.tar.md5` must reference the
   short relative filename, not a full path, or Odin4 rejects it.
6. Flash `m12-boot.tar.md5` with Odin4 (AP slot) with the phone in
   Download Mode.
7. Install the rootfs on internal storage, see the next section.

## Installing to internal storage

The rootfs lives on `USERDATA` (`/dev/mmcblk0p38`, `PARTNAME` `userdata`,
~110 GB: its block count is 0 in the PIT, i.e. "the rest of the disk").
No SD card is involved.

### What does not work: flashing USERDATA through Odin4

`m12-userdata.tar.md5` (the rootfs as an LZ4-compressed sparse image) is
still produced by `m12-pack.sh`, but **flashing it fails**. The
bootloader answers `BOOTLOADER_FAIL` when the session ends:

| Test (Odin4, to `USERDATA`) | Result |
|---|---|
| full rootfs, 590 MB LZ4 (1.12 GB expanded) | `EndSequenceFlash failed with BOOTLOADER_FAIL (code=-101)` |
| 1 MiB test image | `EndSession failed with BOOTLOADER_FAIL (code=-1)` |
| 49 KB test image | `EndSession failed with BOOTLOADER_FAIL (code=-1)` |
| 8 MiB `dtbo.img` to `DTBO` | `Flashing completed successfully.` |

So the failure is **not about size or transfer reliability**: a 49 KB file
fails the same way and an 8 MiB one to another partition works. An
earlier note in the install guide blamed "large USB transfers being
unreliable"; that was wrong, because the sparse/LZ4 image is far smaller
and fails identically. The bootloader refuses to write `USERDATA` in this
state for a reason that has not been identified yet (candidates: a
locked bootloader / OEM lock, or a protection specific to this partition).
Anyone who finds the cause should replace this section.

### What works: write it from the initramfs over USB mass storage

The postmarketOS initramfs can expose any block device over USB, which
bypasses the Download Mode protocol entirely:

1. Flash `m12-boot.tar.md5` as usual, and boot. The initramfs cannot
   find a root filesystem and drops to its debug shell (also reachable
   with `pmos.debug-shell` on the kernel cmdline).
2. Expose `USERDATA` to the PC. Either from the shell:
   `setup_usb_storage_configfs /dev/mmcblk0p38`, or set
   `pmos.usb-storage=/dev/mmcblk0p38` on the kernel cmdline.
3. On the PC, the phone shows up as a mass-storage disk. Convert the
   sparse image and write it (**check the device node with `lsblk`
   first: `dd` overwrites whatever it is pointed at**):
   ```sh
   simg2img samsung-m12.img samsung-m12.raw.img
   sudo dd if=samsung-m12.raw.img of=/dev/sdX bs=4M status=progress
   sync
   ```
4. Reboot. The initramfs finds the root filesystem by its `pmOS_root`
   label on the internal partition.

The raw image is only as big as the filesystem `pmbootstrap` built
(~2 GB), not the whole partition; growing it to use the ~110 GB is a
separate step after boot (`resize2fs /dev/mmcblk0p38`) and has not been
automated or documented as tested here.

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
- **ILITEK touch driver enabled** (`CONFIG_TOUCHSCREEN_ILITEK_ILI9881X`
  and `_SPI`): it was disabled in the initial port. See "Touchscreen".
  `touch_fw_m12_only.patch` keeps only the M12 firmware blobs embedded
  in the kernel (ILITEK adds ~1.4 MB, half of it A12s hex files the M12
  never loads), so `boot.img` still fits in `BOOT`.
- **`build-base` added to `makedepends`**: was missing a host
  compiler/`make` to build the kernel at all.

## Touchscreen

The M12 ships with one of several TDDI panels, and the touch controller
is chosen by the driver from the `lcdtype=` value the bootloader passes
on the kernel cmdline (an `early_param` in `panel_drv.c`):

| `lcdtype` | Panel / controller | Config |
|---|---|---|
| `0xaa240`, `0xa1240` | Novatek NT36525 (CSOT / DTC) | `CONFIG_TOUCHSCREEN_NT36xxx_HOSTDL_SPI` (already `=y`) |
| `0x1af240` | Novatek NT36675 (LTPS) | same as above |
| `0xa7250`, `0xaa7250` | ILITEK ILI9881X / ILI7806S | `CONFIG_TOUCHSCREEN_ILITEK_ILI9881X(_SPI)` |

**Confirmed on hardware:** the author's unit reports `lcdtype=11170384`
(`0xAA7250`, ILITEK ILI7806S, 720x1600 @ 90 Hz). With the ILITEK driver
enabled and `ili9881x_spi_overread.patch` applied, the touch firmware
(`16.6.9.0`) loads and the touchscreen works. The Novatek variants were
already enabled but have **not** been tested.

`ili9881x_spi_overread.patch` fixes out-of-bounds reads when building SPI
write packets: both copies add the 1-3 byte header length to `wlen`
before copying the payload. Newer GCC rejects this at compile time
(`__read_overflow2` through FORTIFY_SOURCE), so the driver does not build
with a current toolchain without it.

To find out which panel a unit has:
```sh
cat /proc/cmdline | tr ' ' '\n' | grep lcdtype
dmesg | grep -i -E "nvt|ili|tsp"
cat /proc/bus/input/devices
```

## Kernel 4.19 vs. current userspace

The vendor kernel is 4.19, but current Alpine edge userspace assumes
5.x. Several failures that looked like desktop bugs were missing kernel
features. Three are fixed with backports in `linux-samsung-m12`:

- **`faccessat2.patch`** (upstream c8ffd8bcdad2, Linux 5.8). musl
  implements `faccessat(..., AT_SYMLINK_NOFOLLOW)` through `faccessat2`
  and returns `EINVAL` when it is missing, so GLib >= 2.80 treats files
  as absent. xfce4-panel drops all its launchers and exits.
- **`waitid_p_pidfd.patch`** (`P_PIDFD` part of 3695eae5fee0, Linux 5.4).
  The kernel already had `pidfd_open()` and `CLONE_PIDFD`, but not
  `waitid(P_PIDFD)`. GLib then reports children as exited immediately,
  LightDM kills the X session seconds after it starts.
- **`proc_fdinfo_ptrace_read.patch`** (7bc3fa0172a4, Linux 5.14). fdinfo
  was `0400` and owned by the dump owner, so a process that dropped
  privileges could not read its own. polkitd resolves callers through the
  `Pid:` line of a pidfd's fdinfo, so every authorization failed with
  "Process not found".

Two more are userspace workarounds that are **not packaged yet**:

- **bubblewrap >= 0.11 needs the new mount API** (`open_tree` /
  `move_mount`, Linux 5.2), so every sandbox fails with "Can't open
  source /usr: Function not implemented", and glycin (used by GTK to load
  icons) aborts instead of falling back. Workaround: a `bwrap` shim in
  `/usr/local/bin` that prints the error glycin expects ("No permissions
  to create a new namespace") and exits 1, so it runs loaders
  unsandboxed. Copy kept in the author's `flash/m12-bwrap-shim.sh`.
- **Without DRM, elogind reports `CanGraphical=no`** and LightDM never
  opens a session. Workaround: a udev rule giving `fb0` the
  `master-of-seat` tag (`TAG+="master-of-seat"`).

When a new app fails oddly, suspect a missing syscall first (look for
`ENOSYS`/`EINVAL` in the logs).

## Why the device package was changed

- **`watchdog` (package + default-runlevel service): this is the fix
  for a hard bootloop.** This device's bootloader/TrustZone starts the
  hardware watchdog before Linux boots
  (`CONFIG_WATCHDOG_HANDLE_BOOT_ENABLED` /
  `CONFIG_S3C2410_WATCHDOG`), and nothing pets it without a userspace
  daemon — the device hard-reboots a few seconds after reaching
  userspace. Without this, the device does not boot at all, regardless
  of what desktop/window manager is or isn't installed.
  **Current Alpine:** the standalone `watchdog` package no longer ships an
  init script. `/etc/init.d/watchdog` is busybox's (`busybox-openrc`) and
  refuses to start with "WATCHDOG_DEV is not set", after which the
  hardware watchdog reboots the phone as soon as the UI comes up. The
  package therefore depends on busybox's service only, and
  `.post-install` sets `WATCHDOG_DEV="/dev/watchdog"` in
  `/etc/conf.d/watchdog` (a file owned by `busybox-openrc`, so edited in
  place with `sed`).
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
- **No screen rotation (removed).** Earlier versions rotated the console
  to landscape from `/etc/local.d/rotate.start`. That script is gone: the
  panel's native orientation is portrait, which is what touch UIs (Sxmo)
  expect, and a rotated X11 screen would also need the touchscreen
  coordinates remapped. If you still want a landscape console, the only
  thing that works is writing `3` to
  `/sys/class/graphics/fbcon/rotate_all` at boot (`fbcon=rotate:N` on the
  cmdline has **no effect** on this simple-framebuffer driver, and
  `.../fbcon/rotate` without `_all` only rotates the active VT).
- **Sparse rootfs** (`deviceinfo_flash_sparse="true"`): `pmbootstrap`
  builds the rootfs as an Android sparse image (small, and the format
  Samsung's flashing tools expect). It does **not** make Odin4 able to
  write `USERDATA`, see "Installing to internal storage"; convert it with
  `simg2img` before writing it with `dd`.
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
  outright ("cannot use rotation... reflection none"). A static rotation
  can be set via an `xorg.conf.d` snippet, but then the touchscreen
  needs a matching coordinate transformation, which is why this port
  stays in portrait:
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

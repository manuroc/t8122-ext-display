# External DisplayPort on a MacBook Air 15" M3 (J615), from Fedora Asahi

A pinned, reproducible-as-far-as-we-could-check recipe, written from one machine.
Read "Before you start" first: for most people this is **not** the best route.

## Before you start

**If you just want an external monitor on an M3 Air, use Aurora Silicon's own
distribution instead of building this by hand.** Its edge builds already list
J615 external display as partially working (USB-C DP alt mode, 1080p,
unplug/replug OK, no DP audio) on the project's hardware-validation board
(`aurora-silicon/hardware-validation`, `Boards/j615.md`, row "External display";
linux issue #4301). The kernel/bootloader work that makes this possible is
Aurora Silicon's (see Credits), not ours.

This document is for people who are on **Fedora Asahi Remix**, want to stay there,
and are willing to build a kernel and a bootloader. It records one working path
and every trap on it. It is a **snapshot of 2026-12-14**: the upstream repos move
daily, and parts of what is below are already superseded (flagged inline).

What was tested, exactly:

| | |
|---|---|
| machine | MacBook Air 15" M3 2024, J615, SoC T8122 |
| iBoot / macOS firmware | **14.7** (not 27.x - the 27.x path is untested here) |
| OS | Fedora Asahi Remix 44, KDE, **X11** session |
| kernel | `omacom/linux-aurora` branch `carry/aurora-7.3.0-14`, commit `508e6329d3ba2081c37199f9e4a782e54696ca96` |
| bootloader | `omacom/m1n1` branch `carry/aurora-7.3`, commit `9b67d7f45e0c1e70ad006dbcb6ad7a66a9b7939d` ("aura" 1.0.0b13) + `patches/0002` |
| stage 1 | Fedora Asahi's stock m1n1 stage 1, which loads `/boot/efi/m1n1/boot.bin` |
| monitor | 3440x1440 @ 100 Hz, 10 bpc, USB-C to DisplayPort |
| result | works; one display at a time (see "What you cannot have") |

Both pinned commits exist upstream today and the named branches had not moved
past them when checked (2026-12-15).

## What is actually required

Only three things are needed to get the second display controller (`dcpext`) up:

1. **A kernel that has the Aurora display work** - the display gate, the `fbdma`
   framebuffer mirror, a real iomfb 14.7 stack. Stock Fedora/Asahi kernels cannot
   drive the T8122 panel at all and froze the machine when `appledrm` was loaded
   (see `what-it-took.md`). Do not load `appledrm` on a stock kernel.
2. **Rust and the PMP driver in that kernel** (`CONFIG_RUST=y`,
   `CONFIG_APPLE_PMP=y`). Aurora's own `aurora_defconfig`/`asahi.config` set
   `CONFIG_RUST=y` and `APPLE_PMP` is `default y` on Apple SoCs; our kernel
   lacked them only because our `.config` descended from Fedora's 7.3.4-401
   config (its `CONFIG_BUILD_SALT` still says so). If you start from Aurora's
   config you will probably not hit this. We did not test that.
3. **The aura bootloader with two config lines** in `boot.bin`:
   `chosen.asahi,t8122-dcp=1` (arms the display handoff) and
   `chosen.asahi,t8122-dcpext=1` (reserves the external DCP's firmware). Both are
   required; the second only takes effect if the first published
   `apple,t8122-handoff`.

None of these is a hand-edited device tree. The final `boot.bin` contains the
kernel build's own DTBs (see "Assemble boot.bin"). We did spend weeks on a
hand-patched DTB and custom drivers; none of it is in the working stack
(`what-it-took.md`).

## Hazards (read before touching `/boot`)

1. **`update-m1n1` and kernel installs destroy aura.** `/usr/lib/kernel/install.d/15-update-m1n1.install`
   runs on every kernel add/remove and regenerates `boot.bin` from Fedora's
   *stock* m1n1 (`/usr/lib64/m1n1/m1n1.bin`). That replaces aura and drops the
   config lines, and nothing errors. It happened to us on `make install` and on
   `dnf remove kernel*`. After **any** kernel operation, re-check:
   `strings -a /boot/efi/m1n1/boot.bin | grep -c 'handoff NOT published'` is `2`
   for aura and `0` for stock (our count; use it as a presence test only).
2. **`/boot` is small (974 MB here).** Install modules with `INSTALL_MOD_STRIP=1`
   *before* running dracut; unstripped, the initramfs reached 266 MB and dracut
   died with ENOSPC, leaving a truncated image.
3. **Exit codes lie.** `make` returned 0 twice while building nothing (a bindgen
   alignment abort printed to stdout; a stale `include/config/auto.conf`).
   Verify by artifact: timestamp of `arch/arm64/boot/Image`, `.ko` count.
   `cp -a` of an old `.config` keeps its old mtime and can make `make` skip
   reconfiguration; `touch .config` and run `make syncconfig`.
4. **Verify modules in the initramfs by extraction, not `lsinitrd | grep`.**
   `lsinitrd <img> | grep` shows a filename and size, not the version. Extract
   (`lsinitrd -f usr/lib/modules/<rel>/...`) and compare sha256.
5. **Thermal.** The Air is fanless (critical trip 110 C). With the
   `throughput-performance` tuned profile three builds ended in a firmware
   hardware-protection shutdown. Use `tuned-adm profile balanced` and cap
   frequencies (below). Capping frequency worked better than reducing `-j`.
6. **Do not read or write ATC PHY register windows from an out-of-tree module.**
   Reading ungated blocks hung the interconnect and froze the machine several
   times during our AUX investigation (the `atc*_cio_usb` power domains were
   off). If you must poke those registers, power the domain first.
7. **Keep a way back**: a second boot entry with `modprobe.blacklist=appledrm` on
   the kernel command line, a copy of `boot.bin` *outside* the ESP, and macOS to
   re-bless from.
8. **Older kernels must not see this `boot.bin`.** The bootloader's own source
   comment says a kernel older than linux-aurora 7.2.11.aurora15 enables dcpext
   and the internal DCP then crashes, leaving the panel dark.

## Procedure

Variables used below: `KDIR` = kernel tree, `KREL` = `$(make -s kernelrelease)`.

### 1. Build the kernel

```sh
git clone https://github.com/omacom/linux-aurora.git && cd linux-aurora
git checkout 508e6329d3ba2081c37199f9e4a782e54696ca96
git apply ../t8122-ext-display/patches/0001-drm-apple-bound-typec-relink-recovery.patch   # optional: see analysis/bound-typec-relink-loop.md
zcat ../t8122-ext-display/config/config-7.3.0+-j615.gz > .config
```

`config/config-7.3.0+-j615.gz` is the exact `.config` of the working kernel
(GPU driver `DRM_ASAHI` deliberately **off**). Needs `CONFIG_RUST=y`, so you need
a Rust toolchain: `rust`, `rust-src`, and **`rustfmt` matching your rustc**
(without it a bindgen alignment check false-fails at line 1), plus clang/libclang.
Then build the in-tree patched bindgen once (about 4 minutes, needs network):

```sh
python3 tools/aurora-bindgen/build.py     # expect: BUILT_AND_COMPILE_TESTED
```

Do **not** set `BINDGEN=` or `LIBCLANG_PATH`; both were dead ends (the cause was
a libclang >= 22 empty-struct layout change, fixed by the patched bindgen).

The standard kernel build dependencies (gcc, make, flex, bison, openssl-devel,
elfutils-libelf-devel, bc, perl, dwarves) are needed too; we did not record the
exact `dnf` transaction, so treat that list as a starting point.

```sh
sudo tuned-adm profile balanced
echo 2600000 | sudo tee /sys/devices/system/cpu/cpufreq/policy0/scaling_max_freq   # ~2.42 GHz
echo 2000000 | sudo tee /sys/devices/system/cpu/cpufreq/policy1/scaling_max_freq   # ~1.48 GHz
nice -n 15 make -j6          # about 35 minutes; stayed at 72-88 C for us
```

Check the artifact, not the exit code:

```sh
ls -l arch/arm64/boot/Image arch/arm64/boot/vmlinuz.efi
grep -E '^CONFIG_(RUST|APPLE_PMP)=' .config                # both =y
```

The release string was `7.3.0+` (the `+` is our uncommitted patch). Restore the
frequency caps afterwards (we used 4056000 / 2748000).

### 2. Install the kernel

```sh
sudo cp /boot/efi/m1n1/boot.bin ~/boot.bin.pre-kernel          # a copy OUTSIDE the ESP
sudo INSTALL_MOD_STRIP=1 make modules_install                  # strip BEFORE dracut
sudo make install                                              # first time only: creates the boot entry
```

`make install` will run the m1n1 hook and replace `boot.bin` with stock m1n1.
On a fresh Fedora Asahi that is harmless (it was already stock). Later kernel
updates, once aura is installed, should be done as
`modules_install`, `cp arch/arm64/boot/vmlinuz.efi /boot/vmlinuz-$KREL`,
`dracut --force /boot/initramfs-$KREL.img $KREL`, **not** `make install`.

Verify the initramfs by extraction (hazard 4), then confirm the Rust PMP driver
is in the image you built:

```sh
nm vmlinux | grep -c apple_pmp          # we saw 341
```

### 3. Build aura

```sh
git clone https://github.com/omacom/m1n1.git aura && cd aura
git checkout 9b67d7f45e0c1e70ad006dbcb6ad7a66a9b7939d
git apply ../t8122-ext-display/patches/0002-aura-t8122-oslog-in-rsv.patch
make USE_CLANG=1                         # about 16 s; output: build/aura.bin
strings -a build/aura.bin | grep -m1 '##aura_ver##'
```

Honest limits on this step:

- We **could not reproduce the deployed `aura.bin` byte-for-byte.** A clean
  checkout plus the patch, built as above, links fine but hashes differently, as
  did four flag combinations (`RELEASE=1`, `CHAINLOADING=1`, both, and
  `BUILTIN_LOGO=aurora`). The exact flags used for the deployed binary were not
  recorded. So verify **behaviour** (step 5), not a hash.
- Pristine `HEAD` with no patch also builds with `make USE_CLANG=1`, so no
  Makefile change is needed. (An uncommitted Makefile tweak in our tree turned
  out to be unnecessary and is not published.)
- Patch `0002` is a **backport for this old branch only.** Current
  `aurora-silicon/aura` `main` removed `.oslog_in_rsv` and accepts such a
  `/memreserve/` for every SoC, so it does not need (and will not compile with)
  this patch. If you can use current aura, do; we did not test it with this
  kernel. Note current `main` names the opt-in `aurora,t8122-dcp` - read its
  `docs/boot-options.md`.
- The overlap behind that patch is **still present** on the working boot: aura
  publishes `/sys/firmware/devicetree/base/chosen/asahi,aura-oslog-overlap`
  (raw bytes `00 00 01 00 02 53 40 00 00 00 00 00 00 02 00 00`, which looks like
  base `0x10002534000`, size `0x20000` as two big-endian u64 - our reading, not
  documented). Aura's own log warns the DCP coprocessor "may have changed aura
  there". Nothing broke over hours of use; that is not a proof.

### 4. Assemble `boot.bin`

```sh
T=$KDIR/arch/arm64/boot/dts/apple
UB=/usr/share/uboot/apple_m1/u-boot-nodtb.bin        # uboot-images-armv8 2026.07
{
  cat build/aura.bin
  cat $T/t6*.dtb $T/t81*.dtb
  gzip -c "$UB"
  printf 'chosen.asahi,t8122-dcp=1\nchosen.asahi,t8122-dcpext=1\n'
} > ~/boot.bin.new
sudo tail -c 100 ~/boot.bin.new | strings -a      # expect exactly the two chosen.* lines
```

This is `update-m1n1`'s own recipe with `aura.bin` substituted for the stock
m1n1 and the kernel's DTBs for Fedora's. Given our `build/aura.bin`, it
reproduced the live `boot.bin` **byte-for-byte** (sha256 `8ec61b9bb58cdf53...`),
both from the build-tree DTBs and from the installed ones. The config lines
must be plain newline-terminated text at the very end; do not add a NUL
terminator. The DTBs here are the kernel build's own; the `t8122-j615.dtb` in it
(sha256 prefix `4c0de3e7c99e`) carries the `dcpext` node, `fbdma` child and
`apple,no-shared-display-dart`.

Do not count `chosen.asahi,t8122-dcpext=1` across the whole file and expect 1: it
appears twice (once as aura's own diagnostic string). Read the tail.

Install, with two backups first:

```sh
sudo mkdir -p /boot/efi/m1n1/backups
sudo cp /boot/efi/m1n1/boot.bin /boot/efi/m1n1/backups/boot.bin.pre-aura.$(date +%Y%m%d-%H%M%S)
sudo cp ~/boot.bin.new /boot/efi/m1n1/boot.bin
```

### 5. Reboot and verify, in this order

Each check isolates one layer, so a failure tells you where to look.

```sh
# a. aura published the display handoff (the layer patch 0002 is about)
test -e /proc/device-tree/soc/dcp@28ec00000/apple,t8122-handoff && echo handoff-ok
cat /proc/device-tree/chosen/asahi,t8122-dcp          # 1
# b. aura reserved the external DCP firmware (the dcpext line)
od -An -tu4 /proc/device-tree/soc/dcp@31ac00000/apple,t8122-dcpext-firmware-ready
tr -d '\0' < /proc/device-tree/soc/dcp@31ac00000/status   # okay
# c. the Rust PMP driver bound
readlink /sys/bus/platform/devices/2d0500000.pmp/driver   # .../apple_pmp
# d. the internal panel is now driven by appledrm, not simplefb
dmesg | grep -E 'display started|apple-t8122-display'
ls /sys/class/drm/
```

Then plug the monitor and look for:

```
apple-dcp 31ac00000.dcp: PMP acknowledged the DISPEXT request
apple-dcp 31ac00000.dcp: DCP booted
apple-dcp 31ac00000.dcp: DCP is_main_display: 0
apple-dcp 31ac00000.dcp: fbdma: framebuffers mirrored through /soc/dcp@31ac00000/fbdma
apple-drm display-subsystem: bound 31ac00000.dcp (ops dcp_comp_ops)
dcp_hotplug() connected:1 valid_mode:0 nr_modes:32
set_digital_out_mode "3440x1440": 100 543500 3440 3488 3552 3600 1440 1443 1453 1510 0x48 0x0
set_digital_out_mode finished:8276 / 8500
```

### Symptoms and causes

| symptom | cause | where it was seen |
|---|---|---|
| `apple,t8122-handoff` absent on `dcp@28ec00000` | aura bailed on the `__OS_LOG` overlap | pre-patch aura; aura log "armed, but handoff NOT published" |
| `apple-t8122-display: ... left disabled: the boot loader did not reserve its firmware` | `dcpext=1` line missing, or handoff not published | `display-gate.c` |
| `apple-dcp 31ac00000.dcp` probe `-110` / ETIMEDOUT, `2d0500000.pmp` has no driver | kernel built without Rust/`APPLE_PMP` | our first aurora kernel |
| `boot.bin` back to stock after a kernel op | the `15-update-m1n1.install` hook | `make install`; `dnf remove kernel*` |
| `appledrm` loads, console lost, SMC forced shutdown minutes later | stock kernel, no D(582) path (`create_default_fb_surface` fails at 2880x1864) | stock Fedora 7.3.4 |
| `No space left on device` in dracut | unstripped modules | before `INSTALL_MOD_STRIP=1` |
| build "succeeds" but nothing changed | stale `auto.conf` / bindgen abort | hazard 3 |

## Reading display state, and using the monitor

`/sys/kernel/debug/dri/*/state`: trust `plane_mask`, not `active`. A CRTC with
`active=1 plane_mask=0` is on and scanning nothing. The `swap N complete` log
line prints only for the first three swaps (`if (swaps <= 3)`, `iomfb_v14_7.c`),
so it is not a liveness signal either.

On this driver `xrandr` is unreliable (returned 0 while attaching nothing, or
failed with `Configure crtc 1 failed`). Use `kscreen-doctor`, and **disable the
other output first**:

```sh
kscreen-doctor output.eDP-1.disable; sleep 3
kscreen-doctor output.DP-1.enable output.DP-1.mode.3440x1440@100 output.DP-1.position.0,0 output.DP-1.priority.1
```

### What you cannot have

Both screens side by side under X11. This is a driver rule, not configuration:
`iomfb_v14_7_plane.h:43-45` rejects an internal-panel plane unless the
framebuffer is exactly the mode's size, and Xorg's ShadowFB gives every CRTC one
screen-wide buffer. Details and evidence: `x11-two-panel-limitation.md`.
Also absent: GPU acceleration (no render node; deliberately out of scope here).

## Not covered / unknown

- Firmware 27.x. `dcp.c` pins the 27.2 DCP image UUID and refuses an unpinned
  27.x image; we run 14.7 and did not test that path.
- Other M3 boards. Per the bootloader source the 13" Air (J613) gets the dcpext
  switch by default and J615/J504 do not; we did not test J613.
- Current `aurora-silicon` `main` for the kernel or aura with this recipe.
- Suspend/resume, lid close, DP audio, HDR, multiple monitors, docks.
- Stability: a separate `ep:27` / `ep:2b` AFK flood on the dcpext
  (`expected announce but got 0xc0`) was seen and is unfixed; see
  `what-it-took.md`.

## Credits

The display gate, `fbdma` mirror, iomfb 14.7 stack and the J615 device tree are
Aurora Silicon work (`omacom/linux-aurora`, `omacom/m1n1`, now `aurora-silicon/*`);
J615 dcpext is PR #356 by ericjuta (still open when checked on 2026-12-15, although
its device-tree and driver changes are present in the pinned `carry/aurora-7.3.0-14`
branch), and the J613 path and earlier reports are issue #103 by GehrmannSolutions.
The `apple,t8122-dcpext-firmware-ready`
handoff in the bootloader is adapted from a patch by Marius Gehrmann
(`GehrmannSolutions/omarchy-m3-air`, commit `5f0d61514cf2bf2ec598850bcca4e007c0c1f083`, MIT).
Asahi Linux's PRs #607 and #662 (T8122 external display and DP AUX) are earlier
community work on the same problem that we read; we did not verify whether
Aurora's tree incorporates them. This repository documents one machine's
experience reproducing it.

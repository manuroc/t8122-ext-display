# Getting an external DisplayPort monitor working on an M3 MacBook Air

Written from a 15" M3 MacBook Air (J615, `t8122`) that now drives a
3440x1440 @ 100 Hz monitor at 10 bpc over Type-C. Every step below was done on
real hardware, and each one ends with what actually tells you it worked — not
what should work.

If you have a **13" M3 MacBook Air (J613)**, the bootloader already enables
`dcpext` by default and you can skip step 4. You still need steps 1–3.

Time: one kernel rebuild plus one bootloader build, so a long day on a fanless
laptop.

---

## READ THIS FIRST

Bringing up the external display on T8122 requires the **aura** bootloader.
Stock Fedora Asahi ships plain **m1n1**, and plain m1n1 has no `dcpext` support
at all:

    $ strings -a /usr/lib/m1n1/m1n1.bin | grep -c 't8122-dcpext'
    0
    $ strings -a /boot/efi/m1n1/boot.bin | grep -c 't8122-dcpext'
    12

That means:

- **`sudo update-m1n1` will destroy your working setup.** It rebuilds
  `boot.bin` from `/usr/lib64/m1n1/m1n1.bin` + `/boot/dtb` + U-Boot, silently
  replacing aura with plain m1n1. Your external display stops working and you
  will not get an obvious error telling you why.
- **`/usr/lib/kernel/install.d/15-update-m1n1.install` runs the same script on
  every kernel install or removal**, so a routine `dnf` kernel update does the
  same thing. This is the single biggest trap on this path.
- Config lines for aura live at the end of `boot.bin` and are re-appended by
  whatever rebuilds it. If the rebuild uses stock m1n1, you lose aura *and* the
  lines.

Everything below assumes you build and install aura deliberately, and that you
know the kernel-install hook can undo it.

---

## What you need

- Fedora Asahi on an aurora kernel — this was done on `7.3.0+`, branch
  `carry/aurora-7.3.0-14` of `https://github.com/omacom/linux-aurora`.
- The aura bootloader sources (`m1n1-aurora`) and a Rust toolchain to build it.
- Root, and a way to recover if the boot breaks. **Do not skip the backup in
  step 4.**
- Patience for one full kernel build. There is no way around it: one required
  piece is built into the kernel image, not a module.

---

## Step 1 — Check what your kernel is actually running

    grep -E 'CONFIG_RUST=|CONFIG_APPLE_PMP=' /boot/config-$(uname -r)

You need both `CONFIG_RUST=y` and `CONFIG_APPLE_PMP=y`.

This is the trap that cost the most time here. `apple-pmp` is **built in**, not
a module, so no amount of rebuilding and reinstalling `appledrm.ko` can deliver
it. If `CONFIG_APPLE_PMP` is missing, you need a kernel image rebuild — go to
step 2 and do not bother with the module.

**Why it matters:** the external display is driven by a second DCP instance
(`31ac00000.dcp`). Bringing it up requires a `DISPEXT` power request, and the
PMP driver that honours that request is implemented in Rust. Without it, the
second DCP fails to probe with `-110` (`-ETIMEDOUT`) because its `apple,pmp`
phandle points at a device that does not exist.

If you already have both, skip to step 3.

## Step 2 — Rebuild the kernel with Rust and PMP

Build in the kernel tree you intend to run. If your vendor kernel lacks
`CONFIG_RUST`, set it with `make olddefconfig` and confirm `CONFIG_RUST=y` and
`CONFIG_APPLE_PMP=y` in `.config` before building.

On a fanless M3 Air, cap the clocks or the build thermally throttles to a crawl
— or trips the 110 °C critical trip:

    echo 2424000 | sudo tee /sys/devices/system/cpu/cpufreq/policy*/scaling_max_freq
    nice -n 15 make -j6

**Verify:** boot it, then `grep CONFIG_APPLE_PMP= /boot/config-$(uname -r)`
shows `=y`. Note this is *not* the same as the module being present; if the
`31ac00000.dcp` probe still says `-110`, the kernel image is not the one you
think it is.

## Step 3 — Build aura

    git clone https://github.com/omacom/m1n1-aurora
    cd m1n1-aurora
    make RELEASE=1 CHAINLOADING=1 BUILTIN_LOGO=aurora

The artifact you want is `build/aura.bin`. Check it really is aura and not a
plain m1n1 build:

    strings -a build/aura.bin | grep -c 't8122-dcpext'
    # expect a nonzero count; 0 means you built the wrong tree or the wrong target

## Step 4 — Assemble boot.bin with aura and the two config lines

Both lines are needed, and they are not optional decoration:

- `chosen.asahi,t8122-dcp=1` — arms the T8122 display handoff. This is what
  publishes `apple,t8122-handoff` on the DCP node and reads/checks the live DCP
  page tables. Without it nothing else below has anything to attach to.
- `chosen.asahi,t8122-dcpext=1` — reserves the external DCP's firmware. Without
  it the bootloader leaves the dcpext node disabled and prints

      FDT: '<node>' firmware not reserved (needs chosen.asahi,t8122-dcpext=1
      and the internal display handoff); kernel gate remains closed

**Back up first.** A bad `boot.bin` means no boot:

    sudo mkdir -p /boot/efi/m1n1/backups
    sudo cp /boot/efi/m1n1/boot.bin /boot/efi/m1n1/backups/boot.bin.$(date +%Y%m%d-%H%M%S)

Assemble the image — this is exactly `update-m1n1`'s recipe with `aura.bin` in
place of the stock `m1n1.bin`:

    D=/usr/lib/modules/$(uname -r)/dtb/apple
    UB=/usr/share/uboot/apple_m1/u-boot-nodtb.bin

    {
        cat build/aura.bin
        cat $D/t6*.dtb $D/t81*.dtb
        gzip -c "$UB"
        printf 'chosen.asahi,t8122-dcp=1\nchosen.asahi,t8122-dcpext=1\n'
    } > /tmp/boot.bin.new

Order matters: bootloader image, then the DTBs, then the gzipped U-Boot, then
the config lines as **plain newline-terminated text at the very end**. Do not
add a NUL terminator — the bootloader appends its own state after these and an
early terminator hides the lines from it.

The config lines must use `asahi,` and nothing else. A comment in
`display-gate.c` says `aurora,t8122-dcpext`, but the loader reads
`asahi,t8122-dcpext`; only the `asahi,` spelling works.

**Verify before writing.** Check the tail first — that is the config region and
the only place the lines matter:

    sudo tail -c 200 /tmp/boot.bin.new | strings -a
    # expect, in this order:
    #   chosen.asahi,t8122-dcp=1
    #   chosen.asahi,t8122-dcpext=1

Then confirm aura is in the image:

    strings -a /tmp/boot.bin.new | grep -c 't8122-dcpext'
    # expect a nonzero count (12 here). 0 means you built stock m1n1.

Do **not** verify by counting matches of `chosen.asahi,t8122-dcpext=1` across
the whole file and expecting 1. It returns **2** here, because the same string
appears inside aura's own `printf` diagnostics as well as in the config tail.
Counting the whole file tells you nothing useful; read the tail.

If those look right:

    sudo cp /tmp/boot.bin.new /boot/efi/m1n1/boot.bin

On this machine the assembled image came out **byte-identical** to the
`boot.bin` that boots and drives the monitor, so this recipe is not a
reconstruction — it is the same file.

**Stated plainly: assembling `boot.bin` by hand is not the supported,
update-proof route.** The bootloader sources refer to an `update-aura` tool that
would copy `chosen.*` lines from `/etc/aura.conf`, but it is not shipped in the
tree and not installed by any Fedora package, so there is no packaged equivalent
of `update-m1n1` you can rely on. Practical consequences:

- Put the lines somewhere you will find them again (a script in this
  repository's shape, or your own), because
- `15-update-m1n1.install` will **rebuild `boot.bin` with stock m1n1 on the next
  kernel install or removal**, taking aura and both lines with it. Re-assemble
  after every kernel change, and keep `boot.bin.old` until you have checked.

**A kernel older than linux-aurora `7.2.11.aurora15` must not see this image.**
It will enable `dcpext`, and the internal DCP then crashes after DCP DART faults
and leaves the panel dark. Keep the old image and a way to boot macOS.

### 13" MacBook Air (J613): step 4 is mostly free

`dt_set_m3_defaults()` in the bootloader adds `asahi,t8122-dcpext=1` for
`apple,j613` automatically, provided your device tree came from a kernel with
the common scanout aperture (its display-subsystem node carries
`apple,dma-range`). You still need `chosen.asahi,t8122-dcp=1` and aura itself.

The 15" Air (J615) and the 14" M3 MacBook Pro (J504) are deliberately excluded
from that default — the bootloader's own comment says they "do not get it yet" —
so they need both lines explicitly.

## Step 5 — Reboot and check the DCP came up

    sudo dmesg | grep -E '31ac00000|DISPEXT|dcp_hotplug'

What a working boot looks like:

    apple-dcp 31ac00000.dcp: PMP acknowledged the DISPEXT request
    apple-dcp 31ac00000.dcp: DCP booted
    apple-dcp 31ac00000.dcp: DCP is_main_display: 0
    apple-drm display-subsystem: bound 31ac00000.dcp (ops dcp_comp_ops)
    dcp_hotplug() connected:1 valid_mode:0 nr_modes:32
    set_digital_out_mode "3440x1440": 100 543500 3440 3488 3552 3600 \
        1440 1443 1453 1510 0x48 0x0
    set_digital_out_mode() color mode depth:10 format:2 colorimetry:7
    set_digital_out_mode finished:8276 / 8500

That last line is 3440x1440 at 100 Hz, 10 bpc, 543.5 MHz pixel clock — the pipe
genuinely driving your monitor.

Diagnosing the gaps:

- Nothing at all from `31ac00000.dcp` — the config lines are not in the image
  the kernel received, or the image is stock m1n1. Re-run step 4's checks
  against the *live* `boot.bin`, not your candidate.
- `firmware not reserved ... kernel gate remains closed` — the dcpext line is
  missing, or the `t8122-dcp` handoff did not publish
  `apple,t8122-handoff` on `dcp`. Both lines are required.
- `PMP acknowledged` but no `DCP booted` — DT and PMP disagree about the device.
  Re-check step 1.
- `-110` / `-ETIMEDOUT` on `2d0500000.pmp` or the DCP — `CONFIG_APPLE_PMP` is
  not built in. Back to step 2.

## Step 6 — Tell whether a plane is really attached

The only trustworthy readout is debugfs. `xrandr` and the journal will both
happily tell you things are fine when they are not.

    sudo cat /sys/kernel/debug/dri/$(ls /sys/kernel/debug/dri | head -1)/state

Look at `plane_mask`, not `active`:

    crtc[67] crtc-1  enable=1 active=1 plane_mask=4    <- plane attached, good
    crtc[45] crtc-0  enable=1 active=1 plane_mask=0    <- active but scanning nothing

`active=1` with `plane_mask=0` is a CRTC that is on, has a valid mode, and
outputs no pixels. That is the dark screen you are probably here to fix.

Do not use the swap counter as a liveness signal: `iomfb_v14_7.c` prints
`swap N complete` only `if (swaps <= 3)`, and the external path prints no swaps
at all, so a perfectly healthy external pipe also shows "3 swaps" forever.

## Step 7 — Use `kscreen-doctor`, not `xrandr`

`xrandr` does not drive these CRTCs correctly. Measured on this machine:

- `xrandr --output eDP-1 --mode 2880x1800 --pos 0x0` returns **rc=0** and
  attaches nothing. The exit code is meaningless here.
- `xrandr --output eDP-1 --off` then `--mode ... --pos ...` fails with
  `xrandr: Configure crtc 1 failed`.
- `xrandr --fb 6320x1800` re-triggers a merged framebuffer and detaches the
  internal plane.

`kscreen-doctor` drives KWin's atomic commit path, which works:

    kscreen-doctor -o                      # find your output names

Switch to the external, pausing between the two calls:

    kscreen-doctor output.eDP-1.disable
    sleep 3
    kscreen-doctor output.DP-1.enable \
        output.DP-1.mode.3440x1440@100 \
        output.DP-1.position.0,0 output.DP-1.priority.1

Back to the internal:

    kscreen-doctor output.DP-1.disable
    sleep 3
    kscreen-doctor output.eDP-1.enable \
        output.eDP-1.mode.2880x1800@60 \
        output.eDP-1.position.0,0 output.eDP-1.priority.1

**Order matters.** Disable the other output first so the screen is already the
target mode's size, then enable. Setting a mode while the screen is still wider
than the panel fails silently — the plane stays detached and the screen goes
dark even though every command reported success.

## Step 8 — Know the one thing you cannot have

**You cannot run the internal panel and the external monitor side by side under
X11.** This is a driver constraint, not a configuration mistake, and no
`xrandr` or `kscreen-doctor` invocation gets around it.

`drivers/gpu/drm/apple/iomfb_v14_7_plane.h:43-45`:

```c
	if (external)
		return fb->width >= width && fb->height >= height;
	return fb->width == width && fb->height == height;
```

An external pipe may show the top-left corner of a *larger* framebuffer. The
internal panel accepts **only** a framebuffer whose dimensions exactly equal the
mode. Xorg's `modesetting` driver with `ShadowFB` allocates one framebuffer the
size of the whole screen and hands it to every CRTC, so any offset layout makes
that framebuffer wider than the panel and the plane is refused.

| layout                       | result        |
|------------------------------|---------------|
| internal only, 2880x1800     | works         |
| external only, 3440x1440@100 | works         |
| both at 0,0 (mirror)         | works         |
| side by side, either order   | internal dark |

Mirroring works because the shared framebuffer stays exactly the panel's size.

Options: one display at a time (reliable, and what this guide sets up),
mirroring, or a Wayland session — Wayland gives each output its own buffer, so
the constraint never applies, at the cost of software rendering on this hardware.

Full evidence and debugfs dumps: `x11-two-panel-limitation.md`.

---

## What this does not give you

- **GPU acceleration.** No render node on this hardware/driver combination — the
  session runs on software rendering regardless.
- **Both panels extended under X11.** See step 8.
- **A fix for the Type-C relink loop.** A separate bug on the dcpext DCP, with a
  separate 32-line patch. It is not needed to get your monitor working. See
  `bound-typec-relink-loop.md` if you are hitting it.

## If it breaks

`boot.bin.old` sits next to `boot.bin` after a rebuild, and you made your own
backup in step 4. Boot into macOS (hold power on Apple Silicon), mount the ESP,
and copy the good image back over `/boot/efi/m1n1/boot.bin`.

## Credits

The `dcpext` support, the aurora tree and the surrounding bring-up work are
`omacom`'s. The `apple,t8122-dcpext-firmware-ready` handoff in the bootloader is
adapted from a public patch by Marius Gehrmann. This document is one machine's
experience of that work.

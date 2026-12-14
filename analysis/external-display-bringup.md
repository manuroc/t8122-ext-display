# Bringing up the external DisplayPort output on t8122 (M3 MacBook Air)

Hardware: Apple MacBook Air 15" (M3, 2024), J615, `t8122`.
Software: Fedora 44 Asahi, kernel `7.3.0+` from `omacom/linux-aurora`,
branch `carry/aurora-7.3.0-14`.

Date: 2026-12-14.

This is the recipe that took this machine from "no external display at all" to
a working 3440x1440 @ 100 Hz, 10 bpc DisplayPort output. It is written from
what was actually booted and observed, not from design intent.

## 1. The kernel must have Rust and `apple-pmp`

`t8122` needs the second DCP instance (`31ac00000.dcp`, the `dcpext`
instance) to be powered up, and the PMP device request that does that is
implemented in Rust. Required:

    CONFIG_RUST=y
    CONFIG_APPLE_PMP=y

`CONFIG_APPLE_PMP=y` is **built-in**, which has a consequence that cost a lot
of time here: rebuilding and reinstalling `appledrm.ko` cannot deliver it. A
kernel image rebuild is required. Symptom of getting this wrong is the DCP
failing to probe with `-110` (`-ETIMEDOUT`) because
`/soc/dcp@31ac00000`'s `apple,pmp` phandle points at a device that does not
exist.

Check what is actually running, do not assume:

    grep CONFIG_RUST= /boot/config-$(uname -r)
    grep CONFIG_APPLE_PMP= /boot/config-$(uname -r)

## 2. Boot the DTB with `chosen.asahi,t8122-dcpext=1`

Without this the second DCP is never admitted and no external output appears,
even with a correct kernel. The property goes in the `/chosen` node of the
device tree the bootloader hands to the kernel.

On this machine that means editing the DTB inside
`/boot/efi/m1n1/boot.bin` (two occurrences of the property in the live image)
and re-signing the boot object. Verify it landed:

    sudo grep -ao 'asahi,t8122-dcpext=1' /boot/efi/m1n1/boot.bin | wc -l
    # expect: 2

**Warning, and the reason to write this down:** the
`/usr/lib/kernel/install.d/15-update-m1n1.install` hook regenerates `boot.bin`
on every kernel install or removal, and drops any hand-spliced DTBs. If you
splice this by hand, guard it, and re-check the property count after every
`dnf` kernel operation.

There is no `dtc` on a stock Fedora Asahi install; a FDT parser is needed to
splice the property. Working in a copy and verifying the byte length and the
property count before writing to `/boot` is the safe approach, with a backup
under `/boot/efi/m1n1/backups/` first.

## 3. What success looks like in the journal

    apple-dcp 31ac00000.dcp: PMP acknowledged the DISPEXT request
    apple-dcp 31ac00000.dcp: DCP booted
    apple-dcp 31ac00000.dcp: DCP is_main_display: 0
    apple-drm display-subsystem: bound 31ac00000.dcp (ops dcp_comp_ops)
    dcp_hotplug() connected:1 valid_mode:0 nr_modes:32
    set_digital_out_mode "3440x1440": 100 543500 3440 3488 3552 3600 \
        1440 1443 1453 1510 0x48 0x0
    set_digital_out_mode() color mode depth:10 format:2 colorimetry:7 \
        eotf:0 range:1 vrr:0
    set_digital_out_mode finished:8276 / 8500

That is 3440x1440 at 100 Hz, 10 bpc, 543.5 MHz pixel clock, and the pipe
genuinely driving the monitor.

If you see `PMP acknowledged the DISPEXT request` but no `DCP booted`, the DT
and the PMP are not agreeing about the device. If you see nothing at all from
`31ac00000.dcp`, the `chosen` property is not in the DTB the kernel received.

## 4. Reading the result

`/sys/kernel/debug/dri/<N>/state` is the only trustworthy readout.
`plane_mask` on the CRTC tells you whether a plane is actually attached;
`active=1` alone does not.

    crtc[67] crtc-1  enable=1 active=1 plane_mask=4    <- good: plane attached

The swap counter in the journal is not a liveness signal: `iomfb_v14_7.c`
prints `swap N complete` only `if (swaps <= 3)`, and the external path prints
no swaps at all. A perfectly healthy external pipe shows "3 swaps" forever.

## 5. Known limitation

The internal panel and the external display cannot both be active under X11 at
an offset layout. See `x11-two-panel-limitation.md` — the short version is that
the panel requires a framebuffer of exactly its mode's size, and Xorg's
ShadowFB gives every CRTC one shared screen-sized buffer. One display at a
time works; mirroring at the same origin works; side-by-side does not.

## 6. Also encountered, separately

A Type-C relink loop on the dcpext DCP, and a patch bounding it. See
`bound-typec-relink-loop.md`. That patch is **not** required to get the
external display working, and it does **not** fix the two-panel limitation.

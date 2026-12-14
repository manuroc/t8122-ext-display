# t8122 external display on Linux

Notes and patches from bringing up an external DisplayPort monitor on an Apple
M3 MacBook Air (15", 2024 — J615, `t8122`) running Fedora 44 Asahi on a
`7.3.0+` aurora kernel.

Everything here was observed on real hardware and booted. Where the evidence is
weak, it says so.

## What works

- **External DisplayPort over Type-C:** 3440x1440 @ 100 Hz, 10 bpc, 543.5 MHz
  pixel clock, driven by the second DCP instance (`31ac00000.dcp`, `dcpext`).
- **Internal panel:** 2880x1800 @ 60 Hz, on its own DCP (`28ec00000.dcp`).
- **One display at a time**, switching via `kscreen-doctor`. Reliable.
- **Mirroring** both displays at the same origin. Works.

## What does not work

- **Both displays side by side on X11.** Not a configuration problem. The
  panel requires a framebuffer of exactly its mode's size
  (`iomfb_v14_7_plane.h:45`), and Xorg's ShadowFB gives every CRTC one shared
  screen-sized buffer, so any offset layout hands the panel a too-wide
  framebuffer and the plane is refused. The panel stays powered with the
  backlight on and scans out nothing.
- **`xrandr` for layout changes on this driver.** It either silently no-ops and
  returns 0, or fails with `Configure crtc 1 failed`. Use `kscreen-doctor`,
  which goes through KWin's atomic commit path.
- **GPU acceleration.** No render node on this hardware/driver; the session
  runs on software rendering.

## Contents

    analysis/external-display-bringup.md   recipe: kernel config, DT property,
                                           what success looks like, how to read
                                           the driver state
    analysis/x11-two-panel-limitation.md   the framebuffer-size constraint, with
                                           the debugfs evidence and the working
                                           switch sequence
    analysis/bound-typec-relink-loop.md    the relink loop, the patch, and an
                                           honest account of what the logs do
                                           and do not prove
    patches/0001-drm-apple-bound-typec-relink-recovery.patch
    patches/0001-commit-message.txt

## The patch

One file, 32 insertions, against
`drivers/gpu/drm/apple/dcp-relink.h`:

    git apply patches/0001-drm-apple-bound-typec-relink-recovery.patch

Base: `508e6329d3ba` on `carry/aurora-7.3.0-14` of
`https://github.com/omacom/linux-aurora`.

It stops `dcp_relink` from handing out a fresh retry budget on every
announce/drop cycle, which made both of its bounds (`@tries`, `@drop_probes`)
endless. **Scope, stated plainly:** it bounds the recovery loop. It does not
fix the two-panel limitation, and the logs captured here show the loop has not
recurred but do not prove the budgets now behave correctly on a sink that
genuinely fails to train — the kunit tests that would prove that
(`dcp-fabric-test.c`) are not built in this tree.

Please read `analysis/bound-typec-relink-loop.md` before merging; it spells out
exactly which claims the evidence supports.

## Warm thanks

The `dcpext` support, the aurora tree and the surrounding bring-up work are
`omacom`'s. This repository only documents one machine's experience of it,
plus one small patch.

# External DisplayPort on an M3 MacBook Air

How to get an external monitor working on an Apple M3 MacBook Air running Linux,
plus one small driver patch found along the way.

Confirmed on a 15" M3 MacBook Air (2024, J615, `t8122`) running Fedora 44 Asahi
on a `7.3.0+` aurora kernel: **3440x1440 @ 100 Hz, 10 bpc over Type-C.**

**Start here: [`analysis/external-display-bringup.md`](analysis/external-display-bringup.md)**
— a procedure with a verification for every step.

## The short version

Three things, none of which is a driver patch:

1. **A kernel with `CONFIG_RUST=y` and `CONFIG_APPLE_PMP=y`, built in.** The
   external display hangs off a second DCP instance, and powering it up goes
   through a `DISPEXT` request that only a Rust PMP driver honours. Because
   `apple-pmp` is built in, reinstalling `appledrm.ko` can never supply it —
   this needs a kernel image rebuild.

2. **The `aura` bootloader, not stock m1n1.** Stock Fedora m1n1 has no `dcpext`
   support: `strings /usr/lib/m1n1/m1n1.bin | grep -c t8122-dcpext` is `0`.
   aura is where the T8122 display handoff lives.

3. **Two config lines at the tail of `boot.bin`:**

        chosen.asahi,t8122-dcp=1
        chosen.asahi,t8122-dcpext=1

   The first arms the display handoff that publishes `apple,t8122-handoff`; the
   second reserves the external DCP's firmware. Both are required — with only
   the second you get `firmware not reserved ... kernel gate remains closed`.

**13" M3 Air (J613) owners:** the bootloader adds the `dcpext` line for your
board by default, so you may only need item 1 plus aura. The 15" Air (J615) and
the 14" M3 Pro (J504) are deliberately excluded from that default.

## The trap that will cost you a working setup

`sudo update-m1n1` — and `/usr/lib/kernel/install.d/15-update-m1n1.install`,
which runs on every kernel install or removal — rebuilds `boot.bin` from
`/usr/lib64/m1n1/m1n1.bin`. That is **stock m1n1**, so it silently deletes aura
and both config lines. Your external display stops working with no obvious
error explaining why.

There is no packaged `update-aura` equivalent in the aura tree (the sources
mention one that would read `/etc/aura.conf`; it is not shipped), so you
re-assemble `boot.bin` yourself after any kernel change. Step 4 gives the exact
recipe — it reproduced this machine's working `boot.bin` byte-for-byte, sha256
`8ec61b9bb58cdf53…`.

## What works

- **External DisplayPort over Type-C:** 3440x1440 @ 100 Hz, 10 bpc, 543.5 MHz
  pixel clock, driven by the second DCP instance (`31ac00000.dcp`, `dcpext`).
- **Internal panel:** 2880x1800 @ 60 Hz, on its own DCP (`28ec00000.dcp`).
- **One display at a time**, switched with `kscreen-doctor`. Reliable.
- **Mirroring** both displays at the same origin.

## What does not work

- **Both displays side by side under X11.** Not a configuration problem: the
  panel only accepts a framebuffer of exactly its mode's size
  (`iomfb_v14_7_plane.h:45`), while Xorg's ShadowFB hands every CRTC one shared
  screen-sized buffer. Any offset layout makes that buffer too wide and the
  panel's plane is refused — it stays powered, backlight on, scanning nothing.
  One at a time, mirroring, or Wayland instead.
- **`xrandr` for layout changes on this driver.** It either silently no-ops and
  returns 0, or fails with `Configure crtc 1 failed`. Use `kscreen-doctor`,
  which goes through KWin's atomic commit path.
- **GPU acceleration.** No render node on this hardware/driver; the session runs
  on software rendering.

## Contents

    analysis/external-display-bringup.md   the procedure: kernel config, aura,
                                           assembling boot.bin with the two
                                           config lines, what success looks like,
                                           how to read driver state, the
                                           kscreen-doctor switches
    analysis/x11-two-panel-limitation.md   the framebuffer-size constraint, with
                                           debugfs evidence and why every
                                           offset layout fails
    analysis/bound-typec-relink-loop.md    the relink loop, the patch, and what
                                           the captured logs do and do not prove
    patches/0001-drm-apple-bound-typec-relink-recovery.patch
    patches/0001-commit-message.txt

## The patch (optional)

Nothing here needs it — the monitor works without it. It is a genuine bug fix in
`drivers/gpu/drm/apple/dcp-relink.h`, 32 insertions:

    git apply patches/0001-drm-apple-bound-typec-relink-recovery.patch

Base `508e6329d3ba` on `carry/aurora-7.3.0-14` of
`https://github.com/omacom/linux-aurora`.

It stops `dcp_relink` handing out a fresh retry budget on every announce/drop
cycle, which made both of its bounds (`@tries`, `@drop_probes`) endless.

**Scope, stated plainly:** it bounds the recovery loop. It does not fix the
two-panel limitation, and the logs captured here show the loop has not recurred
but do not prove the budgets now behave correctly on a sink that genuinely fails
to train — the kunit tests that would prove it (`dcp-fabric-test.c`) are not
built in this tree. Read `analysis/bound-typec-relink-loop.md` before merging;
it spells out exactly which claims the evidence supports.

## Corrections

Claims from earlier drafts of this repository that were wrong, kept visible in
case anyone read them:

- That the display had to be enabled by splicing a device tree inside `boot.bin`.
  Wrong: the device trees are stock. What is needed is the `chosen.*` config
  lines at the tail, and aura underneath them rather than stock m1n1.
- That adding the line means writing to `/etc/m1n1.conf` and running
  `update-m1n1`. **Actively harmful** — `update-m1n1` rebuilds from stock m1n1
  and removes aura, breaking the very setup it was supposed to create.
- That the relink loop blacked out the internal panel and needed a hard reboot.
  It does not — the loop runs on `31ac00000.dcp` (the `dcpext` instance); the
  internal panel is on `28ec00000.dcp`. The dark internal panel is the
  framebuffer-size rejection above.

## Credits

The `dcpext` support, the aurora tree and the surrounding bring-up work are
`omacom`'s. The `apple,t8122-dcpext-firmware-ready` handoff in the bootloader is
adapted from a public patch by Marius Gehrmann. This repository documents one
machine's experience of that work, plus one small patch.

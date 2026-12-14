# External DisplayPort on a MacBook Air 15" M3 (J615), and what it took

A field report, one working recipe, and a list of upstream findings from getting
an external monitor working on an Apple M3 MacBook Air under Linux.

Confirmed on one machine: MacBook Air 15" M3 2024 (J615, T8122, firmware 14.7),
Fedora Asahi Remix 44, X11 + KDE, `7.3.0+` Aurora kernel:
**3440x1440 @ 100 Hz, 10 bpc over USB-C DisplayPort.**

## Read this first

**This is not new functionality, and for most people it is not the best route.**
The T8122 display support is Aurora Silicon's work, and their own builds already
list J615 external display as partially working (USB-C DP alt mode, 1080p,
unplug/replug OK, no DP audio) on their hardware-validation board. If you only
want a working monitor, use Aurora Silicon's distribution
(<https://github.com/aurora-silicon>) rather than this repository.

What this repository adds:

- a **pinned, checked recipe** for getting there from **Fedora Asahi** by building
  the kernel and bootloader yourself, with every trap we hit;
- an honest account of **what turned out not to matter** after seven weeks;
- **upstream findings** for Asahi and Aurora maintainers, each labelled by how
  it was established;
- a few small patches, with their evidence and their limits stated.

Everything here is a **snapshot of 2026-12-14**. Upstream moves daily and parts
of it are already superseded; each document says where.

## Where to start

| you want | read |
|---|---|
| to reproduce it on a J615 | [`analysis/external-display-bringup.md`](analysis/external-display-bringup.md) |
| to know why it took so long, and what to skip | [`analysis/what-it-took.md`](analysis/what-it-took.md) |
| to report or fix things upstream | [`analysis/upstream-report.md`](analysis/upstream-report.md) |
| to understand why two screens can't be extended on X11 | [`analysis/x11-two-panel-limitation.md`](analysis/x11-two-panel-limitation.md) |
| the optional retry-loop patch and its evidence | [`analysis/bound-typec-relink-loop.md`](analysis/bound-typec-relink-loop.md) |

## The recipe in one paragraph

A kernel from `omacom/linux-aurora` (`carry/aurora-7.3.0-14`, commit
`508e6329d3ba`) built with Rust and the PMP driver (`config/`); the **aura**
bootloader from `omacom/m1n1` (`carry/aurora-7.3`, commit `9b67d7f45e0c`) in
place of Fedora's stock m1n1, with one backport (`patches/0002`); and a
`boot.bin` assembled from aura + the kernel's own DTBs + U-Boot + two config
lines, `chosen.asahi,t8122-dcp=1` and `chosen.asahi,t8122-dcpext=1`. No
hand-edited device tree and no custom display driver are in the working stack.
The assembly step reproduced the live `boot.bin` byte-for-byte
(sha256 `8ec61b9bb58cdf53…`).

## The trap that destroys it

`/usr/lib/kernel/install.d/15-update-m1n1.install` runs on **every kernel
install or removal** and rebuilds `boot.bin` from Fedora's *stock* m1n1. That
silently replaces aura and drops the config lines, and nothing reports an
error. It happened to us twice. Re-check after any kernel operation.

## What works / what doesn't (this machine)

Works: external DisplayPort over USB-C at 3440x1440@100 10 bpc; the internal
panel under `appledrm`; one display at a time (switch with `kscreen-doctor`);
mirroring at the same origin.

Does not work, or is unknown:

- **Both screens extended under X11.** A driver comparison
  (`iomfb_v14_7_plane.h:43-45`) accepts only an exactly-sized framebuffer on the
  internal panel, while Xorg's ShadowFB gives every CRTC one screen-wide buffer.
  Whether that comparison is a firmware requirement or a conservative choice is
  unknown.
- **GPU acceleration** (deliberately out of scope).
- **Firmware 27.x, J613/J504, Wayland, sleep/resume, DP audio, docks, current
  Aurora `main`**: untested.
- A separate AFK message flood on the `dcpext` followed by an SMC forced shutdown
  was seen once on the first external-display boot and is unfixed.

## Patches

| patch | what | status |
|---|---|---|
| `patches/0001` | bounds a probe-retry loop in `dcp-relink.h` (+32/-4) | applies unchanged to current `aurora-silicon/linux` `main` (file byte-identical to our base); **effect not demonstrated**, kunit not run; **did not** make the display work |
| `patches/0002` | `.oslog_in_rsv` for T8122 in aura | **backport for the old `omacom/m1n1` branch only**; current `aura` `main` handles it generally and will not take this patch |

The patches carry the licence of the file they modify: `0001` is GPL-2.0-only OR
MIT (`dcp-relink.h`), `0002` is MIT (`kboot_display_handoff.c`). The documents
are CC BY 4.0 (`LICENSE-docs`).

## Corrections to earlier drafts

This repository was published in stages and an earlier version contained
errors. They are listed so nobody keeps acting on them:

- **"Enable it with `/etc/m1n1.conf` and `update-m1n1`."** Harmful. That script
  rebuilds `boot.bin` from stock m1n1 and removes aura.
- **"Clone `omacom/m1n1-aurora`."** That URL does not exist; the repository is
  `omacom/m1n1`.
- **"Stock m1n1 has no `dcpext` support at all."** Overstated: it contains
  `dcpext` handling for other SoCs. It has no T8122 handoff, which is what
  matters.
- **"Only the `asahi,` property spelling works."** Overstated: the loader we ran
  accepts both prefixes by our reading; `asahi,` is what we used and verified.
- **"Splice a patched device tree into `boot.bin`."** Not needed: the device
  trees in the final image are the kernel build's own.
- **"Rust/PMP is a trap on the Aurora path."** It was a trap on *our* path,
  because our config descended from Fedora's. Aurora's own config enables Rust.
- **"The relink patch is proven."** It is not; see its own document.
- **"The relink loop blacked out the internal panel."** Conflated two DCPs; the
  loop is on the external one.

## Credits

Aurora Silicon (`omacom/*`, now `aurora-silicon/*`): the display gate, `fbdma`
mirror, iomfb 14.7 stack, J615 device tree and the aura bootloader. ericjuta
(J615 dcpext, PR #356), GehrmannSolutions (issue #103, J613), and Marius
Gehrmann (the `dcpext-firmware-ready` handoff patch, MIT) did the work this
depends on. This repository only documents one machine's experience of it.

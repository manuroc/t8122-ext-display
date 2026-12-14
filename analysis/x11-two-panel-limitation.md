# t8122 external display: both panels cannot be active on X11

Hardware: Apple MacBook Air 15" (M3, 2024), J615, `t8122`, Fedora 44 Asahi,
kernel `7.3.0+`. External monitor: 3440x1440 @ 100 Hz, 10 bpc, DisplayPort
over Type-C.

Date: 2026-12-14.

## Result

Both the internal panel and an external DisplayPort display work, but **not at
the same time under X11**. This is not a configuration mistake and not an
`xrandr` misuse. It is a hard constraint in the 14.7 presenter path, and it is
reachable by construction under any compositor that drives several CRTCs from
one screen-sized framebuffer — which is what Xorg's `modesetting` driver does
with `ShadowFB`.

## The constraint

`drivers/gpu/drm/apple/iomfb_v14_7_plane.h:43-45`:

```c
	if (external)
		return fb->width >= width && fb->height >= height;
	return fb->width == width && fb->height == height;
```

An external pipe may show the top-left corner of a *larger* framebuffer. The
internal panel takes **only** a framebuffer whose dimensions exactly equal the
mode. The driver's own comment above the function says so:

> An external pipe may show the top-left of a larger framebuffer; the panel
> takes only a framebuffer of its mode's size.

`dcp_v14_plane_scanout_size()` (`iomfb_v14_7_plane.h:53-63`) follows up: on
the panel it reports the *whole framebuffer* as the scanout size, not the
mode.

The check is enforced in `iomfb_v14_7.c:3342-3344` and returned as `-EINVAL`:

```c
	ext = dcp->external || READ_ONCE(v14->typec);
	if (!dcp_v14_plane_fits_mode(p, width, height, ext))
		return -EINVAL;
```

## Why X11 cannot satisfy it

Xorg's `modesetting` driver with `ShadowFB` allocates **one** framebuffer the
size of the whole X screen and hands its handle to every CRTC.

- Internal alone, screen 2880x1800: the shared framebuffer is 2880x1800, which
  exactly equals the panel mode. The panel accepts it. This is why the
  internal works on its own, and why it looks like the panel is fine.
- Internal placed to the right of the external, screen 6320x1800: the shared
  framebuffer is now 6320x1800. `fb->width == width` is false (6320 != 2880),
  the plane is refused, and the CRTC is left `active=1` with `plane_mask=0`.

The visible result is an internal panel that is powered (backlight on, DPMS
On), has a valid mode on its CRTC, and scans out nothing: a dark screen the
pointer cannot reach.

## Evidence

debugfs `/sys/kernel/debug/dri/1/state` while the internal was dark with both
outputs enabled:

```
crtc[45] crtc-0  enable=1 active=1 plane_mask=0
        mode "" 60 348274 2880 2888 2920 2960 1800 1847 1919 1961 0x0 0x5
crtc[67] crtc-1  enable=1 active=1 plane_mask=4
        mode "" 100 543500 3440 3488 3552 3600 1440 1443 1453 1510 0x0 0x0
plane[35] plane-0 crtc=(null) fb=0 crtc-pos=2880x1800+0+0
plane[49] plane-2 crtc=crtc-1 fb=94
        allocated by Xorg format=XR24 size=6320x2136 pitch=25280
        crtc-pos=3440x1440+0+0  src-pos=3440x1440+2880+0
connector[47] eDP-1 -> crtc-0
connector[68] DP-1  -> crtc-1 max_requested_bpc=12
```

`crtc-0` is active with a valid mode and no plane attached; `crtc-1` scans a
slice of a 6320-wide Xorg framebuffer. Xorg logged, at the same moment:

```
(EE) modeset(0): Allocate new frame buffer 6320x1800 stride
(EE) modeset(0): failed to set mode: No such file or directory
```

`plane_mask` is the authoritative liveness signal here. The swap counter is
not: `iomfb_v14_7.c` prints `swap N complete` only `if (swaps <= 3)`, and the
external path prints no swaps at all, so a healthy external pipe also shows
"3 swaps".

## What does and does not work

Verified on this machine, one `kscreen-doctor` call per row:

| layout                                   | result |
|------------------------------------------|--------|
| internal only, 2880x1800                 | works  |
| external only, 3440x1440@100             | works  |
| internal at 0,0 + external at 0,0 (mirror) | works — screen stays 2880x1800 |
| internal at 0,0 + external to the right  | internal dark |
| external at 0,0 + internal to the right  | internal dark |

Mirroring keeps the shared framebuffer at the panel's exact size, so it
satisfies the check. Any *offset* layout grows the screen and breaks it.

## The working sequence

Order matters. Setting a mode on the panel while the screen is still wider
than the panel fails silently; the screen has to be exactly the panel's size
before the plane will attach.

Switching to the internal:

```sh
kscreen-doctor output.DP-1.disable          # let the screen shrink first
sleep 3
kscreen-doctor output.eDP-1.enable \
    output.eDP-1.mode.2880x1800@60 \
    output.eDP-1.position.0,0 output.eDP-1.priority.1
```

Switching to the external:

```sh
kscreen-doctor output.eDP-1.disable
sleep 3
kscreen-doctor output.DP-1.enable \
    output.DP-1.mode.3440x1440@100 \
    output.DP-1.position.0,0 output.DP-1.priority.1
```

## `xrandr` cannot drive these CRTCs

Use `kscreen-doctor`, not `xrandr`. Observed on the same driver:

- `xrandr --output eDP-1 --mode 2880x1800 --pos 0x0` returns **rc=0** and
  attaches nothing (`plane_mask` stays 0). The exit code does not mean what it
  appears to mean.
- `xrandr --output eDP-1 --off` followed by `--mode ... --pos ...` gives
  **`xrandr: Configure crtc 1 failed`**, rc=1.
- `xrandr --fb 6320x1800` re-triggers the merged-framebuffer path and detaches
  the internal plane again.

`kscreen-doctor` drives KWin's atomic commit path, which succeeds where the
legacy `drmModeSetCrtc` ioctl path does not.

## Wayland

Wayland would avoid this by construction: there is no screen-sized
framebuffer, each output gets its own buffer at its own size, so
`fb->width == width` holds for the panel every time. Untested on this machine
as of writing — the session is X11, and there is no render node
(`/dev/dri/card1` only, no `DRIVER_RENDER`), so a Wayland session would run on
software rendering.

## Not the cause

- Backlight. The internal panel's DPMS is implemented as a brightness present,
  not a pipe stop (`dcp.c:7539`). `dbv: 0` appears at each external mode-set
  and is restored by the next non-zero present; it never latches `v14->failed`.
  Backlight reads 125/500 throughout, including while the screen is dark.
- `v14->failed`. `dcp_v14_call_guarded()` would print `recovery requires a
  reboot`; that line appears in no boot on this machine, so the pipe never
  latched and recovery without a reboot is possible.
- The Type-C relink loop. That is a separate bug on a separate DCP — see
  `bound-typec-relink-loop.md`.

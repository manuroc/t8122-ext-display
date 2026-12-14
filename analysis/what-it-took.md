# What it took (and what turned out not to matter)

A record of seven weeks (first notes 2026-10-27; first external output
2026-12-14 19:47) on one MacBook Air 15" M3 (J615, T8122, firmware 14.7). Its
purpose is to save the next person from the dead ends. Most of the effort did
**not** end up in the working stack, and the part that did was mostly other
people's work that we found late.

If you only want the recipe, read `external-display-bringup.md`.

## The honest summary

- The thing that finally worked is **Aurora Silicon's kernel and bootloader**
  plus one machine-specific bootloader backport, a Rust-enabled config, and two
  `chosen.*` lines. We knew of the Aurora tree as early as 2026-11-07 (we had
  staged a 16-patch series from it and noted our kernel lacked its
  distinctive strings) but only moved to its full kernel on 2026-12-14, after
  weeks of trying to get there on Fedora's stock kernel. We should have moved
  sooner: a J615 had already been reported working there (PR #356, tested on
  both ports with unplug/replug, s2idle and lid closed).
- The weeks of work before that were real, and several findings are sound, but
  none of that code or device tree is in the final system.

## Status of every component we built

| component | what we did | in the working stack? |
|---|---|---|
| unprivileged build env | built m1n1 without sudo via `unshare -r -m` + chroot into a private Fedora installroot | no (later got sudo; irrelevant to the result) |
| tipd (`typec`) use-after-free | found an Oops reading `/sys/class/typec/port0-partner/type` on Fedora's 7.1.13; stack-local `st.partner_identity` escapes via `typec_register_partner()`; one-line fix | **no, already fixed**: the Aurora tree and current AsahiLinux `asahi` both use the persistent `cur_partner_identity` |
| ATC PHY DP-AUX investigation | weeks of register reasoning about `lpdptx`/`AUX_CONTROL`; probe modules | **no**; Aurora's own `atc.c` is what runs. Cost several hard freezes |
| hand-patched DTB (`patched.dtb`) | ~20 candidates built by `port_dt.py` from the decompiled stock DTB: `dcpext` node with 6 register ranges, `apple,bw-scratch` index 5, `phys`/`mux-controls`/`apple,dptx-phy`, both display crossbars, Type-C `displayport` link; spliced into `boot.bin` with `rebuild_boot.py` | **no**. It was proven live (crossbars bound, `dcpext` status okay) but never lit a display. The final `boot.bin` has no hand-edited DTB |
| out-of-tree `appledrm.ko` for Fedora 7.3.4 | notes record 11 files, +311/-26 lines (NOTIFY replies, ATC-PHY filter, DPMS soft-blank, memdesc quarantine, EDID layout), but also that the built module equalled Fedora's; unreconciled | **no**. Superseded by Aurora's rewritten driver; some hunks contradicted it (item 7) |
| stock m1n1 | cannot open the display gate: never publishes `apple,t8122-handoff`/PMP values | **replaced** by aura |
| aura (omacom/m1n1) | built from source; one backport patch for T8122 `__OS_LOG` | **yes** (`patches/0002`, superseded in current main) |
| Aurora kernel 7.3.0 | built from source | **yes** |
| `CONFIG_RUST`+`APPLE_PMP` | our config descended from Fedora's, which has neither | **yes**, needed; not an Aurora requirement beyond using its config |
| `chosen.asahi,t8122-dcp=1`, `...-dcpext=1` | appended to `boot.bin` | **yes** |
| GPU driver (`DRM_ASAHI`) | enabled once, reverted | **no** (out of scope; did not help the display) |
| default-boot-OS via NVRAM | tried to make Linux the startup disk | **failed**, unrelated (below) |
| `dcp-relink.h` budget patch | bounds a probe-retry loop | **yes, installed**, but unproven; see `bound-typec-relink-loop.md` |

## Timeline of the real findings

**1. The starting point (Oct 27).** On Fedora's 7.1.13 and 7.2.12 kernels and the
`fairydust` COPR, the T8122 device tree had no DCP/dcpext/crossbar nodes at all,
and m1n1 `main` had no T8122 display branch. Nothing existed to test.

**2. The AUX rabbit hole (Nov).** DP link training worked up to the AUX channel
and then stalled: DCP calls AUX, hears silence for about 8 s, gives up with
`DEVICE_NOT_RESPONDING`. Weeks went into where the AUX registers live.
Conclusions that held up: AUX stayed in the ATC PHY (it did not move into the
DCP); the ADT declares separate windows at `core+0x16000` and `core+0x16400`;
and an earlier "fix" of ours that moved `lpdptx` to `core+0x5000` was a digit
error (`0xb03050000` is `core+0x50000`). It was never installed. This is
documented in AsahiLinux PR #662's enable sequence, which we found and matched
against the ADT.

**3. A safety finding worth keeping.** Four boots in one day ended abruptly in
`macsmc-input: Triggering forced shutdown!`. For three of them the last
activity was one of our probe modules (`aux-probe`, `regscan`, `auxtest`; the
fourth is unexplained). One probe claimed to be read-only but scanned windows
past the declared `lpdptx` window. The `atc1_cio_usb` power domains were
`off-0` and nothing in the driver enables them, so a read of those windows is a
bus transaction into unpowered silicon, which appears to hang the interconnect
on this SoC (a hypothesis consistent with all four boots, not proven). "Read-only" is
not safe there. An earlier note of ours claimed the contrary; it was inference,
not evidence, and was retracted in the same file.

**4. macOS evidence (Nov).** From a macOS device-tree dump of the same model:
`dcpext` itself owns only two register ranges; the six display ranges belong to
`dispext0`, and one of them (`0x318800000`, length `0x690000`) was missing from
the Linux device tree. macOS has **no** `dptx-phy` node on T8122 (every
`*DPTXPort` class has instance count 0), which supports routing DP through the
ATC PHY. A practical trap: `reg` values in that dump are little-endian 32-bit
cells in an address space offset by `0x210000000`, so grepping for a physical
address silently finds nothing. (Raw dumps are not published; they contain
identifiers.)

**5. The device tree that was "live" but did nothing (Nov 25 - Dec 14).** The
first DT we believed correct was missing three properties `dcp.c` reads
(`mux-index`, `mux-controls`/`mux-control-names`, `apple,dptx-phy`); it had been
made by patching a decompiled stock DTB that predated them. After fixing that,
the whole DT half worked on the next boot (crossbars initialised, `dcpext`
`okay`) and the display still did nothing, because the driver that consumes it
was not usable.

**6. The freeze that was not ours (Dec 14, morning).** Manually loading
`appledrm` on stock 7.3.4 took the console from simplefb and the machine froze
about four minutes later (`macsmc-input: Triggering forced shutdown!`). The log
shows exactly one DCP bound (the internal one) and `IOMFB:create_default_fb_surface:
Creating default FB surface failed - width = 2880, height = 1864`. In the
upstream tree `iomfb_v14_7.c` has the D(582) `create_default_fb_surface`
trampoline is commented out (and `trampoline_create_dfb_surface` is defined
nowhere), so the driver believes a surface exists that the firmware never made.
One caveat about our own records: one note says the out-of-tree module we
built was byte-identical to Fedora's (which would mean it carried none of our
driver patches and every change up to then was device-tree only); another
records an 11-file, +311/-26 delta of our sources against the pristine tree.
We did not reconcile them, so do not rely on either. An earlier theory (a DART
translation fault) was corrected by the log: there was no fault in that boot.

**7. The pivot.** We stopped extending our own driver and looked at what other
people had working. `omacom/linux-aurora` PR #356 described exactly our machine:
the shared display DART faults the internal DCP's DART on J615 about 2 s into
boot, fixed by giving the `dcpext` its own `fbdma` domain and mirroring
framebuffers into it; tested on a J615 with both ports. That work, plus
`display-gate.c` and a real iomfb 14.7 stack, is in branch
`carry/aurora-7.3.0-14`. Consequence for our own code: most of the out-of-tree
`appledrm` delta was superseded or contradicted (aurora already had the NOTIFY
fix and a generic `#phy-cells` PHY filter; our "soft-blank" DPMS workaround and
`map_reg` broadening conflicted with aurora's `bw_scratch_ram` /
`dcpep_map_reg_dva` approach). We kept none of it.

**8. Bootloader.** The display gate refuses to open unless the *bootloader*
publishes `apple,t8122-handoff`, and stock m1n1 never does. Building aura fixed
that in principle, but on this machine it still bailed on the `__OS_LOG` overlap
(`patches/0002`). With that backported the handoff published and the internal
panel came up under `appledrm` for the first time.

**9. The kernel needed Rust.** With the handoff published the external screen
stayed black: `2d0500000.pmp` was unbound, the `DISPEXT` request was never
acknowledged and `apple-dcp` failed with `-110`. Our `.config` had no
`CONFIG_RUST`/`CONFIG_APPLE_PMP`. A rebuild failed with 464 `E0080` errors
because bindgen emitted empty structs (libclang >= 22 layout change); the in-tree
patched bindgen (`tools/aurora-bindgen`) fixed it. Dead ends there:
`cargo install bindgen-cli`, `LIBCLANG_PATH`. A missing `rustfmt` aborted a
later build at line 1.

**10. The last line.** J615 is deliberately absent from the bootloader's M3
default table for `dcpext` ("The 15-inch Air (J615) and the J504 do not get it
yet"); only J613 has it. Appending `chosen.asahi,t8122-dcpext=1` to `boot.bin`'s
config tail made the next boot log `PMP acknowledged the DISPEXT request` and
produced the first external output, 3440x1440 @ 100 Hz at 10 bpc, at 19:47:16
on Dec 14. That is a one-line change on top of everything above, not the work
itself.

**11. After first light.** Switching from the external monitor back to the
internal panel left both dark and needed a hard reboot. Two separate things
were found. A probe-retry loop on the dcpext (`31ac00000.dcp`) was bounded with
`patches/0001`; its effect is unproven, and the display worked three hours before
the patched module existed, so it did **not** make the display work. The dark
*internal* panel is the exact-size framebuffer rule in the X11 stack
(`x11-two-panel-limitation.md`). An earlier note blamed the loop for the internal
blackout; that conflated the two DCPs and was corrected.

## Things that cost days and cost nothing to avoid

- Reinstalling an out-of-tree module to `/lib/modules` is a silent no-op if the
  module loads from the initramfs. `dracut --force`, then extract-and-hash.
- `modinfo` reads the file on disk, not the running module; use
  `/sys/module/<name>/srcversion`.
- `kernel-devel` gives a 4K-page tree; this Mac needs `kernel-16k-devel`
  (modules silently fail otherwise), and `/lib/modules/$(uname -r)/build` is a
  dangling symlink here.
- `lsinitrd -f <path>` returns nothing (hash of the empty string) unless the path
  is exact (`usr/lib/modules/...`, no leading slash issues).
- `strings vmlinuz` finds nothing: it is zstd-compressed. Use
  `scripts/extract-vmlinux`.
- Grepping the macOS dump for physical addresses finds nothing (offset and
  endianness, above).
- A boot "test" was not testing the change on several occasions because the
  image had not been installed yet. Prove which artifact is running.

## An unrelated dead end: making Linux the default boot

`asahi-bless` needs `/dev/mtd/by-name/nvram`, which does not exist here. The
boot NOR is on `apple-qspi`, whose driver was not enabled in our config
(`# CONFIG_SPI_APPLE_QSPI is not set`). Enabling it as a module binds the
controller, but T8122 uses `apple_qspi_single_io` with `nvram_window = false`, the
reads return zeros (`unrecognized JEDEC id bytes: 00 ...`), and no MTD partitions
appear. This looks like incomplete T8122 support in that driver rather than a
wiring error. Aurora issue #665 reports the same JEDEC-id symptom on a J514m.
Setting the startup disk from macOS works and needs no Linux change.

## Open items we did not resolve

- `ep:27`/`ep:2b` flood on the dcpext (`expected announce but got 0xc0`, about
  2 Hz) followed by `macsmc-input: Triggering forced shutdown!` was observed on
  the first external-display boot. Analysis is in our notes (STD_SERVICE reports
  arriving on a channel with no registered service); no fix was made, and it is
  unknown whether it recurs on a current build.
- Whether the `__OS_LOG` overlap with aura's load region is harmless (see
  `external-display-bringup.md`).
- Kunit coverage for the relink budgets: `dcp-fabric-test.c` is not in the
  driver's Makefile in this tree, so those tests were never run.

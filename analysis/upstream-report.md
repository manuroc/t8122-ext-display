# Report for Asahi and Aurora maintainers: T8122 (M3) external display

From one MacBook Air 15" M3 (J615, firmware 14.7, X11/KDE). Written 2026-12-15.
It lists what we can show, how we showed it, and what we are only guessing.

**Legend.** **[V]** = verified by reading the named upstream file or by running a
command on 2026-12-15. **[N]** = from our own notes of the machine's behaviour, not
re-checked today. **[U]** = untested suggestion.

**Scope.** We did not write the T8122 display support. Aurora Silicon's kernel
and bootloader did the heavy work, and a J615 was already reported working there
(PR #356; hardware-validation `Boards/j615.md`). What follows is what a second
person, starting from Fedora Asahi, found that others may want. The step-by-step is
in `external-display-bringup.md`.

## 1. Short version

- **Asahi Linux** (`AsahiLinux/linux`, branch `asahi`) cannot drive the T8122
  display. Three small, independent defects in its DCP driver are still present **[V]**
  and are cheap to fix. Loading `appledrm` there froze our machine **[N]**.
- **Aurora** works, but we hit things a newcomer will also hit: a bootloader bail
  on `__OS_LOG` (already generalised upstream **[V]**), an opaque `-110` when the
  kernel is built without Rust, a `dcp-relink.h` retry loop whose defects are
  still in `main` **[V]**, and an X11 limitation caused by one comparison.
- We **cannot** say any of our patches is correct on other hardware.

## 2. State of `AsahiLinux/linux` `asahi` (last pushed 2026-12-07) **[V]**

Fetched and grepped 2026-12-15.

| item | state |
|---|---|
| `t8122.dtsi`: internal `dcp@28ec00000`, `display-subsystem` | present |
| `t8122.dtsi`: `dcpext: dcp@31ac00000` | present, `status = "disabled"`; `reg-names = coproc, disp-0..disp-3` (5 entries); `apple,bw-scratch = <&pmgr_dcp 0 4 0x910>` |
| `t8122.dtsi`: `display-crossbar` / ATC crossbar nodes | **absent** (0 matches) |
| `t8122-j615.dts` | references `&dcp` only; no `dcpext`, no Type-C `displayport` link |
| `iomfb_v14_7.c` D(582) | `//[582] = trampoline_create_dfb_surface` is **commented out** |
| tipd use-after-free | fixed (`cur_partner_identity` at `tipd/core.c:781`) |

Our October notes said the T8122 `dtsi` had no DCP nodes at all; that is no
longer true, so any older write-up (including ours) overstates the gap.

One observation about the `dcpext` node, **[N]** and not checked against Aurora:
macOS's `dispext0` has six register ranges, and the second one
(`0x318800000`, length `0x690000`) is not in this five-range node. Our own
device-tree work added it and bumped `apple,bw-scratch` to index 5 (the internal
DCP's six ranges use index 5; `dcp_get_bw_scratch_reg` requires index == range
count). We never established whether the sixth range matters on a working
stack.

## 3. Defects present in `asahi` today **[V]**

None of the patches below was compiled or run by us. They are one-line changes
verified by reading; treat them as bug reports with a suggested direction.

### 3.1 `dcp.c`: timeout check can never fire

```c
ret = wait_for_completion_timeout(&dcp->dptxport[port].linkcfg_completion,
                                  DPTX_CONNECT_TIMEOUT);          /* dcp.c:387 */
if (ret < 0)                                                      /* dcp.c:389 */
        dev_warn(dcp->dev, "... link complete failed:%d\n", port, ret);
else
        dev_dbg(dcp->dev, "... waited %d ms for link\n",
                jiffies_to_msecs(DPTX_CONNECT_TIMEOUT - ret));
```

`wait_for_completion_timeout()` returns 0 on timeout and the remaining jiffies
otherwise; it never returns a negative value. So a link-training timeout takes
the `else` branch and is logged only at debug level, with a meaningless
"waited" figure (`DPTX_CONNECT_TIMEOUT - 0`). This is how a failing T8122 link
passed silently for us. Direction: test `!ret`, warn "timed out". Whether a
timeout should also clear `connected` (we did, in an earlier out-of-tree patch,
because `connected` is set before the wait and one failure otherwise blocks
every retry) or return an error is a design call; per our notes Aurora turns
it into `-ETIMEDOUT`.

### 3.2 `epic/dpavservep.c`: reply length uses a pointer's size

```c
resp = kzalloc(sizeof(*resp) + EDID_BUF_SIZE, GFP_KERNEL);            /* :168 */
ret = afk_service_call(service, 1, 7, &cmd, sizeof(cmd), EDID_BUF_SIZE,
                       resp, sizeof(resp) + EDID_BUF_SIZE, 0);        /* :173 */
```

`sizeof(resp)` is the pointer (8 bytes), not the struct. The allocation is
correct; the length passed to the call is short by `sizeof(*resp) - sizeof(resp)`
(the struct is 48 bytes per Aurora's `static_assert`, so 40 bytes). **[V]** Aurora
`main` has `sizeof(*resp)` here. We never observed a failure from this.

### 3.3 `afk.c`: NOTIFY-typed replies are dropped

```c
if (type == EPIC_TYPE_REPLY && eshdr->category == EPIC_CAT_REPLY)     /* afk.c:572 */
```

**[N]** On the T8122 `dcpext` firmware we observed command replies arriving with
`type=0` (NOTIFY), `category=0x20`, `subtype=0xc0`, payload a `struct epic_cmd`
with `retcode=0`. They fall through every arm and are dropped, so the caller sees
a 1 s timeout and a `cmd_map` slot leaks. The observation came from a runtime
kprobe, not a capture. **[V]** Aurora `main` accepts both types
(`afk.c:3113`: `(type == EPIC_TYPE_REPLY || type == EPIC_TYPE_NOTIFY) &&`).

### 3.4 `iomfb_v14_7.c`: D(582) trampoline

`//[582] = trampoline_create_dfb_surface` is commented out and the function is
not defined anywhere, so the driver believes a default framebuffer surface exists.
**[N]** On Fedora's 7.3.4 (same source state) loading `appledrm` logged
`IOMFB:create_default_fb_surface: Creating default FB surface failed - width =
2880, height = 1864`, took the console from simplefb, and the SMC forced a
shutdown about four minutes later. This is not a request to "just define it":
Aurora replaces the whole path (`iomfb_v14_7_tpl.c`, `_link.c`, `_board.h`,
`_swap.h`).

## 4. For Aurora maintainers

### 4.1 `dcp-relink.h`: the defects are in `main` **[V]**

`aurora-silicon/linux` `main`'s `drivers/gpu/drm/apple/dcp-relink.h` is
**byte-identical** to the file at `omacom/linux-aurora` `508e6329d3ba` (0
differing lines), so `patches/0001` applies unchanged. In that file:

- `dcp_relink_connected()` is just `dcp_relink_probe_cancel()`, which zeroes
  `drop_probes`;
- `dcp_relink_unplug()` calls `dcp_relink_sync()` *before* testing
  `s->tries >= DCP_RELINK_RETRIES`, and its declined-drop path sets
  `s->drop_probes = 0`.

Together they re-arm both budgets (`tries`, `drop_probes`) on every
announce/drop cycle. **[N]** We saw `probing recovery in 2000 ms` repeat every
cycle, never backing off to 4000/8000, in two boots before the patch. After the
patch one boot logged two such lines during a genuine re-plug, which is
consistent with two fresh attachments but cannot be told apart from the bug in
those logs. So **we have not demonstrated the fix works.** The `relink_*` kunit
tests that encode these semantics live in `dcp-fabric-test.c`, which is not in
`drivers/gpu/drm/apple/Makefile` in this tree, so they were never run. If you
take this patch, wire those tests up first. Details and the exact claims the
evidence does and does not support: `bound-typec-relink-loop.md`.

### 4.2 aura and the `__OS_LOG` overlap **[V]/[N]**

- `aurora-silicon/aura` `main` has removed `.oslog_in_rsv` and accepts any
  `/memreserve/` that wholly contains `__OS_LOG` for every SoC **[V]**. The bail
  that stopped our handoff on the older `omacom/m1n1` branch is therefore
  already handled; our backport (`patches/0002`) is for that old branch only.
- Open question: with Fedora Asahi's stage 1, aura logged *"dcp __OS_LOG ...
  overlaps aura where stage 1 loaded it ... its coprocessor may have changed
  aura there"* **[N]**, and the live system still publishes
  `chosen/asahi,aura-oslog-overlap` **[V]** (raw bytes
  `00 00 01 00 02 53 40 00 00 00 00 00 00 02 00 00`, which we read as base
  `0x10002534000`, size `0x20000`; the encoding is our guess). Accepting the
  reservation silences the bail but does not move the buffer. Is the DCP
  coprocessor writing into aura's load region on this stage-1 chain? We saw no
  symptom over hours of use, which is not evidence either way.

### 4.3 Defaults and naming

- In our pinned snapshot the bootloader's M3 default table gave J613 the
  `dcpext` switch and J615/J504 not ("do not get it yet") **[V]** at that
  commit. In current `aura` `main` the table has a single T8122 recipe with no
  `dcpext` entry and uses an `aurora,` prefix **[V]**; the kernel-side
  `dcpext` description also no longer appears in `t8122.dtsi` there **[V]**
  (one comment-only match). We did not work out how `dcpext` is armed on
  `main`, so we cannot say whether the `chosen.*=1` line is still needed.
- The kernel comment says `chosen.aurora,t8122-dcpext` while the loader we ran
  read `asahi,t8122-dcpext` **[V]** (both prefixes were accepted by
  `aurora_chosen_find_node()`, by our reading of the code **[N]**). Harmless,
  but it cost us time.

### 4.4 Kernel built without Rust fails opaquely **[N]**

`APPLE_PMP` depends on `RUST`, so `make olddefconfig` on a config without
`CONFIG_RUST` silently drops it. The symptom was `apple-dcp 31ac00000.dcp`
failing with `-110`, with `2d0500000.pmp` simply unbound and no message naming
the cause. A one-line log in the display gate when the PMP device it needs has
no driver would have saved days. **[U]**

### 4.5 One comparison decides whether X11 can extend onto the panel **[V]/[U]**

`iomfb_v14_7_plane.h:43-45` (at `508e6329d3ba`):

```c
if (external)
        return fb->width >= width && fb->height >= height;
return fb->width == width && fb->height == height;
```

The internal panel only accepts a framebuffer of exactly its mode's size,
while an external output accepts any larger one. Xorg's ShadowFB hands every
CRTC one screen-wide buffer, so any layout other than internal-only,
external-only or mirrored at 0,0 leaves the panel dark with its backlight on.
**[N]** debugfs showed `plane_mask=0` on the internal CRTC in every such layout.
We did **not** test relaxing the comparison, so we do not know whether the exact
size is a real 14.7-firmware requirement or a conservative choice. If it is the
latter, relaxing it to `>=` with a source offset might allow an extended X11
desktop. Wayland would avoid the problem differently (per-output buffers) but is
unexplored here. Evidence: `x11-two-panel-limitation.md`. **[U]**

## 5. A safety note for anyone debugging the ATC PHY **[N]**

Reading register windows of `atc*-phy` from a module while the `atc*_cio_usb`
power domains are `off-0` froze the machine repeatedly (`macsmc-input:
Triggering forced shutdown!`), including from code that claimed to be read-only.
Power the domain first. Our attribution to a bus hang is a hypothesis consistent
with every freeze, not a proof.

## 6. Limits of this report

One machine, one monitor, firmware 14.7, X11 only. No Wayland, no sleep/resume,
no DP audio, no firmware 27.x (`dcp.c` pins the 27.2 image and refuses an
unpinned 27.x one), no J613, no docks. Our patches are small and untested
beyond this machine. Anything marked **[N]** or **[U]** should be treated as a
lead, not a fact.

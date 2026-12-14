# The Type-C relink loop, and the patch that bounds it

Hardware: Apple MacBook Air 15" (M3, 2024), J615, `t8122`, Fedora 44 Asahi,
kernel `7.3.0+`, external 3440x1440@100 DP monitor over Type-C.

Date: 2026-12-14.

## The two budgets

`drivers/gpu/drm/apple/dcp-relink.h` keeps two counters to bound the recovery
that follows a Type-C sink DCP drops while HPD is still high:

    @tries        DCP_RELINK_RETRIES      (= 3)   relinks per attachment
    @drop_probes  DCP_RELINK_DROP_PROBES  (= 3)   probes, backing off
                                                  2 s, 4 s, 8 s

Both were being re-armed on every cycle, so neither could ever run out.

### Leak 1 — `dcp_relink_connected()`

Before:

```c
static inline void dcp_relink_connected(struct dcp_relink_state *s,
					bool pending_cancelled)
{
	dcp_relink_probe_cancel(s, pending_cancelled);
}
```

and `dcp_relink_probe_cancel()` zeroes `@drop_probes`. Firmware sends the
connected report *before* it has trained the link, so a link whose training
fails reports the sink connected, resets the probe budget, then drops it again.

### Leak 2 — `dcp_relink_unplug()`

Before, in order:

```c
	if (s->active || s->probing || !s->enabled)
		return false;
	dcp_relink_sync(s, generation);          /* zeroes @tries, @drop_probes */
	if (!s->linked || ... || s->tries >= DCP_RELINK_RETRIES) {
		s->dropped = true;
		s->drop_probes = 0;              /* restarts backoff at 2 s */
		return false;
	}
```

The budget was destroyed immediately before it was checked. A drop is not a
new attachment, so it must not hand out a fresh budget: firmware bumps the
generation for each announce of a sink that keeps failing to train, and the
sync across it zeroed the counters.

## What the loop looks like

```
DCP dropped a Type-C sink with HPD high, probing recovery in 2000 ms
DCP dropped a Type-C sink with HPD high, probing recovery in 2000 ms
DCP dropped a Type-C sink with HPD high, probing recovery in 2000 ms
DCP dropped a Type-C sink with HPD high, probing recovery in 2000 ms
```

The tell is that the delay never grows. With the budgets working, the second
probe after a single drop is `4000 ms` and the third `8000 ms`, or the budget
is exhausted and probing stops.

## The patch

`patches/0001-drm-apple-bound-typec-relink-recovery.patch`, 32 insertions
across one header:

- `dcp_relink_connected()` no longer delegates to `dcp_relink_probe_cancel()`.
  It clears `@dropped`, and `@probing`/`@probe_auto` only when pending work was
  actually cancelled.
- `dcp_relink_unplug()` saves `@tries` and `@drop_probes` around
  `dcp_relink_sync()` and restores them, and the declined-drop branch no longer
  zeroes `@drop_probes`.

A fresh budget now comes only from `dcp_relink_attach()` (a real attachment) or
`dcp_relink_wake()` (a DPMS wake).

Deliberately unchanged: `dcp_relink_link_up()` does not reset the budgets,
because `relink_first_enable_test` asserts that an enable does not reset them.

## What the evidence supports, and what it does not

This is the part that matters if you are reading this to decide whether to
merge it.

Loop boots, counted by boot ID from `journalctl --list-boots`:

| boot       | patch | `probing recovery` lines | delays seen              |
|------------|-------|--------------------------|--------------------------|
| `21f472af` | no    | 3                        | 2000, 2000, 2000         |
| `843f4ec0` | no    | 4                        | 2000, 2000, 2000, 2000   |
| `4a32cc48` | yes   | 0                        | —                        |
| `2b3db593` | yes   | 0                        | —                        |
| `0c9156e1` | yes   | 2                        | 2000, 2000               |
| `96f3809a` | yes   | 0                        | —                        |

**The honest reading:** the endless loop — four or more probes, no growth in
delay, DCP power-cycled each cycle — has not recurred since the patch. But one
patched boot (`0c9156e1`) still logged two 2000 ms probes while a monitor was
genuinely plugged. That is consistent with each being the first probe of a
*new attachment*, which is entitled to a fresh budget, and it is not consistent
with the bug. The captured logs cannot distinguish the two.

So: not disproven, not proven. If you want a real before/after, drive a sink
that fails to train its link and count probes per attachment generation — that
is exactly what `relink_*` in `dcp-fabric-test.c` covers, and those tests could
not be built here because `dcp-fabric-test.c` is not listed in
`drivers/gpu/drm/apple/Makefile` in this tree. Wiring them up is the right
first step before merge.

## What this patch does not fix

The internal panel going dark when it is placed beside the external is a
different bug on a different code path — see
`x11-two-panel-limitation.md`. The relink loop runs on the second DCP
(`31ac00000.dcp`, the `dcpext` instance, `is_main_display: 0`); the internal
panel is driven by `28ec00000.dcp`. An earlier draft of the commit message
claimed the loop blacked out the internal panel too, and that the only way out
was a hard reboot. Both were wrong and have been removed: the loop power-cycles
the dcpext DCP, and the black internal panel is the framebuffer-size rejection.

## Upstream status (checked 2026-12-15)

`aurora-silicon/linux` `main`'s `drivers/gpu/drm/apple/dcp-relink.h` is
byte-identical to the file at `omacom/linux-aurora` `508e6329d3ba`, the base this
patch was made against (0 differing lines). The three defects described above
are therefore still present upstream, and the patch applies unchanged. Nothing
else about its effect has changed: it remains unproven, for the reasons given.

# Migration plan: MFC host → Rust host (staged)

Status: agreed 2026-12-04, execution postponed — resume when time allows.

**The Rust port of the host lives in this repository** under [`host-rs/`](../host-rs/README.md).
The earlier WASM-based sketch in [`sdk/README.md`](../sdk/README.md) is superseded.
The approach proven by `qqrm/traffic-monitor-battery-plugin-rs` — native Rust +
a minimal adapter to the pinned upstream `ITMPlugin` ABI — is the way forward;
no WASM layer.

## Motivation

The 2026-12-04 production hang was a host deadlock, not a plugin bug: the
monitor thread held the plugin lock `m_cs` while making blocking `SendMessage`
calls (its own `WM_MONITOR_INFO_UPDATED`, plus ones issued inside plugin
`DataRequired` callbacks), while the UI thread waited on the same lock in
`CheckAndReloadPlugins`. Fixed on branch `task/hot-reload-pointer-fix`
(commit "fix: break plugin-lock deadlock between monitor and UI threads").

The bug class — "host holds a lock while synchronously calling foreign code" —
is structural in the MFC host. The Rust host must make it impossible by
construction:

- no host lock is ever held across a plugin call;
- plugin calls run on a worker with a bounded timeout;
- a wedged plugin degrades to a stale tile, never to a frozen host.

## Where we are

| Piece | State |
|---|---|
| Battery plugin | **Done** — `qqrm/traffic-monitor-battery-plugin-rs` (private): native Rust core + MSVC adapter, validated in production |
| AI-usage plugin | C++ (`qqrm/better-trafficmonitor-ai-usage-plugin`) |
| MFC host | This fork, patched; stays as compatibility bridge until the Rust host is stable |
| Rust host | Not started; lives in `host-rs/` here |

## Honest constraints

- The MFC host is ~35k LOC. Its value is the long tail: taskbar embedding on
  Win10/11, skins, settings dialogs, traffic history, multi-monitor/DPI,
  autostart, hardware monitoring via LibreHardwareMonitorLib (a .NET assembly).
  That tail is months, not weeks — plan to cut it by feature.
- The battery plugin's adapter sends `SendMessage` to the host from a worker
  tick. Legal per ABI and safe with the patched host, but the Rust host should
  offer a non-blocking notification path so plugins never need it.
- Golden pixel comparisons are fragile across machines (font smoothing, DPI);
  use tolerance metrics, not exact hashes.

## Stages and verification

| Stage | Work | Verification |
|---|---|---|
| 1 | Extract the reusable porting kit from the battery plugin repo: ABI adapter pattern, worker/DllMain lifetime rules, validation harness, native acceptance setup | a second plugin ports with only device logic written fresh |
| 2 | AI-usage plugin → native Rust on the kit | same gates as the battery repo: fmt/clippy/tests + native acceptance in the real host; behaviour parity vs the C++ build |
| 3 | Rust host shell in `host-rs/`: taskbar window, positioning, rendering, loader for the classic `ITMPlugin` ABI so existing C++ plugins keep working | side-by-side with the MFC host, behaviour diff, 1-week soak; deadlock-impossible calling convention per Motivation |
| 4 | Parity: settings UI, skins, history, hardware monitoring | feature checklist; hardware likely a LibreHardwareMonitor helper process over JSON IPC |

## Kill criterion

If stage 3 shows Win11 taskbar embedding is unstable in the Rust shell, or the
estimate balloons, stop at the hybrid: patched MFC host + native Rust plugins.
That is already a win on its own.

## Rough sizing

Stage 1: days. Stage 2: ~1 week with gates. Stage 3: several weeks. Stage 4:
the main debt (months), sliced by feature.

## Notes

- This fork is public (forks cannot be made private) — keep it professional;
  nothing sensitive belongs here anyway.
- Battery plugin repo keeps its own plugin-specific docs; host strategy lives
  here only.

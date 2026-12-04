# Migration plan: MFC host → Rust host (staged)

Status: agreed 2026-12-04, execution postponed. Companion to [`README.md`](README.md)
(strategy and acceptance criteria); this document is the concrete stage plan.

## Motivation

The 2026-12-04 hang (hang-20261204.dmp) was a deadlock: the monitor thread held
the plugin lock `m_cs` while making blocking `SendMessage` calls (its own
`WM_MONITOR_INFO_UPDATED` and ones inside plugin `DataRequired` callbacks), while
the UI thread waited on the same lock in `CheckAndReloadPlugins`. Fixed in the MFC
host (commit "fix: break plugin-lock deadlock between monitor and UI threads"),
but the class of bug — "host holds a lock while synchronously calling foreign
code" — is structural. The Rust host must make it impossible by construction:
one WASM instance per plugin, calls dispatched on a worker with a timeout, no
host lock ever held across a plugin call.

## Honest constraints

- The MFC host is ~35k LOC. Its value is the long tail: taskbar embedding on
  Win10/11, skins, settings dialogs, traffic history, multi-monitor/DPI,
  autostart, hardware monitoring via LibreHardwareMonitorLib (a .NET assembly).
  The tail is months of work, not weeks — plan to cut it by feature.
- ABI v1 (`abi/tm_plugin_abi.h`) is incomplete: no plugin options dialog, no
  mouse clicks, no host→plugin `OnMonitorInfo` push, no extended info. Battery
  plugin fits; full parity needs ABI v2. Accept this up front.
- "Third-party plugin as oracle" is weak: nobody will rebuild external C++
  plugins for wasm32-wasi. The real oracle is the adapter bridge (stage 1).
- Golden pixel hashes are fragile across machines (font smoothing, DPI).
  Use a tolerance metric, not an exact hash.

## Key addition: the adapter bridge

The README has a gap: a WASM plugin cannot load in the current MFC host, so
between "plugin ported" and "Rust host ready" there is a verification vacuum.

**`wasm-adapter.dll`** closes it: a classic `ITMPlugin` DLL that embeds wasmtime
and loads a WASM module. A ported plugin then runs in the production MFC host
*today*, side by side with the old C++ plugin, with value/rendering comparison
on real data. That adapter is the true compatibility oracle.

## Stages and verification

| Stage | Work | Verification |
|---|---|---|
| 0 | `crates/plugin-host`: wasmtime loader, fixture, ABI smoke test | README criteria 1–4 |
| 1 | battery plugin → Rust/WASM + adapter in the MFC host | values/rendering == old plugin, 10-reload soak, WASM import audit |
| 2 | AI-usage plugin → Rust (native core + ABI layer) | same gates + network fixtures |
| 3 | Rust shell: window, taskbar positioning, rendering, ABI loader | side-by-side with MFC host, behaviour diff, 1-week soak |
| 4 | Parity: settings, skins, history, hardware | feature checklist; hardware likely a LibreHardwareMonitor helper process over JSON IPC |

## Kill criterion

If stage 3 shows Win11 taskbar embedding is unstable in the Rust shell, or the
estimate balloons, stop at the hybrid: MFC host + Rust plugins via the adapter.
That is already a win on its own.

## Rough sizing

Stage 0: days. Stage 1: 1–2 weeks with gates. Stage 2: ~1 week. Stage 3:
several weeks. Stage 4: the main debt (months), sliced by feature.

## Notes

- Repos: host fork `qqrm/TrafficMonitor` (public), Rust battery plugin
  `traffic-monitor-battery-plugin-rs` (private), SDK repo
  `qqrm/trafficmonitor-plugin-sdk` referenced by the README does not exist yet —
  create it (private) when stage 0 starts, or keep the SDK here and fix the
  README references.

# host-rs — Rust port of the TrafficMonitor host

Not started. Entry point for the staged port described in
[`docs/HOST-MIGRATION-PLAN.md`](../docs/HOST-MIGRATION-PLAN.md).

## Scope

A Rust replacement for the MFC host (`TrafficMonitor/`): taskbar window,
positioning, rendering, and a loader for the classic upstream `ITMPlugin`
ABI so existing C++ and Rust plugins keep working unchanged.

## Design constraints (from the 2026-12-04 production deadlock)

- No host lock is ever held across a plugin call.
- Plugin calls run on a worker with a bounded timeout.
- A wedged plugin degrades to a stale tile, never to a frozen host.
- Plugins get a non-blocking notification path; no `SendMessage` from worker
  threads to the UI.

## Stage order

Stage 3 of the migration plan starts here. Until then this directory holds
only this README — do not scaffold cargo projects ahead of need.

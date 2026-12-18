# M3/M4 source and control migration

This increment keeps all device and solver gates unchanged while moving the source boundary toward the task-book architecture.

`observe_selected_launch` is a pure host adapter for the already admitted selected-gun, launch, environment and owner-velocity observations. It is used by `actual_launch`, selection hold preparation, `WeaponSnapshot` and prediction. It does not read memory, renew timestamps, integrate a trajectory or send input. The pixel path explicitly requests a desired-barrel direction; the legacy path requests the measured actual barrel direction.

`ControlContext` reports backend-specific units and runtime generations. `WePixelRuntime` now exposes bounded profile-matching dimensions without exposing device or control identifiers. This is diagnostic output only.

`PayloadFamily`, `ControlFamily` and `MuzzleSet` are pure source contracts. Unknown families remain unknown. The current selected-only muzzle is never promoted to a complete group, and no WE multiple solver or controller branch is enabled by these types.

`DiagnosticsCounter` is a pure bounded counter contract for the next Service migration. It distinguishes unique source observations from loop ticks and tracks pause, cadence, send outcome and mechanical-axis evidence without changing control.

Validation on the MSVC Release build:

- `assist_diagnostics_regression`
- `weapon_capability_regression`
- `control_context_regression`
- `aim_context_regression`
- `missile_collector_regression`
- `we_runtime_regression`
- `assist_service_regression`
- `assist_pipeline_regression`
- `native_rocket_reader_regression`
- `scene_launch_regression`

All 10 targeted tests passed. The full-suite `geometry` baseline remains a separate known failure.

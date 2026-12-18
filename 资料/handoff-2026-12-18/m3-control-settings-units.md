# M3: control settings and persistent units

Status: integrated into the production Service and menu; combined MSVC Release product build and seven targeted CTest suites passed. No DMA, KMBox, live process, or physical input was used by this increment.

## Settings contract

`assist::Settings` retains `we_pixel` as the backend selection. Parameters now live in independent nested preference types:

- `Settings::PixelSettings pixel`: `speed_percent=80`, `smoothness_percent=65`, `max_step_counts=6`.
- `Settings::LegacyAngleSettings legacy_angle`: `smoothing_ms=120`, `deadzone_rad=0.001`, `max_counts_s=220`, `max_accel_counts_s2=1600`, `max_step_counts=6`.

The existing typed `PixelControlSettings` and `AngleControlSettings` adapters each consume only their corresponding preference object. Their validity rules and control arithmetic are unchanged. `ControlContext.max_step` continues to report the active backend's cap; each active backend JSON object now also labels its own `max_step_counts`.

`same_settings` detects edits to either stored object. `same_control_settings` compares common selection policy plus only the active backend's parameters and cap. Editing the inactive backend preserves the current follow session; changing the active cap or switching backends still requires the existing control reset/rearm path.

## Persistence and migration

The canonical format is `aim_v2.control` with required integer `schema: 1`, optional `pixel` and `legacy_angle` objects, and field names matching the nested preferences above. Missing backend objects or fields use the independent safe defaults. The current example configuration includes both objects.

Only when `control` is absent, legacy AIM top-level `we_speed_percent` and `we_smoothness_percent` migrate to pixel percentages; legacy `smoothing_ms`, `deadzone_rad`, `max_counts_s`, and `max_accel_counts_s2` migrate to the angle object. The former shared `max_step` migrates to both caps, preserving old behavior for either backend. Bounds and numeric types are still validated.

Presence of `control` makes the new object authoritative. Old top-level tuning is ignored even when the new object is partial, so omitted new values never inherit obsolete tuning. Null/non-object control objects, missing or non-integer/unknown schemas, unknown control/backend fields, non-object backend values, invalid types, and out-of-range parameters are rejected. Serialization writes only `control`, never the old tuning fields.

Live master/telemetry gates are still excluded from persistence and decoding still clears telemetry. Automatic setup opt-ins and physical input gates are unchanged.

## Review and verification

The root agent owns `service.cpp` and the assist CMake integration; this increment does not modify either file. No frozen WE vectors or reference arithmetic expectations were edited.

The root agent built the Release product and the following related checks in the existing MSVC build:

- `wt_menu_tests` / `menu_regression`: canonical independent-parameter roundtrip, legacy migration including both caps, explicit-new precedence, partial-object defaults, stable save, forbidden live-gate persistence, strict schema/type/bounds rejection.
- `wt_control_context_tests` / `control_context_regression`: active units and different caps, inactive edits reaching general settings without rearming control, active-cap changes, independent legacy/pixel emitted-count caps, existing typed/scalar runtime equivalence.
- `wt_assist_controller_tests`, `wt_assist_session_tests`, `wt_assist_service_tests`: existing regressions after direct caller field-path migration.
- `wt_product`: actual menu and Service linkage with the canonical settings declaration.

Static checks completed: repository-wide production/tool references searched, old Settings field accesses removed (remaining flat angle accesses belong to `AngleControlSettings`); `git diff --check` passed. No frozen WE vectors or arithmetic expectations were changed.

Final combined CTest result: 7/7 passed in 64.31 seconds. Menu passed 205 checks; control context 47; new legacy backend 240; Service 269; session 48; controller 129; WE runtime 175. Service and WE runtime use synthetic frames/plants/transports and exercise the actual host dispatch path without a real device. An independent read-only code review found no remaining confirmed regression after the ACK trace-cancellation fix. Unrelated established algorithm/GPU/DMA regressions were not repeated.

These results establish configuration migration, per-backend parameter consumption and synthetic host behavior. Menu acceptance with the user's private settings, real physical input, multi-context restoration and live response still need their own observations; no new vehicle support, calibration or speed improvement is claimed.

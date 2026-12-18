# M1 diagnostics Service integration

The bounded `assist::DiagnosticsCounter` is now connected to the Service publish loop. Each worker publication builds a same-frame observation after the current backend update, including source timestamps, launch/selected-gun/target/solution availability, current profile binding, source/view/weapon tokens, axis samples and pause state. Repeated worker ticks remain visible as ticks but do not inflate unique observation denominators.

Tracking and calibration proposal/result channels remain independent. The counter does not replace or weaken the existing final preflight, physical-hold, identity, freshness, profile or KMBox confirmation gates. `Status::diagnostic_counter` is explicitly marked `observational_only` and reports `availability_denominator=unique_observations`.

Validation: Release `wt_assist_service_tests` passed 180 synthetic checks, including the Service publication schema; the pure diagnostics suite passed 33 checks. The targeted source/control/weapon/collector/WE regressions remain green. Full build output is from `D:\CodexWork\wt-replay-missile-warning-msvc`.

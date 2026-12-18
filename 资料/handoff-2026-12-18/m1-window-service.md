# M1 bounded timed windows in Service

Date: 2026-12-18. This increment adds timed diagnostics to the existing worker; it creates no acquisition owner, device action or control decision.

`DiagnosticWindow` consumes the same `DiagnosticObservation` as the counter. It integrates source states against each producer's original lease between observations, with an explicit maximum observer gap. It separates elapsed, covered, unknown and externally qualified time. A missing carrier is distinct from a missing weapon field. No held button or available source is accepted as independent evidence that a target should be continuously visible.

Service automatically opens a 30-second window while telemetry is enabled, retains the last completed report and starts the next. Disabling telemetry or stopping Service publishes a partial completion. `last_full` and `last_partial` retain the most recent result of each kind separately; a short shutdown interval cannot replace the full window's evidence. `Status::diagnostic_window` identifies these automatic windows with scenario qualification `unknown`; they cannot claim the task book's 95% qualified availability acceptance.

The window receives tracking/calibration proposals and their actual send-boundary results. It separately reports proposal intervals, API dispatch-start intervals, preflight rejections, confirmations, uncertain/not-written results and call duration. Late results belong to the window of their proposal without extending its duration. Unassigned results and unresolved proposals stay explicit. API call time is neither hardware execution time nor native mechanical response.

Actual/desired angular separation is sampled using original gun/pose times. Pixel error, when available, is in native game pixels and bound to a host semantic target token plus independent source/feedback times. It never serializes raw entity keys. Quantiles use exact nearest rank only after completion and while the bounded 8192-sample store has not overflowed; missing/overflow/active-window quantiles are unavailable. Live status publication does not sort retained metrics on every tick.

The pure API can accept an explicit frozen-desired-axis response episode, with target/context continuity, first-observed t50/t90 upper bounds and censor reasons. Production Service does not infer such a stimulus from a hold or ACK; its response-episode metrics remain unavailable until a separately established experiment supplies one. Acquisition, solver and render CPU timing are not invented by this window; existing acquisition pipeline timing remains a separate report.

## Integration verification

The pure temporal regression covers original-lease splitting, observer gaps, explicit qualification, unknown scenarios, pause duration, command cadence, late completion, independent pixel producer stamps, explicit axis response, context changes, bounded overflow and clock rejection. Service integration covers begin, partial completion, restart, preservation of the last report and final stop, without constructing a device.

The complete Release build and all 58 CTest regressions passed in 65.53 seconds. The final full/partial report retention change passed another rebuilt Service regression in 22.46 seconds. These synthetic checks do not establish live tracking speed or impact accuracy.

## Actual read-only source precheck

A 34.11-second isolated run of the preceding `8df22a7` build was executed with `--observe-only --aim-telemetry`, the existing runtime and exact `.15` profile. The `.15` code/header binding passed. It produced 786 valid and four invalid acquisition frames and 785 unique diagnostic observations. Selected-gun, launch and target-point ready counts were all zero; the final Plan reason was `owner_not_active`. Device connection and master stayed false, and actual input reports were zero.

This precheck confirms current build binding and honest source withdrawal. It cannot serve as a valid-vehicle fixed-view acceptance, model match, controller response or speed benchmark. The 40.94 ms mean acquisition iteration and 41.15 ms mean publication gap belong only to this unqualified source scene. Raw session/menu files remain in the local ignored build directory. A subsequent window-enabled run must be evaluated separately from this precheck.

## Window-enabled process acceptance

The final window-enabled isolated run completed normally after 34.17 seconds. Its exit report retained both a full 30,000,000,000 ns window and a separate 4,073,770,600 ns partial window. The full window contained 694 unique observations; selected-gun and launch ready durations were zero. Its qualification was unknown for the entire 30 seconds, eligible time was zero and 95% acceptance remained false. Tracking and calibration transport attempts were zero, as were actual input reports; connection and master remained false. The final Plan reason remained `owner_not_active`.

This verifies full-window retention, partial shutdown, unknown qualification and no input output in an actual `.15` acquisition process. It does not verify a valid vehicle source, a matching control model, aim response, mechanical lag or a new vehicle family. The process was confirmed stopped before further native transport fixture tests or another acquisition owner.

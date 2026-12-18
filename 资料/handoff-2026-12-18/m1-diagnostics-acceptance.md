# M1 diagnostics and typed-source acceptance

Date: 2026-12-18. Baseline: `72e1a41` plus the increment containing this document. This continues the project task book; it does not claim a live improvement in AIM response or complete vehicle coverage.

## Current observations

Service observes the immutable `processed_frame` / `processed_native` consumed by the current worker after that backend has updated. It does not combine a newly arrived mailbox frame with a previous Plan or feedback result. Sequence, epoch, telemetry generation and original producer times remain independent. Cached plan refresh now also includes telemetry generation, including the pixel path that returns before legacy generation handling.

`diagnostic_counter` is the authoritative bounded counter source. Worker ticks, acquisition frames and unique source observations have separate denominators. Reprocessing the same observation records repeated/stale ticks without manufacturing availability samples. Target/solution fields retain the current Plan's own expiry. Selected-gun identity requires the current unique usable owner, weapon and selected muzzle; native angle/axis semantics remain separate evidence.

Binding tokens track semantic source, weapon and view changes. Missing views do not replace a known view or create a new token every tick. Axis deduplication retains both independently sampled gun and owner-pose timestamps, rather than only their minimum lease time; weapon changes start a new axis comparison context.

## Command and status boundaries

Tracking and calibration maintain independent proposal, preflight-rejection, cadence and delivery channels. Each nonzero proposal is completed once at the actual send boundary; early refusal records no transport attempt. A call to `move_auto` is one attempt, with header-correlated confirmation, uncertain delivery and not-written results kept distinct. The counters do not authorize, suppress or retry a device write.

Status serializes counters at most once every 50 ms. The older `diagnostics` object is a labelled compatibility projection of the same unique-observation/tracking counters, replacing its former independent counting path. Bounded pause labels, axis errors and proposal magnitudes remain available without serializing whole frames.

`make_capability_report` checks source leases at publication. Service additionally checks mode, frame pairing, the Plan's shorter validity window and prediction snapshot freshness before declaring a solved prediction. WE profile matching requires this tick's feedback update and current source/feedback times. Family and capability reports use the same admitted context, so disabling telemetry or replacing the source withdraws retained shadow status.

## Synthetic acceptance

The Service fixture uses invented stable weapon/muzzle identities and an in-memory transport. Final-poll tests wait for the hook's completion and the consuming worker publication, retaining all original no-send assertions.

Added acceptance covers:

- Six confirmed calibration writes and one tracking write with separate cadence and exactly one result per command.
- Final-poll release producing one rejected proposal and zero transport attempts.
- Repeated and expired immutable frames without denominator or binding-transition inflation.
- Missing/ambiguous owner and weapon/muzzle identity withdrawal; unavailable angle semantics do not erase independently proven identity.
- Consecutive invalid views, restoration of the original view and a genuine projection change.
- Same-sequence/epoch producer stamps with a changed telemetry generation and invalidated selected source, followed by recovery and telemetry shutdown.
- Independent producer timestamp updates and weapon-context changes in axis deduplication.

Final integration verification in `D:\CodexWork\wt-replay-missile-warning-msvc`:

- Complete MSVC Release build, including `WT-DMA.exe`: passed.
- CTest: 56/56 passed in 65.97 seconds, including both geometry regressions, Service, WE runtime, source, solver, transport, menu and render regressions.
- Service: 260 synthetic checks; pure diagnostics: 39 checks; typed context: 28 checks; typed solution: 38 checks.
- Existing selected-gun fixtures: 120 checks; geometry: 78 checks.
- `git diff --check`: passed.

These totals come from that CTest run's test output. No actual DMA/KMBox, private configuration, profile or raw capture was used by these tests, and the running program was not restarted.

## Remaining task-book work

M1 code and synthetic acceptance are in place. A fixed-view live baseline is still needed to attribute slow tracking to source availability, profile matching, controller output or vehicle mechanics, then compare convergence and overshoot after a targeted change. M2 still needs the remaining canonical solver-input migration. M3 control separation and M4 active-member/full-group bindings remain separate increments.

`8bbb543` stays in task-book section 6.3 as an independent missile-cache/source layer. Its cache/binding/relation counts are not AIM command counts, and source-self/proximity evidence cannot establish a unique local target or enable a warning.

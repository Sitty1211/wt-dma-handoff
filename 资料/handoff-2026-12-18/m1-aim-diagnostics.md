# M1 AIM diagnostics

Date: 2026-12-18. Source commit: `8bbb543` plus the diagnostics change in this handoff.

`assist::Status::diagnostics` is a bounded, observational counter set. Service ticks and unique `(sequence, epoch, telemetry_generation)` frames are counted separately so a 4 ms worker loop cannot be mistaken for a frame rate. Per-frame counters cover launch validity, selected-gun binding, target-point availability, prediction readiness and current profile matching. A fixed 16-slot reason table records new output-pause reasons only; it does not serialize an unbounded stream of source text.

Proposal cadence records planned proposals and preflight rejects separately from actual KMBox sends. A send is counted only when `move_auto` is called; correlated header ACK and `Delivery::Uncertain` remain separate outcomes. Axis error uses finite actual/modelled world directions only. Source-token, view-context and weapon-identity changes are transitions after the first observation. Mean interval, mean step and mean axis error are derived from bounded integer counts and sums.

The `8bbb543` missile collector remains a separate source family. Its cache/binding/relation counters are not folded into AIM proposal counters and still do not authorize a local-target alert.

Validation:

- Release `wt_assist` and the service/pipeline/collector targets build in `D:\CodexWork\wt-replay-missile-warning-msvc`.
- `wt_assist_pipeline_tests`: 120 checks passed, including diagnostics JSON schema.
- `wt_assist_service_tests`: 179 checks passed.
- Targeted CTest (`missile_collector`, `assist_service`, `assist_pipeline`, `native_rocket_reader`): 4/4 passed.
- The known unrelated `geometry` baseline failure remains unchanged and is not hidden by this increment.

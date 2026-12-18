# M1 following cadence review

2026-12-18, source baseline `298a736`. Read-only review by the requested
6.1-sol/xhigh subagent; no code changes, tests, DMA or device operations.
No deterministic per-frame controller reconstruction, changing source token
from ordinary sequence advancement, or prediction-sign port error was found.

Two existing constraints deserve separate measurement:

1. `we_tracking.cpp` confirmation sets `last_report_` and its motion clock to
   dispatch completion. The next tick still waits the default 10 ms report
   period. Synchronous transport therefore gives an approximate dispatch-start
   floor of previous API duration plus 10 ms. Historical tail observations
   (API median 8.93 ms and minimum dispatch interval 19.24 ms) fit this mechanism.
   It matches the recovered WE runtime policy; this is not an established
   port defect or an explanation of longer blackouts.
2. Session schedules ordinary optional AIM at least 25 ms apart. If its
   non-collision work exceeds 20 ms, it schedules the next attempt 100 ms after
   completion. That can outlive the original 100 ms source lease; invalid
   feedback then blocks tracking, resets velocity/accumulation and requires
   a fresh intent anchor. Existing evidence does not prove that this cooldown
   caused the user's reported slow response. Two-second status snapshots
   cannot reconstruct each triggering event.

The smallest useful next live evidence is one complete 30-second follow
window with a nearby admitted target, fixed weapon/view and an already
matching saved model. No repeat calibration is implied. Read
`diagnostic_window.last_full` for source/target/solution/profile spans, pauses,
dispatch/API cadence, pixel error and actual/desired-axis separation; read
`diagnostic_counter` for source/view/weapon transitions, and `aim_telemetry`
for elapsed minus collision work, budget expiry and source rejection.
Scenario visibility and t50/t90 remain separate, qualified measurements.

No gain, step cap, lease, ACK rule or acquisition cooldown was changed from
this review. If exact cooldown causation is needed, add per-event/cumulative
cooldown instrumentation before drawing a conclusion from sparse snapshots.

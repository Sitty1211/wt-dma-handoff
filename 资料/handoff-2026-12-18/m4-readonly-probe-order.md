# M4 read-only group probes: fair first access and publication boundary

The affected `54d4c74` observation is recorded in
[geometry batching live](m4-geometry-batch-live.md). Selected's complete
projectile/partial world chain still consumed only the remaining *original*
optional budget after ordinary AIM and producer diagnostics. The change here
does not reset or enlarge that budget.

Explicit Observe/Group retains ordinary AIM publication first and the250ms
diagnostic interval. Each eligible same-Frame diagnostic turn alternates
selected-first/producer-first, reset to selected-first on a verified binding.
Both readers share the one existing SourceReadBudget and the same
`optional_begin+8ms` absolute cutoff, batch/request/byte bounds and DMA owner.
Each reader runs at most once in that turn. An admitted bundle avoids calling
the unrelated second path; preparation and concrete rejection do not become a
permission to skip native guards or enable a new control source.

Selected enriched-Frame publication now occurs before retained JSON formatting,
with source current/deadline/budget checks both before and **after** copying the
Frame. Only payloads still current after the copy are published; individual
expired payloads are removed. Ordinary producer publication receives the same
post-copy deadline/current recheck. Diagnostic failure never clears an already
published ordinary AIM Frame, and no source timestamps or leases advance.
Independent review checked successful-frame overwrite, ownership, budget and
control boundaries; the suggested symmetric post-copy producer check is applied.

The new [selected event counters](m4-selected-source-event-counts.md) are wired
only after an actual selected poll. Original poll ID and verified epoch prevent
status/render duplication. Publication facts come from the final host checks,
and actual publication is marked only after `aim_frames_.publish`. These return
values are bookkeeping, not operation gates. The4Hz diagnostic report is the
only ordinary export; no address/identity payload or new owner is introduced.

The Release product links. The affected exact-event accounting regression
passes38 synthetic checks (1/1,0.07 seconds). Prior source/geometry/control
regressions are unchanged and were not repeated. New scheduling/publication
behavior still requires one affected input-disabled real observation; synthetic
counts, a clean package and this review do not establish dynamic source,
response or all-vehicle capability. Full M0–M7 remains open.

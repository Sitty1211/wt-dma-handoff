# M2 typed native feedback and inverse boundary

Date: 2026-12-18. Baseline: `6578ead`. This continues the full M0–M7 task book.
It does not add a game binding, vehicle class, input authorization or live
response/accuracy acceptance.

`WeaponSnapshot::native_geometry` now carries the already guarded selected
gun's complete `WeaponKey`, frame sequence, original angle and owner-pose times,
native transform chain, owner TMatrix and raw measured world axis. The raw axis
is distinct from the normalized selected-muzzle launch axis, preserving exact
native angular-error arithmetic. This is a pure Frame adapter; it adds no DMA
read or acquisition owner and does not require a ballistic launch to be valid.

`detail::resolve_native_request` now accepts only `AimContext`, the seeded Plan,
the caller's time and held state. It has no Frame parameter or entity traversal.
The production prediction entry uses the same context it gives the typed
prediction kernel. Direct compatibility preparation retains the existing
`control_feedback_reason` check, reconstructs a Selection from the already
chosen Plan identity/point, and builds its context without running acquisition
ranking again. The native kernel then uses the observed muzzle origin for the
direct ray, while the read-only direct preview remains camera-based.

The original 12-iteration bounded inverse, derivatives, radian differences,
0.2-radian per-iteration limit and 0.8-radian local range remain unchanged.
Full weapon/target/build/generation/sequence pairing and original producer
leases are checked before solving. Shorter field leases shorten the result;
future, extended, stale or mixed observations fail. Unknown angle conventions,
missing complete selected identities and incomplete multi-muzzle identities
now fail at this boundary instead of relying on a later host rejection. No
unknown convention or missing identity is assigned a default.

Activation, calibration/profile matching, current-target recheck, physical hold,
final preflight, one actual transport call, correlated confirmation and
uncertain-delivery cancellation remain in the existing Service/backends. A
resolved native request is still not permission to send. No game, DMA runtime
or KMBox process was started by this increment.

Validation in the existing MSVC Release tree:

- Product `wt_live` build passed.
- New typed-native suite: **454 synthetic checks, 75 exact comparisons** against
  frozen `6578ead` native inverse/direct preparation; all 75 admitted numerical
  cases matched exactly. Coverage includes direct/prediction, held/unheld,
  varied angles/targets, the inclusive 100 ms boundary, independently aged
  angle/pose sources, a raw non-unit axis, and direct operation without a
  projectile model or target velocity.
- Boundary checks reject mismatched identities/context/stamps, stale/extended
  leases, unavailable provenance, invalid factors, wrong raw/normalized-axis
  pairing, unsupported units, removed targets and inactive direct control.
- Nine existing related CTests passed: typed direct (251 checks / 56 comparisons),
  typed prediction (3408 checks / 137 comparisons), Service (269), pipeline
  (132), context (28), controller (129), legacy backend (240), sessions (48) and
  control context (47). The Service run took 22.69 seconds. Unrelated established
  regressions were not repeated. A final unknown-provenance rejection was then
  covered by the rebuilt typed-native suite and product, without repeating
  unrelated successful suites.
- Read-only subagent review found no actionable bug. `git diff --check` passed.

M2 still requires the remaining module-dependency audit and the live comparison
of independent target-point acquisition with drawing disabled. M1 near-target
response improvement, M3 host/device separation, M4–M6 real source/control
coverage and M7 final release acceptance remain open.

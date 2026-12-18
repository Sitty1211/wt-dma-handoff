# M2 typed direct preview kernel

Date: 2026-12-18. Baseline: `c1fd1f0`. This increment migrates the present-target
preview calculation into `detail::solve_direct(Plan&, const AimContext&, now)`.
The production `preview_direct` entry selects once, constructs the same context
it returns to Service, then calls the typed kernel. The kernel has no `Frame`
parameter, entity traversal, device, file, DMA, renderer or clock access.

The direct reference remains a ray from the observed camera eye to the selected
current point. A selected gun, muzzle, launch parameters, target velocity,
projectile prediction, active game window or response profile is not required
to display that preview. `direct_source_ready` describes the fuller weapon
context; it is not substituted for admission of the camera/target facts. The
existing `prepare_control_request` still separately checks current feedback,
uses the muzzle origin and resolves native angles before a legacy request can
be considered. Pixel/legacy preflight, physical hold and transport are unchanged.

The new pure boundary verifies owner/target/sequence/epoch pairing, matching
core producer stamps, camera stamp/value agreement, selected-point value,
source and original lease. Future, extended or expired observations are
rejected. A shorter admitted field expiry shortens the result; the kernel does
not refresh any producer time. It does not infer a ballistic, hit, collision or
native-output result, and clears stale trajectory/flight/pixel-compensation
claims on recomputation. Selection and its original range/FOV/model-point
policy remain outside the kernel.

Validation in the existing MSVC Release build:

- Product `wt_live` build passed.
- Four relevant CTests passed: typed direct, pipeline, typed context and native
  controller; established unrelated suites were not repeated.
- Typed-direct checks: **251 synthetic checks, 56 exact comparisons** with the
  frozen `c1fd1f0` direct stage. Cases include the inclusive 100 ms boundary,
  absent gun/launch/velocity, shifted camera, camera/gun/reticle acquisition,
  observed model/upper points with shorter pose leases, held offscreen identity,
  degenerate rays, invalid typed facts and stale-result withdrawal.
- Existing suites: pipeline 132, context 28, controller 129 checks.
- A read-only subagent review found no actionable behavior regression. An
  initial added reticle fixture exceeded the existing camera/reticle 20 ms skew
  and was corrected to its inclusive boundary; no production guard was changed.

No live reader or KMBox was started for this increment. It completes the typed
direct-preview calculation boundary, not native feedback migration, response
or accuracy acceptance, independent-point live acceptance or M2 as a whole.
M0–M7 and all vehicle/weapon source/control requirements remain active.

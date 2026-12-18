# Production point and control boundaries

Date: 2026-12-18. Source baseline: `422be96`. This increment continues the entire M0–M7 task book; it does not complete the live M1 improvement, all M3 separation or universal vehicle support.

## Target point and geometry demand

`AimPointObserver` admits current Frame membership once per immutable frame. The result carries full entity key, sequence, epoch and telemetry generation. `resolve_aim_point` consumes those source values and an explicit expected identity, with no Frame, renderer or device access. Original core, model-pose and fallback-bounds leases stay independent. Model center/upper-model calculations and explicit reference fallback preserve the previous value/source/stamp behavior; stale or partial geometry is unavailable. A copied entity detached from its Frame is not an admitted observation.

The old model envelope math, immutable local mesh-bounds cache and mesh/transform validators moved to `wt_model_geometry`. Renderer and AIM share that pure library. `wt_assist` no longer links `wt_render`; the generated point-test project does not reference the render target or D3D libraries. Existing render calls retain their public envelope and validation behavior.

Production `selection.cpp` now consumes the point provider instead of its anonymous `reference_point` implementation. Frame indexing is built once rather than rescanning membership for every candidate, and the explicit reference policy does not compute unused mesh envelopes.

Moving a function alone would not remove the real data dependency: Session previously requested meshes only through ESP visibility and its quota. Main now supplies independent `AimGeometryRequest` values from AIM telemetry, target-point policy, categories and range. The same Session/DMA owner adds up to 32 deterministic enemy source requests, independently of ESP category/range/mesh controls. Reference policy needs no model request. Session's geometry pass also runs for this independent demand. Generation changes withdraw old context when the source policy changes.

This is a bounded request policy, not a promise that all requested geometry is available. Existing reader population, resource, time, identity and final-pose guards remain authoritative. AIM and display requests share the existing overall reader budget; exhaustion remains missing data. There is no second connection, old world-pose reuse, new game field or inferred collision surface.

## Backend-specific control settings

Service now passes `PixelControlSettings` to WE pixel tick and `AngleControlSettings` to the native-angle controller. The pixel entry receives count cap plus percentage speed/smoothness; the angle entry receives common selection policy and only its own angular/count limits. Servo also consumes the typed angle settings. Compatibility entry points adapt the previous arguments and do not contain a second control algorithm.

The native-angle controller reconstructs only the common selection policy for its final current-target check. Its gains and movement limits do not come from pixel preferences. Changing inactive-backend tuning no longer disarms the active backend; changing active tuning, common target/hold policy or backend still invalidates the control configuration. Invalid typed settings produce no proposal/motion rather than silently clamping invalid pixels/count limits.

Native feedback admission, current target check, profile matching, physical release/hold continuity, preflight, one-send confirmation and uncertain-delivery behavior are retained. The pixel tracking ledger and native response settlement remain the existing implementations. No speed/gain retuning, real calibration, KMBox connection or live output was performed for this increment.

## Verification

- Point regression compares 36 synthetic valid cases exactly against frozen `422be96` point/envelope code, covering model and bounds preference, rotations, translated parts and all three policies.
- Independent cases reject stale/future/partial/non-affine geometry, wrong key/sequence/epoch/generation, copied/duplicate members and invalid policy. Explicit reference fallback remains available only when its own source is valid.
- Geometry-demand checks cover deterministic bounded selection, independence from display admission, disabled demand, invalid budgets, categories and unknown local army.
- Control regression checks backend isolation, active-setting changes, typed/wrapper native decisions, invalid angle settings and matching typed/scalar WE proposals through actual synthetic acknowledgements. Invalid typed pixel settings emit no proposal.
- Complete MSVC Release build and 59/59 CTest regressions passed in 65.48 seconds, including controller, Service, WE, geometry and GPU rendering checks.
- Point tests passed 101 checks including 36 exact baseline comparisons; control parameter/runtime tests passed 41 checks. Existing synthetic Service and controller suites passed 269 and 129 checks respectively.
- Generated `wt_aim_point_tests.vcxproj` has no reference to `wt_render`, `d3d11` or `dxgi`. Its executable links and runs through the pure geometry dependency.
- Separate `WT_ENABLE_AIM=OFF` Release `wt_live`/`wt_offscreen_tests` builds and `offscreen_regression` passed in the existing ESP build directory, checking that moving shared geometry did not require enabling AIM in the renderer product.
- `git diff --check` passed. All added fixtures are invented/address-remapped. No real device input or private model/configuration changes were made.

These synthetic checks do not prove aim accuracy, valid sources on new vehicle families, model alignment with ESP off in a live scene, or the whole M0–M7 objective. Follow-up acceptance must use a currently operable vehicle and the original source/profile/output gates.

# Typed AimSolution contract

`AimSolution` is a pure read-only adapter over the existing `Plan`. It preserves owner/target identity, original source leases, optional requested direction and solver metadata. It assigns a geometry meaning, not an impact/endpoint category:

- `None` for an unavailable result;
- `DirectReferenceRay` for the present target reference ray;
- `TargetRelativeCompensation` for WE's target-relative simulated shot correction.

`Plan::compensated_point` is simulated shot(t) minus target motion(t), expressed in world axes. It is not the projectile's world endpoint or a collision location. The adapter publishes it as `target_relative_compensation_point`, separately from `simulated_plane_crossing_world` (`Plan::plane_point`) and `target_at_plane_time_world`. It publishes no impact point. The final tracking-curve sample is never used to supply or infer these fields, and `collision_evidence` always remains false.

`Plan::valid` means that a native request was resolved. It can populate `native_request_resolved` only with finite request fields; it is not `control_ready`, a master/hold/profile/focus decision or permission to send. Pixel compensation can be a valid solution without a native requested direction.

The adapter rejects unsupported modes, missing/identical owner and target addresses, absent sequence/epoch, future or extended leases, stale target-point/snapshot stamps, nonfinite points/results and invalid flight times. Producer time is retained at the oldest admitted point/snapshot rather than refreshed during adaptation. The exact existing 100 ms boundary remains inclusive.

Validation: Release `wt_aim_solution_tests` and CTest `aim_solution_regression` passed 38 synthetic contract checks. These cover invalid identities/modes, future/expired/extended leases, nonfinite outputs, optional pixel/native request semantics, trajectory-tail noninterference and same-value adaptation of real synthetic legacy/pixel/direct `Plan` outputs. No DMA, device I/O, controller or Service gate is involved.

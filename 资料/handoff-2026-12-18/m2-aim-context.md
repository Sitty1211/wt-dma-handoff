# M2 typed AIM context adapter

Date: 2026-12-18. This is a source-only adapter on top of the current WT-DMA bindings.

`wt/aim_context.hpp` defines `Observed<T>`, `WeaponKey`, `WeaponSnapshot`, `AimTargetSnapshot`, `AimContext`, `CapabilityInputs` and `CapabilityReport`. `make_weapon_snapshot` and `make_aim_context` consume an immutable `Frame` plus an already selected `Selection`; `make_capability_report` consumes only explicit caller facts. They do not access DMA, devices, storage or clocks and do not authorize input.

The adapter carries the current owner position/kind, target kind, selected weapon identity, selected muzzle origin/actual axis, desired axis, paired native radians and their `GunAngleConvention`, guarded launch parameters, owner velocity, environment, target point/velocity, camera and verified reticle. Producer timestamps and 100 ms leases remain independent. Actual barrel direction and desired/modelled direction are separate fields. Unit kind is kept separate from weapon class and WE model class. The present WT source does not admit weapon class, WE model class or full muzzle enumeration, so those optionals remain empty.

Direct contexts require the selected source, target and camera only. Predictive contexts additionally require the existing guarded launch result, projectile parameters, velocity, environment and target velocity. An epoch change, owner mismatch, duplicate target address, stale point or replayed frame is rejected. Building a context never extends a source lease.

The core `predict` and `preview_direct` functions now accept an optional context output pointer. Service uses it only as a shadow result and publishes a bounded readiness summary; no control gate, solver, profile or device code consumes it. This avoids a second target selection and allows direct before/after plan comparison.

Validation: `wt_aim_context_tests` passed 22 synthetic source-contract checks with no I/O. The assist pipeline passed 123 checks, including shadow plan identity. The targeted M2/M1/native/collector CTest set passed 5/5. The test covers exact source preservation, independent stamps, default single-muzzle semantics, axis separation, separate direct/prediction leases, source-vs-control feedback, direct-mode operation without ballistic fields, explicit prediction/validation facts, epoch/owner/stale/replay/duplicate rejection and no implicit zero/default substitution.

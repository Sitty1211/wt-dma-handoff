# M4 dispatch identity, timing and readiness coherence

Date: 2026-12-18. Pure report boundary; no device, DMA, KMBox, live process or
runtime configuration was accessed. This increment changes only
`weapon_dispatch.hpp`, `weapon_dispatch.cpp`, its regression test, and this
handoff. It does not add a physics solver, a new live source, or input permission.
The readiness account here supersedes the earlier
`m4-family-dispatch.md` staging description.

## Corrections

The earlier dispatcher could report `solver_ready` from independent platform
booleans while the supplied snapshot lacked its actual ballistic fields. Its
platform and special facts also had no typed selected-weapon key, and
`ControlFamily` was not checked against the declared platform and mount.

The dispatcher now requires the family classifier's existing `family.weapon`
binding, its selected-muzzle binding, the snapshot owner, and the newly explicit
`input.platform_weapon` / `input.special_weapon` bindings to agree with the
whole current `WeaponKey`. That includes owner address/id/slot, weapon, epoch,
selected slot, selection mode, ammo kind, muzzle count/identity, telemetry
generation and build. Anonymous/unavailable observation provenance is rejected.
The family classifications still require an independently admitted mapper for
the exact `family.weapon` key; dispatch does not discover that mapper or infer
classifications from unit kind, a slot, or a WE model number.

Every contributing original lease must be current, nonfuture, ordered and at
most 100 ms. Their intersection is returned as `valid_until_ns`; dispatch never
refreshes a producer's sample. Independent sample times are allowed, with the
existing launch-source 20 ms maximum skew. An old classifier or binding cannot
be carried into a new source merely because both leases have not yet expired.

For ballistic input, `family.ballistic_parameters_ready` is necessary. The
dispatcher also verifies the admitted `LaunchSource` against snapshot
sequence/epoch/selected identity, muzzle, speed, inherited and initial velocity,
environment and original source times. The existing native mode-0 converter is
reused to check that typed mass/caliber/drag/live environment agree with the
cached native environment; matching cached copies alone are insufficient.

The control classification must match the physical platform/mount pair.
`GuidanceSight` is accepted only as a guided-missile contract on a known physical
launch pair; it supplies no invented guidance mount or controller.

## Honest result stages

- `classified`: admitted current family/muzzle classifications were paired.
- `contract_ready`: the scoped source contract passed. A special contract's
  legacy `special.solved` field is only a fact gate, not executed physics.
- `solver_ready`: the current selected-ground ballistic adapter has complete,
  coherent inputs. This is not a target intercept result or executed solver.
- `control_ready`: additionally requires current typed native actual/desired
  angles, desired direction, matching verified geometry and producer control
  gate; platform feedback booleans alone cannot establish it.
- `live_validated` remains false. No typed live acceptance record is supplied
  to this API; a generic `live_validation=true` cannot invent acceptance.

Special families retain their route enum and can reach `contract_ready`, but
never `solver_ready`, `control_ready` or `live_validated`. The reason explicitly
ends in `contract_ready_solver_not_implemented`. Likewise non-ground ballistic
platform contracts do not manufacture a missing production adapter.

The dispatcher currently has no production caller. Existing T55 prediction,
control and output paths are unchanged. It remains a diagnostic boundary and
cannot authorize input.

## Validation

The regression suite replaces the old 14 assertions with meaningful rejection
and positive cases: all 12 components of the weapon key in classifier/platform/
special records; missing bindings; zero/future/expired/overlong/skewed leases;
a valid independently timed lease intersection; snapshot field absence,
nonfinite physics and inconsistent launch tuples; live/native conversion
disagreement; the full supported control-family/platform matrix; each special
family's required source facts and nonimplementation status; and invalid,
expired or cross-key native control feedback. All fixtures are invented
address-remapped offline identities.

The final review additionally requires a known radians convention, finite
values in every native-chain/owner transform and roll, and the selected
key/muzzle/geometry's shared producer pose timestamp. Independent platform,
classifier and special observation timestamps remain independently leased.

The root agent built the final product and `wt_weapon_dispatch_tests` MSVC
Release targets in the existing configured build: **374 checks passed**. The five focused
suites (weapon capability, aim context, launch observation, gun selection and
weapon dispatch) all passed in 0.07 seconds. `git diff --check` passed.

A first independent MSVC configure in
`D:\CodexWork\wt-dispatch-review-msvc` stopped because `zstd.h` was not
configured; it did not compile or run tests and was superseded by the existing
configured build above. No live acceptance is claimed by offline checks.

## Remaining boundaries

There is still no admitted production payload/control-family mapper, special
physics/control implementation, typed live acceptance record, airframe/body
adapter, or complete multi-muzzle firing adapter in this dispatch increment.
The upstream platform/special structures remain source-fact contracts; neither
their names nor a `true` flag establish that an algorithm was run. Further
source admission and live verification remain separate work.

The new platform/special key bindings retain independent source times; they
have no independent capture-sequence or selection-transition counter. A
same-key leave-and-return inside the admitted 20 ms window cannot be
distinguished without a producer-observed transition identity. The
`LaunchSource` itself is checked against the snapshot sequence and epoch.

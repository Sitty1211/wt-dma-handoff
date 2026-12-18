# M3 typed production prediction input

Baseline: `8df22a7`. This increment moves the production prediction stage from
`Frame`/`Selection` reads to `AimContext` source observations. The old public
`predict(Frame, Settings, ...)` entry still performs selection and constructs the
context. Native request resolution, controllers, KMBox, acquisition ownership and
device gates remain outside the typed mathematical kernel.

`detail::solve_prediction` now accepts only `Plan`, `AimContext`, `Settings`, an
explicit time and optional `PredictionMemory`. It consumes the current owner,
target, camera, selected identity/muzzle, projectile, inherited velocity,
environment and admitted launch tuple. It checks identities and each consumed
source lease independently; readiness summary booleans do not substitute for
those checks. Actual-barrel legacy and desired-barrel pixel contexts remain
distinct. Unknown feedback source values are rejected by the Frame adapter, and
an unknown prediction-direction value is rejected by the kernel.

WE source/general composition, selected-only muzzle count, model values, history
refresh rules, velocity precedence and target-relative path construction retain
their existing order. Missing confirmed target velocity can still use WE's
independent difference history. Weapon class and full muzzle-group support are
not inferred or enabled.

`PredictionMemory::snapshot_valid_until_ns` records the shortest original lease
of the request captured by the existing snapshot gate. A newer frame cannot
extend that retained request. Current confirmed velocity can override a retained
request, and its own lease also bounds the newly solved plan. A same-identity
rewound core producer clock is rejected before advancing history.
The history namespace also includes `WeaponKey.build`; a build change cannot
reuse a request from a prior build even when the other identities are equal.
`snapshot_ns` retains the original WE adapter semantics of the minimum core and
admitted launch stamps. It is not a claim that it is the earliest timestamp of
every consumed field; their complete independent expiry is retained separately
in `snapshot_valid_until_ns`.

The shared synthetic fixture now includes nonzero, invented selected weapon and
muzzle identities. The previous all-zero identities did not satisfy the typed
source contract; accepting them is intentionally not preserved. Explicit zero
identity rejection remains covered in the new test.

Validation artifacts:

- `tests/typed_prediction_reference.hpp` freezes the `8df22a7` old kernel as a
  test-only reference, with only its namespace and inline linkage changed.
- `typed_prediction_regression` compares 137 valid synthetic inputs through the
  old and new stages, including both backends, paths, owner/target kinds, drag,
  retained history, model changes and difference-velocity fallback. It compares
  stage metadata, producer times, numerical outputs, pixels, every emitted path
  sample and retained request values exactly.
- Separate cases cover missing sources, nonfinite values, malformed/expired
  independent leases, Plan/context mismatch, identity namespace changes,
  direction/source enums and a fresh new frame with an expired retained point.
- The public Frame entry continues to use the original native request gate;
  the new stage itself never marks a native request resolved.

Coordinating-thread validation: the complete MSVC Release build passed, and all
58 CTest regressions passed in 65.53 seconds. The typed prediction regression
passed 137 exact baseline comparisons plus its independent contract cases.
The coordinating thread also checked the frozen reference function body against
`git show 8df22a7:wt-dma/src/assist/prediction.cpp`; it matches exactly apart from
the test namespace/inline linkage. `git diff --check` passed. No new live
control capability or vehicle acceptance is claimed by these results.

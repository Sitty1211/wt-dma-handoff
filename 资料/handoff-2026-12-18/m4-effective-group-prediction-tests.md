# M4 effective group prediction composition tests

2026-12-18. This increment changes only
`tests/selected_launch_source_tests.cpp` and adds this handoff. Production
bundle/context/core/selection/solver changes belong to the root and the
prediction-kernel agent. This test agent did not operate a shared build,
DMA owner, process, input device, configuration or commit.

## Genuine private source fixture

The existing remapped synthetic Memory fixture still runs the actual
selected context, projectile, world and composite source readers. A test
cannot manufacture an `AdmittedLaunchBundle` from public fields. The new
scene adds an ordinary +X projection camera, an army-1 ground owner whose
position matches the sampled physics pose, and a selectable army-2 ground
target with an observed Reference point and velocity. There is no selected
physical muzzle, desired axis, native angle mapping or feedback identity.

Frame/camera timestamps begin 6ms before the real test clock. The next
synthetic Frame advances by 3ms and is asserted to remain in the past.
Each replacement bundle is created through another real private collector
poll. Pure consumer expiry checks do not move acquisition timestamps or
invoke a Memory reader with a future Frame.

## Five directed compositions

1. A genuine group with mixed two-muzzle/default contributions reaches
   `make_weapon_snapshot`, default GunAxis selection, ActualBarrel
   `AimContext` and public `predict`. Typed projectile/environment/velocity
   values retain the source's exact stamps and original bundle expiry.
   Physical WeaponKey, selected muzzle, desired/native feedback and control
   readiness remain absent. The WE compensation has a ballistic solution
   while `Plan.valid` remains false and the group result stays read-only.
   The group is one effective calculation reference; multiple physical
   contributions do not trip the selected-muzzle count restriction.
2. Deliberately present bad residual feedback cannot supply a desired axis.
   Desired/we_pixel prediction is rejected while the genuine group remains
   the actual source. It cannot borrow the residual record's attractive
   axis or physical identity.
3. Replacing a bundle within the same Frame through a second real poll,
   with a changed inherited-velocity source, forces request recapture even
   when its effective key and WE projectile model are unchanged. Observed
   and captured bundle pointers move to the replacement; the old plan is
   no longer current for the Frame.
4. A subsequent Frame with the same effective key and 3ms cadence exercises
   WE's retain path. The current observed bundle advances while the
   captured bundle/request, original snapshot timestamp and expiry remain
   unchanged. The plan cannot renew that retained source at expiry merely
   because the current Frame has another fresh bundle.
5. A genuine ballistic bank entry is changed to another resource identity
   with identical scalar model values. Another real collector poll creates
   the new effective key. Prediction must reset/recapture the previous
   snapshot despite the unchanged numerical model.

The existing 70 source/trajectory checks remain intact. This increment does
not duplicate the full typed-prediction parity fixture or infer a new
algorithm requirement from the old solver name.

## Validation boundary

The root completed the shared MSVC build and reported the extended source
regression passing **143 checks**: the original 70 plus 73 new directed
checks, in **0.03s**. The retained-source expiry case reached the intended
rejection without changing or weakening its expected reason. No production
change was needed to make the five compositions pass.

The root also reported **7/7 focused suites passing**: selected source 143,
typed prediction 3408 with 137 exact old-reference comparisons, context 57,
service 269, legacy 1942, pipeline 132 and ordinary bundle 132, with total
reported test time 23.29s. The product link passed. These shared-build
results were performed by the root; this test agent performed the fixture
and API review and `git diff --check`, and did not rerun the shared binary.
The root did not make a new DMA observation because its last bounded owner
state was 2. No live positive source or device acceptance is claimed.

Successful composition is calculation evidence only. No source family,
screen alignment, physical barrel, native inverse controller, activation,
device send, acceptance recording or complete WE service is established by
these synthetic tests. Retained history is bounded by its original source
lease and originating collector lifetime.

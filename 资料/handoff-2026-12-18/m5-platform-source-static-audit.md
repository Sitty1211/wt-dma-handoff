# M5 platform source static audit

Date: 2026-12-18. This audit covers the current `.15` WT-DMA tree and the
existing WE 0.20/0.21 offline adapters. It does not read a game process, open a
DMA device, send KMBox input, or change a production capability gate. The
working tree already contained unrelated changes in `selection.cpp` and
`assist_pipeline_tests.cpp`; those files were left untouched.

## Current production boundary

The production path is still a single verified ordinary selected weapon and
selected muzzle:

```text
Frame -> select_target -> WeaponSnapshot/AimContext
      -> typed prediction -> WE source/general/projectile arithmetic
      -> WE pixel feedback -> existing Service/KMBox gates
```

`make_weapon_snapshot` admits the selected identity, one selected muzzle, native
actual/desired axes, launch fields, owner velocity and environment only when
the owner, frame, epoch, source, pose and lease checks agree. A native
`muzzle_count` greater than one is rejected. `make_muzzle_set` intentionally
does not turn a native header count into an active group; `WeaponFamilySnapshot`
therefore leaves payload and control family classifications absent in the
current adapter. The Service family report keeps `solver_enabled` and
`input_enabled` false even when a source-only family fixture is complete.

This means the current AIM path is not universal vehicle support. A successful
ground-vehicle run proves only the admitted selected source, the matched WE
pixel profile and the existing output gates for that context.

## Aircraft fixed guns

The pure `we020::firing_source` adapter contains the WE fallback order:

1. an explicit weapon source;
2. a validated airframe basis when `aircraft=true` and no weapon is supplied;
3. the non-aircraft gunsight source for a non-fixed request.

The 156-vector source corpus and host boundary checks cover this arithmetic.
The live WT composition does not provide a body basis to that fallback:
`solve_prediction` sets `source.aircraft` only for native owner kind `0` and
always supplies `source.weapon` from the selected launch. `bind_we_reticle_ray`
supplies only camera, owner position, cursor and viewport. No production
reader currently admits an aircraft forward/up convention or a fixed mount
source. Consequently the airframe fallback is tested offline but dormant in
production; aircraft follow is not a universal capability.

## Helicopters

WE's pure general adapter recognizes the strings for aircraft, helicopter and
UAV in its offline `airborne_type` helper. The WT `AimContext` has no admitted
helicopter control classification, and the production aircraft flag is the
single native-kind-0 branch described above. There is no source binding that
distinguishes a fixed helicopter weapon from a movable turret, links a turret
to its parent body, or supplies paired turret feedback. A generic ordinary
selected matrix can be observed if all existing guards happen to pass, but
that is not evidence of helicopter control semantics.

## Naval gun groups

`we020::NavalSequence` is a complete pure/offline composition boundary for
candidate membership, geometry, velocity history, selection, reference-plane
and dispatch behavior. It requires its own source and geometry timestamps and
its model-class admission. The native corpus currently covers 516 vectors
across five operations.

No production `Frame` adapter calls `NavalSequence`. The current family
snapshot has no admitted naval `ControlFamily`, group/member clock, tower or
muzzle population, common aim command, firing sector, or WT-to-WE model-class
mapping. The selected-only AIM path therefore cannot claim ship-group
prediction or control. Existing naval entity/geometry rendering is separate
from this missing weapon-control source.

## Multi-muzzle and family mapping

The production prediction request explicitly uses `expected_muzzles=1` and
passes the one verified selected muzzle as the WE source. Guarded inventory
metadata can describe bounded members, but it does not establish the active
member, a common-control group or a complete physical muzzle set. Likewise,
`WeaponClass`, `PayloadFamily`, `ControlFamily` and WE `model_class` remain
optional source facts; no current WT mapper fills them from entity kind,
timer, calibre or native drag mode.

## Verification performed

The existing offline regressions were run from the Release build directory:

```text
ctest --test-dir D:\\CodexWork\\wt-replay-missile-warning-msvc -C Release \\
  -R '^(aim_context|weapon_capability|we_source|we_source_binding|we_naval)_regression$' \\
  --output-on-failure

5/5 passed in 0.35 s:
  weapon_capability, aim_context, we_source_binding, we_naval, we_source
```

These tests establish source arithmetic, identity/lease rejection, selected
only family semantics, 156 WE source vectors, 516 WE naval vectors and host
boundary behavior. They do not establish live aircraft, helicopter or naval
control acceptance.

## Next M5 integration order

1. Capture one read-only aircraft, helicopter and ship context with input
   disabled and record which existing ordinary source guard admits or rejects
   it. Do not broaden the ordinary Unit/vtable branch to force a sample.
2. Add independently timed body-basis, fixed-mount/turret and naval
   group/member snapshots. Keep weapon identity, payload family, control
   family and complete muzzle evidence separate.
3. Map only independently verified WT fields to the WE source/model classes;
   preserve missing optionals when no mapping is proven.
4. Add pure source/selection tests before any control integration, then require
   platform-specific direction, release and uncertain-write acceptance before
   enabling follow.

No M5 production capability is enabled by this audit.

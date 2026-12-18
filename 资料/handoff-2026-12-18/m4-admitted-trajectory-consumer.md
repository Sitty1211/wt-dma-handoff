# Independent group launch: actual trajectory consumer

This increment connects an acquisition-admitted independent standard-shell
bundle to the existing actual-trajectory calculation. It does not connect a
group reference to selected-gun AIM feedback or device movement.

## Calculation and publication

`Frame` can retain `shared_ptr<const AdmittedLaunchBundle>`. In the existing
explicit Observe/Group diagnostic turn, Session enriches the same original
Frame only after the private pipeline composer returns a current bundle.
There is still one DMA owner, one original absolute optional budget and no
new input activation. The normal default Live startup does not enable this
diagnostic collection.

`observe_actual_launch` first preserves the existing valid selected source.
Otherwise it accepts one whole current immutable bundle. It copies the
group's origin, actual direction, actual speed, inherited velocity and native
environment without filling any missing field from the selected branch.
The reduced group reference has no fabricated `GunFollowIdentity`, selected
physical muzzle, desired sight axis or native-control feedback.

`actual_launch` and `actual_shot` consume that result through the existing
native flight integrator. ShotPreview retains its real owner, original expiry
and bundle identity. The scene-discovery path likewise uses the admitted
launch's owner instead of unconditionally requiring selected gun feedback.
The unchanged native environment conversion now resides in `wt_aim_math`,
so the transport composer and assist consumers use the same arithmetic
without a transport-to-assist dependency or duplicated formula.

## Identity, collision and cache boundaries

`actual_shot` no longer unconditionally dereferences `Frame::gun_feedback`.
Only the selected branch can use the existing selected-weapon collision
binding. A group reference with that binding reports unknown collision /
identity mismatch; it does not inherit a contact or whole-scene-clear result.
The separate partial geometric estimator excludes the real owner and keeps
its existing estimate semantics.

Service's trajectory cache includes the immutable bundle pointer, so a
base Frame followed by an enriched Frame with the same sequence/epoch still
recomputes the trajectory. Service and marker publication check the original
source expiry. No cache copy renews a sample.

The existing AimContext, target prediction, native inverse and movement
preflight still explicitly consume their selected source. The new actual
trajectory branch does not substitute an actual group axis for desired
feedback or claim that all M4/M5 sources and control adapters are complete.
PredictionMemory and WE retained prediction identities need a separate
effective-source migration before predictive group follow can be enabled.

## Validation scope

The shared Release product links. Affected source/consumer suites pass:
owner/scene 626, combined pipeline-to-flight 132, projectile 514, world 29,
AimContext 57, Service session 48, scene launch 28 and impact estimate 42.
Only the changed pipeline suite was repeated after its fixture corrections;
the seven already-passing neighboring suites were not repeated. Fixtures
include no gun feedback, no fabricated physical identity, selected-collision
nonreuse, original expiry, namespace changes and acquisition lifetime.

A new single-owner 20.115-second Observe run recorded 451 valid / 4 invalid
frames, zero reconnects/render errors/input and the `.15` binding. Its guarded
partial mask was `selected_18000` / `0x18000`; the ordinary group source stayed
rejected and no live bundle was admitted. The actual selected-getter branch
must therefore be restored independently next. Address-remapped fixtures
remain synthetic; passing bundle-to-flight checks are not dynamic live source,
screen alignment or hit acceptance. The full M0–M7 goal remains active.

# M4 independent standard-shell production consumption: next increment

2026-12-18. Read-only implementation plan against the current working tree.
`AGENTS.md` was read: newly mapped fields must be validated through the
existing DMA connection before enabling functionality. This plan does not
enable a source or operate a device. It covers standard-shell calculation
from one coherent producer evaluation; it does not classify or enable special
weapons. Existing unrelated edits are preserved.

## Concrete result

The next increment should make a successfully admitted independent projectile
and effective world group reference produce a real trajectory and WE
compensation result through the existing production calculation path. Merely
adding their JSON to `launch_group_source` does not do that.

Use a distinct source kind, for example
`LaunchReferenceKind::NativeGroupReference`, alongside the existing
`SelectedPhysicalMuzzle`. The native group reference is the audited
sample-weighted local group result transformed by the observed physics-owner
pose. It is a valid calculation reference when its source contract passes;
it does not need an invented single active gun, unique muzzle identity, or
proof that a past cache producer ran. It must not be stored as a forged
`GunFollowIdentity`, `selected_muzzle`, or `NativeSelectedMatrices` feedback.

## One immutable Frame payload

Add an optional immutable `Frame` payload holding an admitted independent
standard-shell bundle, rather than overwriting the old `Frame::launch` and
`gun_feedback` fields piecemeal. A transport-owned observation/header can be
forward-declared in `types.hpp` to avoid pulling Memory readers into core types.
Keep the complete typed children available behind this payload.

The acquisition owner constructs it from the exact same sealed member and
schedule observations consumed by both new readers. The projectile reader's
stable header already provides:

- original owner, Frame sequence/epoch/generation/build/start/finish/lease;
- the selected representative member/resource/order value, group and slot;
- real muzzle speed and observed speed branch, mass, caliber, drag mode,
  drag multiplier and ordinary 96 Hz policy;
- independently guarded environment flags/live values and inherited velocity
  with their original sample times;
- a private proof sealed to the member/schedule/common parent.

The world reader is expected to provide the complete native local group
result and world transform, normalized effective axis/origin, physics
identity and original pose sample evidence, plus a private proof of the same
source relationship. It supplies an actual effective reference, not desired
sight pairing. It does not itself provide environment or inherited velocity.

A dedicated bundle constructor inside the acquisition component must verify
these exact private source relationships; public field equality or matching
representative floats are insufficient. If both readers keep their parents
only in opaque proofs, add a narrowly scoped composer/friend or an
opaque-compatible pairing operation. Do not reconstruct a source from JSON.

Require identical owner, Frame identity, build and telemetry generation,
same sealed producer/member/schedule identities, same representative
member/resource/group/slot and the supported standard-shell branch. World
and inherited velocity must name the same observed physics owner. Unknown
or special-bank speed policy is not an ordinary-shell classifier merely
because it yields the audited 300 native default.

Retain the complete accessed-group inventory, all member/group/slot/backlink
facts, full actual-group explicit/default muzzle inventory, exclusions,
unsupported-mechanism reason, sample contributions and order. A header count
is not a pose inventory; a selected representative is not the full list.
Do not relabel accessed-group coverage as `complete_firing_group_verified`
unless that separate semantic proof exists.

## Coherent observation window and leases

The composer must arrange its proof brackets so projectile fields and
world/pose payloads have a real common historical evaluation interval. Two
independently sealed polls that merely share a Frame or parent can otherwise
sample disjoint parameter/pose states. For example, capture projectile first,
capture world second, then revalidate the original projectile dependencies
and schedule after world; retain the actual overlapping world/payload bracket.
Use the readers' shared same-Memory proofs and do not renew either child's
timestamps.

Retain the original Frame lease (at most 100 ms), intersect every child/source
expiry, and preserve individual projectile, environment, inherited velocity,
local pose, owner pose and clock timestamps. Apply the existing 20 ms source
skew admission to dynamic launch inputs; do not require independent source
timestamps to be equal. A missing or empty common bracket is unavailable.

Time selection uses the original float interval and double clock snapshot
with the shared native quantization. The full signed ordinal must remain
the same over the evaluation bracket, even if modulo selects the same index.
First-entry bypass does not consume an unnecessary clock. Later state changes
do not rewrite a past coherent observation. At a real send boundary, current
fresh-source comparison is a separate gate.

Run all optional reads through the unique acquisition Memory under the one
absolute optional-turn deadline; no extra 3/8 ms budget per new child.
A timeout/unknown/code rejection withdraws the bundle but does not mutate
the ordinary previously published source or extend an old lease.

## Adapt once, then use the existing calculations

A minimal implementation sequence is:

1. Extend `LaunchSource` with explicit reference kind and an effective launch
   identity/key; add original expiry, generation/build and complete source
   provenance. Keep selected-gun identity optional for its original branch.
   The effective key covers owner/control/physics, producer membership and
   selected representative/resource/model semantics. Observation identity
   additionally includes the original schedule/ordinal, pose and sample
   tuple. Do not hash a group into a fake physical `weapon` address.
2. Add `observe_launch` (or equivalent) to dispatch between the admitted new
   bundle and the existing `observe_selected_launch`. Give source choice an
   explicit deterministic policy. If an independently expected group source
   is incomplete, do not silently fill its projectile or pose from the old
   cache branch; a fully independent original selected branch may still
   report its own distinct validity.
3. In `make_weapon_snapshot`, adapt the admitted launch bundle before the
   early `!gun_feedback` return. Populate effective reference, projectile,
   inherited velocity, live/native environment and source readiness from it.
   Continue building `key`, `selected_muzzle`, native actual/desired angles
   and `native_geometry` only from their original selected-feedback branch.
4. In `make_aim_context`, split ballistic source readiness from
   selected-control readiness. Currently `!weapon.key` and
   `!selected_muzzle` return before predictive sources can be admitted.
   Preserve the current target/owner/camera/point/velocity checks, but let
   the typed group calculation reference satisfy its own predictive branch.
   Direct/native control still has its own selected source requirements.
5. In `solve_prediction`, factor the shared calculation-input validation
   from the selected-only identity/muzzle checks. The group branch validates
   its effective key/proofs/reference/model tuple and passes actual world
   origin, normalized direction, true muzzle speed, mass/caliber/drag and
   inherited velocity to the existing WE request/general-solution path.
   Do not add a new intercept algorithm. Expose
   `prediction_direction_source=native_actual_group_reference`.
6. Route `actual_launch` and `actual_shot` through that same admitted source.
   The latter currently unconditionally dereferences `f.gun_feedback`
   after launch succeeds; replace that dependency with source-owned
   identity. It can already call `sample_native_flight` with the effective
   reference/environment. Emit the resulting trajectory/compensation with
   honest source-kind labels rather than `actual_barrel`.
7. Update Service's actual consumers, not just `context_summary`:
   `refresh_plan` currently invalidates only on
   `f.launch.sampled_ns`/`gun_feedback` stamp. Include effective observation
   identity/sample and reference kind, including same-Frame optional
   republications. Extend `PredictionMemory` identity/reset and
   SnapshotHistory binding beyond `GunFollowIdentity`; owner, source kind,
   representative/resource/model/schedule transitions must not retain an
   old request/model. Retain normal target velocity and WE history rules
   where the current full source identity permits them.

The native group reduction has already combined all admitted muzzle/default
samples with native order and weighting. Feed its one effective reference as
one *calculation reference* to WE. The existing
`general_solution.expected_muzzles=1` must not be reported as physical
one-muzzle inventory, and the full physical inventory count must not be
passed as a divisor that averages this already reduced reference again.
A later explicit per-muzzle WE path would require actual complete per-muzzle
world observations and its own model/source contract.

`resource_order_value` remains resource +8 (caliber-related ordering input),
used by native insertion, predecessor 5% suppression and one-sided group
comparison. It is never the request's physical muzzle speed. Unknown weapon
class/WE model class remain unavailable; support only the independently
verified ordinary-shell native model/branch. Do not infer special families
from Unit kind, native drag mode or a present special bank.

## Keep selected-only and output gates where they belong

The following checks remain mandatory on the existing selected/native
control branch: real selected source identity, selected muzzle membership,
native actual/desired radians convention, same-chain/owner transform,
desired recomposition, motor semantics and inverse validity, measured
radians/count mapping, device generation and view. A group average supplies
none of these by itself. Do not delete `muzzle_count<=1` globally.

For the group *calculation* branch, replace that particular selected-muzzle
requirement with the complete supported group-reference contract. The absence
of a unique active physical gun is not a reason to block the native group
calculation forever. Source-ready and solver-ready can be true while native
control remains unavailable. Preserve `Plan::solution_valid` and
`ballistic_valid` for the real result, and keep `Plan::valid=false` until a
supported control request is separately resolved.

WE pixel prediction currently explicitly chooses
`PredictionDirection::DesiredBarrel`, requires
`selected_desired_barrel` in `WeFeedbackBuilder`, and deliberately avoids
feeding actual turret lag back into the controller. The new world reader
provides actual group reference only. Let that actual reference produce the
read-only ballistic result independently of output mode; do not fabricate a
desired group axis, relabel it as sight feedback, or silently regress the
known lag correction. For subsequent group-follow enablement, admit a real
desired/sight source and bind the calibrated UI context to this effective
group/model source. Pixel context, pending proposal/response and model keys
must include source kind and effective semantics. This is a distinct
production control binding, not an excuse to leave calculation unconsumed.

Native collision `Bindings.weapon`, `ShotPreview.weapon` and several impact
queries currently use `GunFollowIdentity`. Keep their selected branch
unchanged. For group paths, carry the effective source key and exact
trajectory binding into native collision before accepting its results;
otherwise keep collision Unknown while still rendering the computed
trajectory. Never reuse a selected-gun collision proof merely because the
trajectory is nearby. Owner exclusion in the geometric estimator can use
the bundle's real owner EntityKey without fabricating a weapon.

Before any eventual group-path device send, retain all current connection,
authorization, physical monitor/hold/release, master, revision, target,
camera/reticle, profile, confirmation/no-resend and proposal-expiry checks.
The planned and latest native source must additionally match full
effective source kind/owner/epoch/generation/build, membership/representative/
resource/model/control context and supported firing-reference semantics;
require current original leases and fresh selected schedule state. This
comparison is source-aware and never restores an uncertain/duplicate write.
Current `pixel_preflight` and `Service::current` compare
`gun_feedback->sample.identity`; do not bypass them by inventing that
identity. Add the distinct group branch only after its source/control
contract is independently validated. No DMA reads move into Service.

## Focused acceptance

Use synthetic address-remapped evidence to prove that no old
`LaunchReport`, cache pointer, `gun_feedback`, selected muzzle or fake
GunFollowIdentity is required for a fully admitted group trajectory/actual
compensation result. Compare selected-path outputs unchanged. Verify:

- exact private parent/member/schedule/representative pairing, original Frame
  owner/epoch/generation/build and physics-owner consistency;
- multi-group feed order, excluded/unknown members, complete actual-group
  explicit/default muzzle inventory, native weighting and unsupported sources;
- true speed versus resource order value, standard-model classification,
  environment flags/globals and independently timed inherited velocity;
- common historical bracket, source skew/lease intersection, ordinal crossing,
  time/parameter/resource/owner changes and same-Frame bundle invalidation;
- actual group trajectory and target compensation reach production consumers,
  while unbound desired/native-control/collision capabilities remain unavailable;
- latest-source switch, input release, awaiting confirmation, rejected,
  expired, duplicate and uncertain proposal handling on any later control branch.

Before enabling newly mapped live fields, perform bounded same-owner
Observe validation under the repository rule. The evidence must establish
the real game build and source pairings; mere successful reads do not prove
world/screen alignment or a live control response. Keep source admission,
read-only calculation, control readiness and actual acceptance separate.

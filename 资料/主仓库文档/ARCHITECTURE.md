# AIM architecture: current and target

## Current graph

`app/session.cpp` owns acquisition cadence and the single DMA owner. `transport` readers fill `Frame`. `assist::Service` owns the control thread, target latch, backend instances, device connection and output confirmation. `selection.cpp` selects a target and target point. The Frame entry constructs `AimContext`; prediction, direct-preview and native-inverse calculation kernels consume only that typed context. Prediction calls WE source/history/general/projectile functions; direct preview computes the present camera ray. Native inverse separately consumes the selected identity, original angle/pose times, raw measured axis and native transform factors in `WeaponSnapshot::native_geometry`, using the muzzle origin for a direct request. The compatibility Frame adapter retains its existing activation check and selected Plan; it does not rank another target. None of these calculations authorizes device input. `render` and `menu` consume the same status but should not decide source eligibility.

The current service is a migration boundary. It coordinates two control backends, physical state handling, prediction and output dispatch. `PixelSetup` owns pixel preparation bookkeeping and local profile restoration/persistence; `WePixelRuntime` remains the pure calculation/response state machine. `LegacyAngleBackend` now owns native-angle measured profiles, active mapping, `TrackingController` and six-pulse calibration state. It consumes explicit observations and clocks and returns typed proposals/response records; it has no device, clock reads, JSON, thread, locks or file IO. Only the caller's explicit correlated acknowledgement advances a calibration proposal to response waiting. `DeviceSession` owns the lazy transport, connection/monitor setup, successful generation/profile key, physical observation IO and single actual movement dispatch. Service supplies final polling/preflight policy and a backend-specific final lease check, then consumes the attempted result for confirmation and trace recording. Uncertain delivery locks the session until explicit successful reconnect; no proposal queue or replay exists in this component.

`pixel_preflight` checks borrowed immutable send observations without a clock, lock, file or device access. Service supplies freshly polled physical state and its synchronized latest frame, and still rechecks expiry at the actual dispatch boundary. Production parameter entry points are separated: `PixelControlSettings` supplies native-pixel/count percentages and caps, while `AngleControlSettings` supplies common selection policy and angle/count limits. Canonical `Settings::pixel` and `Settings::legacy_angle` now have independent caps and persistence in versioned `aim_v2.control`. When absent, the old shared cap migrates to both; a present new object is authoritative and omitted fields retain independent defaults. Inactive tuning does not invalidate the active backend. Remaining non-control configuration and a common backend proposal/host protocol still need further separation; new vehicle branches must not be added directly to Service.

`ControlProposal` is now the common accounting boundary for legacy and pixel
backend proposals. It copies backend/kind, connection generation, source tags,
action and a bounded host lease into the trace without owning confirmation,
target state or permission. Each backend keeps its native proposal/confirmation
and its own final preflight; the common record cannot renew a lease or authorize
`DeviceSession::dispatch_once`.

Automatic preparation has three independent preferences: connection, saved-profile restoration and calibration. Only calibration may request measurement pulses; restore failures are read-only outcomes. Changing preparation preferences revokes an active automatic measurement and suspends automatic work, retaining response/uncertain ledgers. Re-enabling calibration explicitly may start a new bounded attempt. Preparation preferences do not change tracking units or cancel a manual calibration. Read-only/replay/headless entry points clear all three preferences.

Pixel model storage is a local atomic repository of at most eight strict v1 models. It reads legacy single-profile files and migrates on successful save. Context matching retains its existing build/device/control/feedback/view/viewport/scale policy. Approximate scale matching is not transitive: saving replaces direct matches only, and both disk loading and runtime tracking reject multiple matches. Session-local profile IDs are not repository keys. Invalid repositories are preserved rather than overwritten. No connection, master state, held intent or pending command is stored.

Target points use `AimPointObserver` for Frame membership and independent source observation, followed by pure `resolve_aim_point` for policy and lease checks. Model envelope and validation math live in `wt_model_geometry`; rendering and AIM consume that pure library, with no `wt_assist -> wt_render` link. Session accepts a bounded `AimGeometryRequest` from AIM policy separately from display mesh admission and schedules both on the same reader. Reader budget/identity/pose guards remain authoritative; a request does not imply availability or collision evidence.

## Target graph

```text
acquisition -> immutable observed frame
             -> weapon snapshot + capability report
             -> target context / point provider
             -> weapon-family solver
             -> vehicle-control adapter
             -> device backend + write confirmation
             -> status / presentation
```

The acquisition layer remains the only owner of DMA reads. An observed value keeps its producer timestamp, epoch, generation, identity and expiry. A later renderer or status pass never renews it.

`OwnerBodyPoseSnapshot` retains the already guarded original-local physics pose independently of launch/ammunition validity. It is a native TMatrix observation, not a verified airframe axis or control source. `LaunchScheduleReader` is an explicit `.15` read-only diagnostic on the same acquisition Memory: it verifies its own code anchors and samples only after ordinary publication, within the remaining optional budget. Its interval/clock/cache observations do not select a gun or prove producer freshness; they stay outside prediction and device capability.

The schedule diagnostic now also checks the complete `.15` first-entry predicate and its independently hashed mode table. Gate dependencies retain native byte/word/dword widths and join the final same-poll guard. It reports whether first-entry or time selection would be required; it cannot publish an ordinal without the actual filtered producer list. Pure `launch_group` math is separate from this source observer: ordinary local group samples, contributed-muzzle reduction, order-dependent candidate insertion and float-clock selection consume explicitly supplied inputs. This computation has no DMA or control authority and is not a substitute for the missing admitted member/resource/muzzle sources. The initial participant reader was rejected before integration after review found unresolved owner/manager, visual-predicate and descriptor/resource semantics; no partial source is shipped as a complete member binding.

`LaunchProducerSourceReader` now composes the bounded source components on
one borrowed Memory wrapper and the original absolute optional deadline:

```text
Frame -> producer accessed groups -> complete member eligibility/resources
      -> native ordered insertion/dedup + typed first/time schedule
      -> representative resource -> its actual group's local muzzle reduction
```

Scene bytes are observed separately from native cache-update execution. A
nonzero hangar/loading byte no longer prevents independent actor/registry/
manager/group verification. Both raw bytes, their conservative scene tag and
the always-false native cache eligibility field remain sealed and guarded;
neither zero nor nonzero establishes combat or input permission.

The producer-group proof binds candidate/local Unit identity and the actual
single/pair/triple/empty branch independently of a launch cache. Member facts
retain their source kind, original parent proof and real group index, with
unknown eligibility distinct from exclusion. No selected-group inventory or
launch timestamp is manufactured. The pose reader rechecks the entire member
proof before and after its own payload guard, but reduces only the chosen
representative's actual group. The typed schedule and selection share exact
float-clock/signed32 quantization; a changed modulo-equivalent ordinal still
withdraws the result. A final schedule check covers the pose bracket.

The result states the past evaluation bracket and original Frame lease.
It does not freeze game state at report completion or supply native execution,
world/physical muzzle, projectile solution or device permission. Finite native
numeric output and usable local basis remain separate. A complete empty pool
does not consume scheduling or invent a representative. The old ordinary
selected-group reader API remains available to existing consumers. Session
only schedules the component; pure `launch_diagnostics` formats its bounded
address-free JSON and owns no I/O, clock, context, lease or permission.

Two optional same-owner readers now extend this diagnostic pipeline.
`LaunchProjectileReader` independently observes mass/caliber/drag, actual
descriptor speed times the guarded owner scale (or the explicit native-300
branch), environment and inherited physics velocity. `LaunchWorldSourceReader`
brackets physics pose around an internal actual-group pose read, composes the
world matrix and reconstructs quaternion-derived +X forward. Each seals its
typed result to exact private parents and the original lease. Both share the
pipeline's absolute optional deadline; an overrun withdraws new extension
availability without rewriting an accepted past core bracket. Their separate
proofs can now be privately composed into an immutable `AdmittedLaunchBundle`
only after projectile revalidation covers the world/local-pose payload bracket.
It retains exact private parents, effective group identity, original dynamic
times and expiry. Core reads retain their 96-batch cap; the six-reader
extension plus final overlap guard has a 128-batch aggregate cap under the
same absolute 8 ms / 4096-request / 65536-byte limits. Shared strict-FP
`native_group_world` now reconstructs the audited world composition,
determinant comparison, candidate residual sum trees and float normalization;
compiled/native bit parity remains unverified. The existing explicit
Observe/Group turn can publish a same-Frame bundle for actual-trajectory
calculation. `observe_actual_launch` preserves a valid selected source first,
otherwise consumes the complete current bundle. It does not borrow selected
collision proof or fabricate a physical muzzle. Service includes bundle
identity in its same-Frame trajectory cache. WeaponSnapshot and ActualBarrel
target prediction also admit the complete bundle as a read-only effective
reference; desired-barrel/pixel and device control retain the physical
selected-feedback contract. See
[production integration sequence](../../handoff/2026-12-18/m4-independent-launch-production-next.md).

`WeaponSnapshot` describes the admitted selected weapon/muzzle, actual and desired axes, inherited platform velocity and projectile fields, each with its own source time. Group membership, payload/control classification and missing platform fields remain explicit extension points. `AimContext` contains the owner, target identity and point, camera/reticle and their observation times.

The independent non8001/full18000 path has a distinct selected-context,
projectile and actual-group world proof chain. It follows the supported native
getter branch without a LaunchReport/cache prerequisite, keeps descriptor
ordinal early-special exclusion separate from element-zero resource/speed,
and retains explicit native cached-preview 48 Hz model domain. Its world
reader applies e95f80 group gates directly, without the ordinary temporary
candidate filter or a fabricated schedule/inventory stamp. All three share
Session's same-owner optional wrapper and original absolute deadline.
`SelectedLaunchSourceReader` now composes their exact sealed joint proof
without another redundant read, retaining world local-payload/guard times and
dynamic skew. Its private NativeSelectedGroupReference bundle uses the shared
actual-trajectory consumer, explicitly in NativeCachedPreview 48 Hz domain.
It never creates selected feedback, activation or movement permission.

`SelectedBodySource` retains the exact private selected-context proof and
collector lifetime independently of projectile/world success. Extraction
copies the original-local physics pose, original sample/guard times and Frame
lease on the collector's private Memory without any extra read. A pure current
check validates that original proof against its carrier Frame. The existing
Observe/Group branch can publish it as `Frame::selected_body_source`, separate
from the cache-derived owner pose and admitted launch. Its native basis has
no verified airframe, mount or control meaning and is not fed to WE fallback.

WeaponSnapshot now adapts either complete source branch. An effective group
retains its private bundle, physical parameters and original times; no
WeaponKey, selected_muzzle, desired axis or paired native radians are made.
AimContext admits its actual-direction calculation independently of physical
feedback. The prediction kernel verifies typed values against the immutable
bundle and retains the existing WE model limits. Group solutions are read-only.
PredictionMemory separates full effective-key changes from observation-pointer
revisions and captured-snapshot evidence. Same-Frame enrichment forces refresh;
normal cross-Frame retention keeps its original bundle/expiry. Service planning
includes the current bundle pointer, while plan_current requires it to match
the latest Frame. The selected control path and output preflight remain separate.

`AimSolution` distinguishes a direct reference ray from target-relative simulated compensation. It keeps simulated plane crossing and target position at that time separate. Neither a compensation point nor a trajectory tail is a world impact; collision evidence needs an independent result. `native_request_resolved` is not device permission.

WE pure functions remain a reference/solver library. A small host adapter is the only place that maps verified WT fields into WE inputs. An unavailable or semantically unresolved field stays unavailable; it is never replaced by zero, a neighboring version offset or a guessed model class.

Vehicle-control adapters are separate from projectile solvers. A tank turret, fixed aircraft gun, helicopter turret and ship gun group can use related math while requiring different feedback axes and control gates. KMBox remains a device backend with one-write confirmation and no retry after uncertain delivery.

`PixelTrackingComponent` owns the pixel backend's calibration owner pose,
parked checks and preparation/arming transitions. `pixel_connection` copies
explicit host facts with their original monitor time. `PixelSetup` retains
profile IO, `WePixelRuntime` retains proposals/ACK/uncertain state, and Service
retains the hold/target latch, final latest-frame preflight and unique device
dispatch. Setup IO cannot renew the separately checked pose lease.

The missile Collector publishes its own batch/row counters with each Batch.
Cached relation gauges and withdrawal/expiry events are separate from newly
accepted rows; rendering cannot increase them. Counts describe actual
Collector calls, not skipped acquisition turns. Readonly indicators keep
native scan coverage separate from complete local-target threat counts.
Unknown/conflicted target evidence never becomes an all-clear or a warning.

The migration order is:

1. Publish the capability and diagnostic report from the current service.
2. Introduce the typed weapon/context/solution adapters around the existing T-55 path and compare outputs byte-for-byte or numerically against the current path.
3. Move the WE pixel controller behind the new control interface; keep the legacy angle backend behind an explicit compatibility adapter.
4. Add weapon-family adapters and real source bindings one family at a time.
5. Remove a legacy path only after its replacement has the same safety gates, regression coverage and a live acceptance record.

The first rewrite candidate is any WE or host segment that cannot state its input units, source timestamp, identity guard and output meaning. Rewriting is selective: a bad source adapter or controller stage is replaced without discarding the transport, target-latch and confirmation behavior that already works.

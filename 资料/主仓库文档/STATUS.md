# Current WT-DMA status

Date: 2026-12-18. The active goal is the entire **M0–M7** task book. Interface
migration, synthetic tests and one vehicle do not complete it. See the
[milestone ledger](plans/2026-12-18-project-reorganization.md),
[support matrix](SUPPORT.md) and [product entry](LAUNCH.md).

## Current product and production support

M7 documentation cleanup now marks the R-series README entries as historical
references and points current users to the unified `.15` launch/status/support
docs. Version-specific R8/R13/R71 scripts remain installed as compatibility
material; no runtime or device code was removed. See
[M7 cleanup audit](../../handoff/2026-12-18/m7-cleanup-next.md).

- Game binding: independent x64 `aces-2.63.0.15` (`649fff5`), with core,
  launch, selected-gun, reticle, activation and Rocket bindings.
- One DMA acquisition owner. Production AIM still uses the admitted selected
  weapon/reticle path and WE pixels with KMBox. T-55AM-1 sources and confirmed
  movement were observed; all-vehicle response and hit acceptance remain open.
- Latest verified clean package: `wt-product-20261218-139433e`, source
  `139433e18768e6c9626405a334ca32e916d8c383`. Embedded identity, unified
  Group CheckOnly and manifest checks pass. ZIP SHA256:
  `71104c2a3f8e403ed2284ffc81d4b984b73ff3b2101b74e64e9c642cd8b23d65`.
  It defaults to Observe; no private settings, runtime DLLs or raw evidence
  enter the package. Newer working changes are identified separately below.
- Product, reference CLI and historical install components have separate
  build/staging boundaries. Packaging remains a public whitelist with a
  source identity and file hashes. Package checks are not full M0/M7 release
  acceptance. See [build boundaries](../../handoff/2026-12-18/m0-m7-build-boundaries.md)
  and [install components](../../handoff/2026-12-18/m7-install-components.md).

The latest M3/M6 increment builds the Release product and passes seven
affected suites (7/7, 41.54 seconds). `PixelTrackingComponent` now owns pixel
preparation/arming and calibration owner-pose state; Service keeps the hold,
target, final preflight and single-send/confirmation boundary. Its 55 directed
synthetic checks pass alongside the existing 175 runtime, 269 Service and
1942 legacy checks. No speed gains or new live response are claimed. See
[component boundary](../../handoff/2026-12-18/m3-pixel-tracking-component.md).

The production missile Batch now carries Collector-owned per-call and
cumulative acquisition counters, separate cache/relationship gauges and
withdrawal/expiry events. Redraw and cached partial rows do not become new
samples. Scan coverage and complete local-target counts are separate; a
partial empty scan or conflicted source remains unknown. Collector, native
reader and display regressions pass. Alerts still require a verified unique
native target equal to the current local identity. This does not close M6
live target/transfer/unlock acceptance. See
[coverage diagnostics](../../handoff/2026-12-18/m6-warning-coverage-diagnostics.md).

M5's next source audit identifies reusable selected-context and ordinary-world
private physics proofs, including their distinct owner/time/Memory contracts.
The old cache owner's failure need not imply missing body physics, but no
airframe/mount/common-control capability follows from this audit. See
[next adapter](../../handoff/2026-12-18/m5-next-live-adapter.md).

The selected-context native body observation is now implemented: its private
parent proof, collector lifetime and original Frame lease are retained without
additional DMA reads. The existing Observe/Group branch publishes it separately
from launch and the cache-derived owner pose, even if later projectile/world
fields are missing. No airframe axis, mounting or control meaning is enabled.
The selected-source regression passes 190 checks with unchanged peak IO
(44 batches / 532 requests / 9660 bytes). The 38-check AimSolution suite also
passes; group solutions now retain their independent source-lifetime gate.
Both suites pass (0.07 seconds), and the Release product links. Dynamic body
and aircraft/heli/naval acceptance remain pending. See
[body observation](../../handoff/2026-12-18/m5-selected-body-observation.md).

Read-only M1 review found two existing cadence constraints: an ACK-completion
plus report-period dispatch floor, and Session's 100 ms cooldown after slow
non-collision optional work. Neither is established as the current live root
cause. No speed/lease/ACK policy was changed; a qualified follow window with
the saved matching model remains the next response evidence. See
[cadence review](../../handoff/2026-12-18/m1-follow-cadence-review.md).

## Current M4 source increment

The renewed goal's read-only BTR-82AT window recorded 1969 valid / 4 invalid
frames in 20.040 seconds, no reconnects/render errors/input, and an active
state-0 carrier. The exact `.15` core and 4/13/26 selected code chunks passed.
The specific source rejection was `selector_prebranch_unsupported`, replacing
the earlier state-2 rejection. See
[BTR observation](../../handoff/2026-12-18/m4-btr-selector-readonly-observation.md).

That selector's supported direct-mode prebranch is now implemented from the
existing getter/selector anchors: guarded state/type checks choose ordinary
requested/fallback or type-23 override/fallback group, retaining complete
private dependencies. Virtual alternate, mode24 and replacement branches
remain unavailable. Context 769 and source 197 checks pass (2/2, 0.13 seconds),
with unchanged source IO peak and Release product linking. Its new dynamic
source still awaits read-only acceptance; no physical feedback/control is
enabled. See
[prebranch implementation](../../handoff/2026-12-18/m4-selector-prebranch-source.md).

The first affected BTR read-only retry now accepts the prebranch/context:
20.107 seconds, 510 valid / 4 invalid frames, no reconnects/render errors/input.
Guarded state1 with requested -1 selects real fallback group19, member1/slot0,
with current original-local physics. Projectile work then exhausts its budget,
so body/launch publication is correctly withdrawn and no complete firing
source/control is accepted. Later independent code preparation remains the
next scheduling gap. See
[context acceptance](../../handoff/2026-12-18/m4-btr-prebranch-live-acceptance.md).

The selected source collector now prepares projectile and world immutable code
in separate bounded turns before running their dynamic payload reads. It does
not fabricate child proofs or extend the owner budget; a verified context/body
may remain independently observable while a downstream code gate is warming or
rejecting. The focused source regression passes 211 checks with the original
44/532/9660 IO peak. This addresses preparation starvation only; the complete
BTR projectile/world bundle still requires a fresh read-only positive sample.
See [code preparation](../../handoff/2026-12-18/m4-selected-code-preparation.md).

The fresh package retry ran 20.138 seconds with 502 valid / 2 invalid frames,
no input, reconnects or render errors. Context remained guarded at fallback
group19 and world code reached 26/26; projectile dynamic work still expired
its independent child budget (13 batches / 50 requests / 485 bytes), so the
parent withdrew body and launch. The remaining bottleneck is projectile
dynamic source timing, not immutable world preparation.

Within the selected projectile Capture, two independent reads are now batched:
non-native speed plus environment flags, and gravity settings plus environment
globals/physics pointer. Branch predicates are resolved before each batch; all
bytes remain in the same final guard and parent proof. Projectile and source
regressions pass (1426 and 211 checks), with no source IO peak increase. This
is a bounded read optimization only; it does not create a partial proof or
change the child/parent deadline.

The post-optimization BTR read-only window ran 20.043 seconds with 1944 valid
and 4 invalid frames, no input/reconnects/render errors. Context/body remained
current (fallback group19, body lease valid) and world code stayed at 26/26;
the parent no longer expired. Projectile still hit its own dynamic budget
(20 batches / 91 requests / 747 bytes), so no projectile proof or launch bundle
was published. This confirms preparation starvation is fixed and isolates the
remaining gap to the projectile dynamic source.

A further same-poll optimization now combines fixed bank count/table reads
with explicit optional-prefetch consumption and overlaps independently known
physics/velocity reads with resource/environment batches. Unused prefetch
failures do not manufacture a dependency; every consumed value, including null,
remains in the final guard. The source's child/parent deadlines and atomic proof
are unchanged. Focused Release checks pass: projectile1457, source211 and
acquisition diagnostics96 (3/3, 0.11 seconds). Projectile fixture peak falls from
25 to20 batches; source peak falls from44 to41, with533 requests/9668 bytes due
to the additional physical prefetch. Failure reports now retain the actual
projectile phase/time/work counters without publishing numeric partial sources.

M1 cooldown events also retain the triggering attempt's 11 independent outer
call stages and same-owner IO deltas. Cold-code early returns are included;
ordinary attempts do not retain detailed stage JSON. This records future
spikes for attribution and does not infer an explanation for the historical
197ms attempt or change scheduling/control policy.

The prefetch build now has a positive dynamic BTR-82AT projectile observation:
20.087 seconds, 1906 valid / 4 invalid frames, no input/reconnects/render errors.
The guarded 17-batch projectile completed in 2.6166 ms with 30 mm caliber,
970 m/s, 0.4 kg, drag multiplier0.25687, valid environment and inherited
velocity, preserving native cached-preview48 domain and original lease.
World dynamic work then timed out (12 batches /111 requests /1065 bytes), and
the parent withdrew the complete bundle. This accepts the bounded projectile
source tuple, not a physical muzzle, screen alignment or new follow capability.

Selected world now reuses only the representative's genuine sealed projectile
element-zero resource chain, with matching Memory/context/module base and the
original resource timestamp. Native member admission, other members, muzzle
geometry and both complete parent revalidations remain independent. Its
failure phase/time/IO diagnostics identify the next affected bottleneck without
loosening deadlines. Release links and the affected projectile1457/world341/
source211 checks pass (3/3, 0.17 seconds); source synthetic peak is40 batches /
517 requests /9532B. Dynamic joint-source acceptance still awaits the affected
read-only retry. See [resource reuse](../../handoff/2026-12-18/m4-world-parent-resource-reuse.md).

That clean package's20.102-second read-only retry recorded1940 valid /4 invalid
frames, zero input/reconnects/render errors. Projectile remains complete at
2.4846ms; world reached its final parent revalidation but expired under the
original aggregate deadline. No bundle/control was published. See
[live result](../../handoff/2026-12-18/m4-world-resource-reuse-live.md).
The affected follow-up now batches admitted fixed transforms/roll with their
existing headers, retaining the exact spans and final guard. Default single
member world uses11 batches; source peak is39 /517 /9532B. Release and both
affected suites pass (world367/source211,2/2,0.09 seconds). Its dynamic acceptance
is pending; see [geometry batching](../../handoff/2026-12-18/m4-world-geometry-header-batch.md).

The affected geometry build ran20.133 seconds with1931 valid /4 invalid frames,
zero input/reconnects/render errors. Its retained projectile is complete, but
world again expires at final parent under the aggregate optional deadline.
This last observation is not a whole-window zero-success statistic. See
[live evidence](../../handoff/2026-12-18/m4-geometry-batch-live.md).
Observe/Group now alternates diagnostic first access, keeps ordinary AIM
publication first and the original absolute budget, and publishes enriched
Frames before formatting with symmetric post-copy current/deadline checks.
Fixed per-poll/per-child counts distinguish preparation, dynamic attempts,
complete inputs, budget expiry and actual publication. Release links and38
new accounting checks pass (1/1,0.07 seconds). An affected dynamic observation
is still pending. See [scheduling](../../handoff/2026-12-18/m4-readonly-probe-order.md)
and [counts](../../handoff/2026-12-18/m4-selected-source-event-counts.md).

The first counted window now records64 actual selected polls:24 projectile
dynamic attempts,zero complete projectile/world/bundles,35 body payloads
actually published,zero bookkeeping errors. Ordinary physical BTR launch and
selected-barrel preview were separately valid, with mechanical model still
unverified and no output/response test. The scene has548 raw units; this is
not an unchanged low-load baseline. The remaining budget after normal AIM is
the affected issue, not a reason to extend any source lease. See
[counted observation](../../handoff/2026-12-18/m4-counted-live-source-window.md).
Explicit Observe/Group now reserves its existing250ms diagnostic turn for
independent sources directly from the original core Frame, clears unrelated
optional payloads and retains ordinary AIM on intervening turns. Original
owner/deadline/lease and per-event publication gates remain; Release links and
independent review pass. No new dynamic result or group preview consumption is
claimed yet. See [source-only turn](../../handoff/2026-12-18/m4-source-only-diagnostic-turns.md).

The first dedicated source-only run now closes the previous budget ambiguity:
20.049 seconds,526 valid /3 invalid frames,zero input/reconnects/render errors.
Across67 selected polls,20 projectile and20 world observations were complete,
20 selected calculation bundles were admitted,62 body/enriched frames and19
bundles passed the final publication boundary;no accounting duplicates or
unfresh publications occurred. The last retained bundle is still diagnostic
only (`control_ready=false`), and publishing it into the AIM mailbox does not
yet make it visible through `latest_preview` or establish physical muzzle,
desired-axis, alignment or control. See [dedicated result](../../handoff/2026-12-18/m4-source-only-live.md).

The next control increment requires exact paired actual/desired motor and UI
sources. A group reference cannot become a physical muzzle/desired axis by
setting a capability flag. Existing pixel/KMBox control remains intact; see
[control source next](../../handoff/2026-12-18/m4-selected-control-next.md).

M3's menu now distinguishes persistent pixel models/current matching from the
legacy connection cache and displays bounded, anonymous mismatch dimensions.
Existing preferences, repository and control parameter wiring were already
present; this is presentation only, with no new runtime/device behavior.
Release links; live menu review remains pending. See
[menu audit and change](../../handoff/2026-12-18/m3-menu-config-next.md).

M6 static selector analysis now separates a single scored winner from the
multi-contributor aggregate and its16-internal/8-published truncation. The
gate is not a simple two-function switch, and persistent key/tracking still
cannot identify one accepted current event with its original time. Target
publication remains disabled. See
[selector branches](../../handoff/2026-12-18/m6-selector-branch-closure.md).

M1 now records bounded cooldown events and actual skipped/resumed scheduling
opportunities, independently of profile/hold/response. The pure 75-check
regression passes; ordinary diagnostic JSON is capped at 20 Hz. Acquisition
timing, original leases and controls are unchanged. See
[acquisition events](../../handoff/2026-12-18/m1-acquisition-cooldown-events.md).

The diagnostic pipeline now connects actual producer groups, all member
eligibility/resources, native ordered insertion/dedup, typed first/time
selection and the representative's actual local group pose. Independent
projectile and physics-world reference readers extend it on the same Memory
and original absolute optional budget. A private same-window bundle now
feeds actual-trajectory and ActualBarrel target-compensation calculation in
explicit Observe/Group mode. Desired-barrel/pixel and device control retain
their existing physical selected-source requirements.

`resource+8` is caliber/the native ordering value, **not muzzle speed**.
Actual speed comes from the descriptor element times its observed owner
scale, or the explicit native-300 branch. Mass/caliber/drag, environment and
inherited velocity retain separate validity and original sample times.
World pose composes owner-world with local group and uses quaternion-derived
+X forward. A shared strict-FP module now transcribes the audited determinant,
four residual sum trees, sign order and float normalization; compiled/native
bit-parity is not claimed. The immutable bundle privately binds both child
proofs and revalidates the original projectile fields across the world payload.
The new arithmetic suite passes 42 directed checks, including frozen
instruction-transcript vectors and noncommuting body/local rotations. The
affected math/world/pipeline Release suites pass 3/3, with product linking.
See [shared numeric module](../../handoff/2026-12-18/m4-native-group-world-math.md).

The affected shared Release suites pass (owner/scene 626, connected
pipeline/trajectory 132, projectile 514, world 29, context 57, Service 48,
scene path 28 and impact estimate 42 checks), with product linking. Optional
expiry withdraws new extensions while preserving a previously guarded past
core bracket. Scene bytes remain guarded observations with conservative
labels; neither flag value proves combat or native cache execution. Ordinary
launch, activation and device gates are unchanged. The core cap remains 96
batches; the six-reader extension plus overlap recheck is capped at 128 under
the same 8 ms / 4096-request / 65536-byte aggregate limits. Native trajectory
sources do not acquire WE-only speed limits or a new enumeration-to-launch
20 ms gate. See [bundle](../../handoff/2026-12-18/m4-admitted-launch-bundle.md)
and [trajectory consumer](../../handoff/2026-12-18/m4-admitted-trajectory-consumer.md).

Latest bounded real connection: **20.115 seconds, 451 valid / 4 invalid
frames, zero reconnects, render errors or input reports**. The `.15` core
matched. A guarded partial owner observation confirmed **selected_18000**
(masked flags `0x18000`), with its original read/guard/lease. This requires
the separate selected-getter source, rather than the ordinary producer pool.
Activation remained inactive; no dynamic group bundle was admitted. The
bounded owner exited. See [owner observation](../../handoff/2026-12-18/m4-owner-branch-observation.md)
and [selected-source audit](../../handoff/2026-12-18/m4-nonordinary-owner-source-audit.md).

The independent selected18000 context reader is now implemented and connected
to the explicit Observe/Group turn. It reads the original local/registry,
supported simple getter, actual group members/slot backlinks and physics pose
without a successful LaunchReport or cache. Its shared Release suite passes
617 checks and product linking passes. Real code verification reached 4/4;
the later scene returned `local_identity_unavailable`, so no dynamic selected
context was admitted. The selected projectile and actual-group world readers
are now integrated on the same optional Memory/absolute deadline; their
Release suites pass 1426 and 299 checks, alongside 132 existing ordinary
bundle checks. The step binding explicitly names native cached-preview 48 Hz;
it does not change entity-projectile or ordinary-source 96 Hz policy.
A new 20.143-second Observe window recorded 519 valid / 4 invalid frames,
zero reconnects/render errors/input and all 4/13/26 code chunks. Its local
carrier state was 2 with control predicate false, so no dynamic selected
source was admitted. The private selected collector now composes these exact
three children into the immutable launch interface. Explicit Observe/Group
can publish a same-Frame NativeSelectedGroupReference for actual trajectory,
using Native48Mode0 cached-preview domain without selected feedback. Its
shared Release suite passes 70 checks, including four members with 16
contributing muzzles; product linking passes. The synthetic peak is 44 batches /
532 requests / 9660 bytes, not real DMA latency. Live acceptance still requires
a controllable source. See [selected collector](../../handoff/2026-12-18/m4-selected-launch-composite-source.md).
See [selected context](../../handoff/2026-12-18/m4-selected-launch-context.md),
[projectile](../../handoff/2026-12-18/m4-selected-projectile-source.md),
[world](../../handoff/2026-12-18/m4-selected-launch-world-source.md) and
[preview step domain](../../handoff/2026-12-18/m4-selected-preview48-audit.md).

Evidence and remaining production integration:
[projectile fields](../../handoff/2026-12-18/m4-independent-projectile-source.md),
[world source](../../handoff/2026-12-18/m4-independent-world-source.md),
[scene context](../../handoff/2026-12-18/m4-independent-scene-context.md),
[production integration](../../handoff/2026-12-18/m4-independent-launch-production-next.md).
Historical run/package records stay in dated handoffs.

## Current control and calculation architecture

Effective ordinary/selected-group bundles now also feed WeaponSnapshot,
AimContext and WE **ActualBarrel read-only** compensation. Their original
field times/expiry and full effective key remain distinct from physical
WeaponKey. GunAxis acquisition uses the admitted actual group axis. Group
DesiredBarrel and pixel control remain unavailable without real desired
feedback; a solved group Plan is never a native movement request.
Same-Frame bundle revisions force fresh planning/snapshot capture, stable
keys preserve WE cadence across Frames, and retained snapshots keep their
captured bundle and original lease. The seven affected Release suites pass,
including 143 genuine selected-source/consumer checks and 137 exact old-path
plan comparisons; product linking passes. This is not live response or hit
acceptance. See [prediction](../../handoff/2026-12-18/m4-effective-group-prediction.md)
and [composition checks](../../handoff/2026-12-18/m4-effective-group-prediction-tests.md).

M1's measured Home-discovery stall has a targeted fix: discovery runs only in
explicit cold preparation on the same owner, then game identity is rechecked.
Matched/missing-candidate 18-second windows kept runtime Home polls below
0.816 / 0.0032 ms, versus the prior 465.91 ms maximum module query. No input
was sent. Other acquisition stalls and actual near-target slow-follow response
remain unaccepted; see [Home evidence](../../handoff/2026-12-18/m0-product-live-home-latency.md).

The active AIM path is:

```text
FrameReader / launch / selected gun / reticle
        -> selection and model point
        -> WeaponSnapshot / AimContext
        -> typed prediction kernel -> WE source + history + projectile solve
        -> WE pixel feedback
        -> KMBox connection / physical hold / confirmation
```

The direct-preview production path now also consumes `AimContext` through pure
`solve_direct`, with no `Frame` traversal in the calculation. It retains the
camera-to-current-point ray and remains available without a weapon/launch model
or target velocity. Native muzzle-based request preparation and final output
gates remain separate. Release product build and the four relevant suites pass;
251 new synthetic checks include 56 exact comparisons to `c1fd1f0`. No live
operation or response improvement is claimed. See [typed direct kernel](../../handoff/2026-12-18/m2-typed-direct-kernel.md).

Native inverse resolution now also consumes the same typed context, including
an admitted `native_geometry` observation with complete selected identity,
original angle/pose times, raw axis and transform factors. The direct Frame
adapter preserves its selected Plan and checks activation before context
construction; it never ranks another target. The native kernel keeps the
muzzle-based direct ray and original radian arithmetic, while mixed/expired
sources or unknown units cannot resolve a request. Release product and ten
related suites passed, including 75 exact old/new native comparisons and the
269-check synthetic Service confirmation/preflight suite. No live response or
new platform coverage is claimed. See [typed native feedback](../../handoff/2026-12-18/m2-typed-native-feedback.md).

The useful T-55AM-1 path is real and has produced confirmed KMBox writes. The latest observed run reached hundreds of acknowledged tracking moves with no uncertain delivery. That proves the transport and the current source path can operate; it does not prove hit accuracy, every view, every weapon or every vehicle.

The current source path still has explicit limits:

The shared `DeviceSession` now owns lazy transport setup, successful connection
generation/profile key, physical-monitor IO and the only actual movement call
for both Service backends. Service retains all source/hold/profile/latest-frame
preflight and response/confirmation ledgers; the session requires a final
backend lease check and blocks further movement after uncertain delivery until
explicit successful reconnect. It does not arm or restore a model. Release
product and three targeted suites passed (100 session, 269 Service and 175 WE
runtime synthetic checks). No real device or DMA operation occurred. See
[device-session handoff](../../handoff/2026-12-18/m3-device-session.md).

Both Service backends now emit a common `ControlProposal` host record with
backend/kind, connection generation, source tags, action and a bounded lease.
It is trace/accounting data only; backend response machines and final preflight
remain separate. Twenty pure proposal checks and the 269-check Service suite
pass. See [common proposal protocol](../../handoff/2026-12-18/m3-control-proposal-host-protocol.md).

- Production prediction uses one verified selected muzzle (`expected_muzzles=1`). Multiple muzzle and aircraft body sources are prepared in WE but are not automatically enabled.
- The target point depends on fresh model geometry or a clearly reported fallback. Missing geometry pauses prediction rather than silently using an old pose.
- Pixel profiles are matched by build family, device, weapon/control identity, feedback kind, viewport and projection scale. A profile mismatch pauses output.
- The controller still has a legacy angle backend and a WE pixel backend coordinated by the same service. The pixel backend is the active migration path; legacy state now lives in its own pure `LegacyAngleBackend`, retained for comparison until replacement acceptance is complete.
- Missile warnings require a verified native target reference equal to the local unit. Tracking, contributors, proximity and source-self evidence do not establish that reference.

The geometry baseline is repaired in `0146063`: synthetic race injection now locates the actual final guard, after the independent local refresh and payload batches. The production reader and its verification strength are unchanged. All 78 geometry checks, including seven per-field final-guard withdrawal cases, pass. See [the geometry audit](../../handoff/2026-12-18/geometry-baseline-contract-audit.md).

The last full baseline (`e9713ce`) passed the complete Release build and all 59 CTest regressions in 65.48 seconds, including point/demand independence, typed controller parameters, prediction, timed windows and the existing geometry/transport/GPU checks. Service and controller suites passed 269 and 129 synthetic checks respectively. Service final-poll tests wait for the hook's completion and the worker publication that consumed it, retaining their zero-send assertions. These synthetic/device-fixture regressions add no live control acceptance.

The latest M3 increment builds the Release product and passes only the four relevant suites (4/4, 41.78 seconds): menu 137, profile 1169, runtime 175 and control-context 42 checks. Per the user's request, unrelated established regressions were not repeated. Connection, profile restoration and automatic measurement now have separate default-off preferences; legacy bundled true migrates to connection/restoration only. The local model repository retains up to eight contexts and refuses corrupt or ambiguous restoration. Runtime tracking also rejects multiple matches. Preparation changes revoke active automatic measurement without erasing prior response/uncertain state. This is not full M3/live acceptance. See [setup/profile handoff](../../handoff/2026-12-18/m3-setup-profile-repository.md).

The subsequent M3 component split moves preparation/model storage bookkeeping into `PixelSetup` and uses pure `pixel_preflight` in the actual send path. Service still owns monitor polling, latest-frame synchronization, the device and confirmation, with a final live-clock expiry check before every write. The trace now records the specific preflight reason. The Release product rebuild and existing 175-check WE host regression passed (41.48 seconds); unchanged suites were not repeated, and no actual device or DMA process was started for this increment. See [host/preflight handoff](../../handoff/2026-12-18/m3-pixel-host-preflight.md). Backend/device orchestration and remaining configuration migration are still incomplete.

The next M1 acceptance remains a fixed-view live baseline: distinguish source gaps, model mismatch, small output and mechanical lag before changing speed limits. The counters and their synthetic acceptance are implemented; a measured improvement in AIM speed or accuracy is still pending.

The latest user-authorized actual read-only run now observes T-55AM-1 with the exact `.15` binding: selected gun/launch are ready in 934 of 1013 unique diagnostic observations across 35.07 seconds, but no target point is available. A follow-up bounded admission report explains the empty geometry demand: the 7–8 eligible enemy-category objects in the recorded scene are beyond the configured range, while other objects are same-army, unknown-army or excluded categories. ESP model count does not prove an in-range AIM target. Selection no longer labels provably distant missing geometry as a target-point failure; a shared existing 100m point-offset bound preserves edge-of-range model acquisition while the final resolved-point range remains exact. No device connection/master/moves occurred. Near-target and speed acceptance remain pending. See [live source/range diagnosis](../../handoff/2026-12-18/m1-live-source-range-diagnosis.md).

The fetched `8bbb543` increment is now part of the baseline. Its guarded native rocket owner binding and `Collector` lifecycle cache are usable for read-only missile evidence and source diagnostics. They do not publish a unique local target, do not authorize an alert, and do not belong in the AIM weapon snapshot. M1 will count this path separately from AIM proposals; real local-target evidence remains a later gate.

The first M0 code increment is now present: `assist::Status::capability` reports the active backend and separate `enumerated`, `predicted`, `follow`, `validated`, `input_enabled`, pause, source and profile fields. It is a status contract only; it does not authorize output or turn an unverified vehicle into a supported one.

M1 diagnostics are sampled after the current backend update using the immutable frames consumed by that worker tick. `diagnostic_counter` distinguishes worker ticks, acquisition frames and unique source observations, with separate tracking/calibration proposal, preflight and delivery channels. Duplicate/stale retries do not inflate observation availability. Current owner/weapon identity, source/view transitions and independently timed actual/desired axes are checked separately. Invalid views do not manufacture context changes. Diagnostic JSON copies run at most 20 times per second; the older `diagnostics` schema is a labelled compatibility projection of these same counters.

M2 has pure `WeaponSnapshot`/`AimContext`/`CapabilityReport` adapters over the existing guarded `Frame` and `Selection`. The production prediction kernel now consumes `AimContext` directly, with no `Frame`/`Selection` parameter or entity traversal. It individually admits typed owner/target/camera/weapon/muzzle/projectile/velocity/environment observations before calling the same WE library. A test-only frozen `8df22a7` kernel supplies 137 valid-input exact comparisons. Frame selection and native request resolution remain in orchestration; controller/profile/KMBox gates are unchanged. This is still the selected single-muzzle ordinary-shell adapter, not universal weapon-family dispatch.

The report-only `assist::dispatch_weapon` seam now requires scoped family and
platform/special evidence, current typed ballistic fields and matching
control/platform semantics. The special routes expose `contract_ready` only;
their unimplemented solver/controller branches cannot set `solver_ready` or
live validation from source booleans. The current dispatch passes 374
synthetic checks. This neither calls a new solver nor grants device input.
See [dispatch coherence](../../handoff/2026-12-18/m4-dispatch-coherence.md).

The bounded `.15` multi-gun membership guard now also publishes a typed
`Frame::gun_inventory` with member identities, motor slots, declared muzzle
counts and the original lease. It remains membership-only: active producer
selection, muzzle poses, resource ordering value and common control are absent, so the
existing `multi_gun_cache_source_unbound` rejection still blocks AIM. The
selected-gun Release fixture and product build pass; see [typed group inventory](../../handoff/2026-12-18/m4-typed-group-inventory.md).

That inventory now carries complete observation identity and original leases
into `WeaponSnapshot`/`MuzzleSet`, even when the physical active muzzle is not
known. Service reports membership separately from selected-source readiness;
it does not infer a complete firing group. Five affected Release suites pass
(228 selected-gun, 57 context, 27 family, 44 launch and 374 dispatch checks).
The short current Observe sample reports an inactive retained vehicle and no
input sends; the earlier getter-failure inference was corrected to
unattempted. See [identity/context binding](../../handoff/2026-12-18/m4-inventory-context-binding.md).

Service capability status comes from that typed context through `make_capability_report`. It keeps `enumerated`, `predicted`, `follow`, `validated` and `input_enabled` independent, with explicit stage reasons. Publication checks source leases and the current solved Plan's own expiry; retained prediction history cannot renew the solved-plan fact. A telemetry-generation change also invalidates the cached plan/context pairing. The report remains observational and does not replace output gates.

The next migration increment is now in place. `observe_selected_launch()` is the shared read-only selected-launch adapter used by trajectory preview, target hold preparation, the typed snapshot and prediction; it keeps the existing 20 ms source-skew and 100 ms freshness checks independent of drawing settings. Prediction contexts now state whether they need the actual barrel or the desired barrel, and keep launch readiness separate from target-velocity readiness. The current production solver still uses the same WE inputs and output gates.

M3's `ControlContext` remains a report, but its backend-specific parameter types now drive production entry points: WE receives pixel/count/percentage settings, and native-angle controller/Servo receive only their own angular/count limits and common selection policy. Inactive-backend tuning no longer disarms active control. Full Service/component/configuration separation is still pending. M4's `PayloadFamily`, `ControlFamily` and selected-only `MuzzleSet` remain source reports; unknown family mappings and incomplete groups do not enable a new solver/controller.

M3 now also has independent stored `Settings::pixel` and `Settings::legacy_angle` preferences, including separate step caps. The canonical `aim_v2.control` schema migrates the old shared cap into both backends only when the new object is absent; new-object omissions use independent defaults. Menu, runtime adapters, active-backend comparison and status all consume the same units. `LegacyAngleBackend` owns native-angle mapping/profile selection, six-pulse calibration and tracking response state. Service retains physical hold, target intent, final live validation, one transport call and confirmation. A calibration proposal cannot advance before explicit acknowledgement; refused, duplicate, stale-session and uncertain outcomes do not become replayable commands. This is control/configuration separation, not a new vehicle source or live response acceptance. See [control settings](../../handoff/2026-12-18/m3-control-settings-units.md) and [legacy backend](../../handoff/2026-12-18/m3-legacy-angle-backend.md).

This M3 increment passed the Release product build and seven related CTest suites (7/7, 64.31 seconds): legacy backend 240, menu 205, control context 47, Service 269, session 48, controller 129 and WE runtime 175 synthetic checks. Unrelated established suites were not repeated. The current device and game processes were not operated; real menu/profile/response acceptance remains pending.

The M4 family gate is now visible in `Status::weapon_family`. It reports selected-muzzle readiness, family mapping, ballistic source readiness and complete-group evidence separately; `solver_enabled` and `input_enabled` remain false in this source-only report.

The typed `AimSolution` adapter distinguishes a direct reference ray from WE target-relative compensation. `compensated_point` is not the projectile's world endpoint. Simulated plane crossing and target position at that time have separate optional fields, and no collision endpoint is emitted. `native_request_resolved` describes only a finite resolved native request, never permission to send. See [the corrected solution contract](../../handoff/2026-12-18/aim-solution-contract.md), pushed in `72e1a41`.

Guarded multi-gun/muzzle inventory metadata is available in `3265474`, with 120 synthetic selected-gun checks. It does not bind the active member, prove a complete common-control group or enable multiple-muzzle prediction. Aircraft/helicopter/naval source gaps remain listed in [the source audit](plans/2026-12-18-air-naval-source-audit.md). Full vehicle/weapon coverage and M3 controller separation remain pending.

The `.15` disk producer is now independently mapped: it merges/filters/sorts/deduplicates candidates before its optional clock selection. Cache `control+0x2850` is a projectile-resource pointer, followed by a group-derived pose; it is not a unique physical-gun identity. The corresponding `.9` time-selector comment is not a `.15` address. This corrects the next M4 source design: bind the actual participating set, resources and group-pose semantics, then complete physical muzzle coverage, rather than inventing a unique active gun from a resource pointer. No new live family capability follows from static PE evidence. See [producer audit](../../handoff/2026-12-18/m4-active-member-producer-audit.md).

The latest `.15` read-only rocket window accepted one guarded native sample (`su_30sm2^su_r_77_1.blk`): reader anchors 12/12, guidance anchors 32/32, owner/registry and motion guards passed, and the source bound to an opposing team. Tracking was verified but false; the selected-target probe did not publish a unique local target. The scan remained partial, so the UI kept the local-only warning unknown and emitted no alert/control. See [M6 rocket evidence](../../handoff/2026-12-18/m6-rocket-readonly-acceptance.md).

The bounded multi-member inventory now also verifies every member's slot-to-gun backlink on the initial read and the final guard, rejecting duplicate slots. It retains the original 3ms/8-batch/80-request/4096-byte limits and the multi-gun launch refusal. Aggregate and per-member backlink booleans are metadata, not active-member/common-control proof. Release product build and the relevant `.9`/`.15` synthetic gun-selection regression passed (0.03 seconds); no multi-member live case has been accepted. See [inventory backlinks](../../handoff/2026-12-18/m4-inventory-slot-backlinks.md).

Explicit `--launch-schedule-diagnostics` now provides independently code-checked `.15` interval/clock-branch/cache diagnostics on the existing owner, after ordinary source publication. It does not evaluate the first-entry predicate, filtered candidate ordinal, active member or producer freshness and enables no control. The existing guarded original-local physics pose also has an independent `OwnerBodyPoseSnapshot` with its original time and lease, without additional reads; its native basis remains unverified for aircraft and does not enable the WE airframe fallback. The product and two related source regressions passed (40 launch-observation and initially 36 schedule checks, 0.07 seconds); after retaining a clearly non-current last diagnostic, the 37-check schedule suite passed. Actual T-55AM-1 read-only observations accepted 63 and then 35 probes with zero rejections. The retained interval is 0.5 seconds, clock branch `alternate_root`, and resource presence true; this is not ordinal/producer freshness proof. Body observation is valid for the recorded local ground vehicle only. Foreground was inactive and no device/master/moves occurred; these runs are not M1 response or aircraft control acceptance. See [schedule/body evidence](../../handoff/2026-12-18/m4-schedule-m5-body-observation.md).

The schedule source now extends that earlier diagnostic with the full `.15` first-entry predicate and independently hashed 30-entry mode table. Typed dynamic dependencies join the same final guard; the diagnostic reports `first_entry` versus `time_required` without fabricating a filtered-list ordinal. Pure `launch_group` math now implements ordinary local muzzle/group reduction, actual order-dependent temporary-list insertion and float-clock/signed32/unsigned-remainder selection. It requires an already admitted source and is not called by the production predictor. MSVC product build and the two related suites passed (170 schedule/64 group checks, 0.07 seconds); unrelated established suites were not repeated. A live 18.08-second Observe run verified all four code chunks, but had `OwnerUnavailable`, so zero dynamic probes were attempted and the gate stayed unknown. No device/master/moves occurred. Complete member/resource/muzzle admission and positive dynamic/live group acceptance remain open. See [first-entry evidence](../../handoff/2026-12-18/m4-first-entry-gate.md) and [group kernel](../../handoff/2026-12-18/m4-launch-group-kernel.md).

M5 now has a pure platform/mount capability contract for ground selected turrets, aircraft fixed/body mounts, helicopter fixed/turret mounts and naval gun groups. It separates enumeration, prediction, follow and live validation, retains a 100 ms source lease, and refuses to infer body axes, mount semantics, common-control groups or firing sectors from entity kind. The contract is not wired into live Frame acquisition and adds no vehicle support. Its 12-check synthetic suite and the Release product build pass; aircraft/heli/naval source and response acceptance remain pending. See [platform contract](../../handoff/2026-12-18/m5-platform-capability-contract.md).

M6 now has a pure special-weapon contract for unguided rockets, guided missiles, bombs and torpedoes. Each family has separate launch/motion, guidance, release-geometry or water-constraint requirements; ordinary projectiles are rejected by this contract. It keeps enumeration, solve, follow and validation separate and enforces the original source lease. The 8-check synthetic suite and Release build pass. Existing `.15` rocket/guidance acquisition remains partial and no new special-weapon AIM or alert capability is enabled. See [special weapon contract](../../handoff/2026-12-18/m6-special-weapon-contract.md).

Service also publishes automatic 30-second `diagnostic_window` reports. They integrate original-lease availability, unknown observer gaps and pause spans, and separate proposal cadence from actual API dispatch-start cadence and transport call duration. Completed-window quantiles have explicit sample counts/capacity. The most recent full and partial windows are retained separately, so shutdown cannot overwrite a full report with its final few seconds. Native pixel error and actual/desired-axis separation are independent metrics. Scenario qualification stays unknown, and production does not infer a response stimulus from a hold or ACK; qualified 95% availability and t50/t90 remain unavailable without independent scenario/episode evidence.

Prediction history now retains the captured request's shortest independent expiry and build namespace. A fresh carrier or current velocity override cannot extend an old request/field lease. `snapshot_ns` retains its existing WE core/launch timestamp semantics and is not relabelled as the oldest time of every source field.

Production target selection now consumes an independent `AimPointObserver`/`resolve_aim_point` boundary. It keeps full key/sequence/epoch/generation and producer leases, preserving 36 exact point comparisons. Shared envelope/validation math is in `wt_model_geometry`; `wt_assist` no longer links the renderer. Model-point geometry demand now has its own bounded AIM policy on the same acquisition owner, independent of ESP display admission and mesh quota. Reader resource/time/identity/pose gates still apply, so a requested source may remain unavailable. Live model-point alignment with display disabled still requires acceptance. See [the point/control handoff](../../handoff/2026-12-18/m2-point-m3-control-boundaries.md).

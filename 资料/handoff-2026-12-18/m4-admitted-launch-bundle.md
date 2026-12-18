# M4 admitted independent launch bundle

2026-12-18. This increment adds an immutable acquisition-owned bundle and
a private composer to the existing producer source pipeline. It closes
a calculation-source contract, not a physical single-barrel or input
authorization contract. No device, DMA connection, running game or commit
was operated by this agent.

## Immutable payload and exact source relationship

`launch_bundle.hpp` defines `LaunchReferenceKind`,
`EffectiveLaunchKey`, `AdmittedLaunchData` and
`AdmittedLaunchBundle`. The bundle has no public/default constructor and
exposes only `const data()` plus pure `current(Frame,now)`.
Only `LaunchProducerSourceReader` can construct it.

The effective key retains the real owner EntityKey, epoch, telemetry
generation, build, control/physics/manager/group identity, representative
member/resource/descriptor/element identity, group/slot and descriptor
lane. It is distinct from `GunFollowIdentity`; no muzzle address or
unique physical barrel is invented. Observation revision is carried by
the immutable object and original source times rather than changing
a physical-weapon identity.

Both complete typed child observations remain in the bundle, including
the world child's complete accessed-group/member evidence, selected
group's default/explicit muzzle contributions, original schedule and
private proofs. The world/projectile readers provide narrowly scoped
pure compatibility methods: they require same Memory, live reader
connection, sealed scalar output, exact member/schedule/producer proof
identities and matched representative. The used local-group time window
and numeric result are checked against the world reader's sealed copy.
The composer then consumes copies recovered from the private seals,
rather than trusting mutable public nested metadata.

No producer_groups, member or schedule header/proof construction was
opened to this composer. Public compatibility results alone cannot mint
a bundle.

## Acquisition composition and common window

The existing unique pipeline Memory/deadline is reused:

```text
original member + typed schedule
    -> independent projectile poll
    -> independent world poll (physics read brackets local group payload)
    -> revalidate original projectile private proof
    -> private bundle construction
```

The final projectile proof revalidation includes its original member and
schedule proof rechecks. It checks the original projectile, speed,
environment and inherited-velocity dependencies after the world payload,
so their historical bracket covers the already guarded world local-group
payload bracket. The bundle's evaluation window is that world local-group
read/guard window; it does not reuse the pipeline's earlier core pose window.

The pair must name the same owner/physics object, Frame/build/generation,
exact private parent/member/schedule and representative. The supported
bundle requires mode 0, 96 Hz, explicit `AmmoElementTimesScale`,
complete known projectile/environment fields and independently valid
inherited velocity. A known zero velocity is valid; unknown velocity is
not filled with zero. The separate audited native-default-300 branch
continues to be diagnostic and is not admitted here as an ordinary model.

The existing 20 ms launch source-skew policy applies to original dynamic
source times. The older Frame enumeration timestamp bounds the original
100 ms lease but is not newly inserted into the dynamic 20 ms skew check.
All original timestamps remain present. Expiry is the intersection of the
original Frame/parent, schedule, projectile, world and pose leases; building
or consuming the bundle never starts a new lease.

The bundle copies true speed/mass/caliber/drag and environment into its
independent LaunchState tuple, uses the existing
`app::native_mode0_environment` conversion, and exposes group origin,
normalized reference direction, inherited and initial velocity plus
converted environment. Resource +8 remains the native ordering/caliber
value; it is not speed. No WE-specific 3000 m/s or caliber<1 ceiling is
added to this native trajectory source. Prediction-specific model limits
remain with the eventual prediction adapter.

The composer remains within the same absolute optional-turn budget.
The core retains its original 96-batch ceiling, reset at the beginning of
every poll. Only after the core is guarded does the aggregate allowance
become 128 batches for the additional source proofs and overlap recheck.
The single absolute 8 ms deadline, 4096-request and 65536-byte ceilings
remain unchanged. The initial positive bundle fixture reached 96 batches
after 403200 ns (about 403 microseconds): this was a logical batch-count
limit, not an elapsed-time failure or evidence of slow-machine behavior.
A timeout or incomplete additional proof withdraws the bundle while the
previously guarded historical pipeline core can remain diagnostic.
Parent expiry resets the bundle unconditionally. Neither local availability
nor a bundle grants input; `data.control_ready` remains false.

`current(Frame,now)` performs no reads: it verifies the acquisition reader
lifetime, immutable frame identity, epoch/generation/build, original
start/finish/expiry, registry roots/header and unique still-active local
owner. A source cannot be reused after its acquisition owner is destroyed
or by a later/different Frame.

## Actual production consumer scope

The root agent owns the related production changes. The agreed first
consumer is actual launch/trajectory only: an independently valid existing
selected source keeps priority; otherwise the whole admitted group bundle
may be consumed. Fields from the two branches are never combined.

A group result may therefore generate a real `actual_shot` trajectory
without `gun_feedback`, while the output physical weapon/muzzle fields
remain absent/zero. Existing selected-only native collision proof cannot
be borrowed by that group reference. Group source identity is retained by
the immutable bundle pointer; cache refresh and original expiry use it.

This increment does not migrate PredictionMemory/WE retained snapshots,
desired sight feedback, native inverse or control readiness. Those remain
separate work and cannot be called complete merely because actual
trajectory now has a valid source. The source is collected only through
the explicitly enabled Observe group-diagnostic acquisition branch in
the current integration; ordinary Live startup does not silently enable
these newly mapped reads.

## Focused verification

The existing producer pipeline suite is extended with genuine privately
sealed parent/member/schedule/projectile/world sources. It checks:

- a complete indexed two-member group with its native representative and
  full member/muzzle evidence becomes an immutable effective-key bundle;
- actual_launch and actual_shot consume it without gun_feedback, produce
  a trajectory and keep the physical gun/muzzle identity empty;
- selected-only collision proof is ignored for a group trajectory;
- epoch/generation/original-expiry and acquisition-lifetime changes reject
  reuse, and no public default constructor can manufacture a bundle;
- missing inherited velocity, unsupported mode and native-default speed
  branch cannot mint one;
- enumeration older than 20 ms and true speed above WE's 3000 m/s limit do
  not impose extra limits on the independently valid native trajectory;
- changing true speed at the final overlap guard rejects composition
  while the already guarded historical core is retained;
- optional parent deadline expiry withdraws the new bundle.

Root owns the configured shared build and focused integration checks.
An independent Temp build was configured under
`D:/Lenovo/Temp/wt-admitted-launch-isolated`; the Release
`wt_launch_producer_source_tests` target built successfully and its executable
passed all 132 synthetic checks (exit 0). The admitted positive fixture
contains one complete indexed two-member group; it is not worst-case
five-member real-time performance evidence. The original five-member,
three-group core/race/timeout cases remain in the same suite. The trajectory
fixture uses the existing valid 1 s display horizon. No live valid independent launch,
screen alignment or physical control response has been accepted in this
increment. Newly mapped fields remain subject to the repository's
same-owner real-read requirement before enabling new functionality.

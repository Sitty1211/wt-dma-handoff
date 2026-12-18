# M4 selected-getter projectile source

2026-12-18. `SelectedLaunchProjectileReader` independently reconstructs the
`.15` `0xe88ae0` projectile inputs for the missing-`0x8001`, complete-`0x18000`
same-local-owner branch audited in
[the native source audit](m4-nonordinary-owner-source-audit.md). It does not
reuse the ordinary candidate list, interleave schedule, launch cache,
`GunFeedbackSnapshot`, or a public selected Boolean. The root owns CMake,
acquisition integration, live acceptance and commit/push. This increment
operated no game, DMA owner or device.

## Exact selected parent and original lease

The only dynamic entry is `poll(Frame, SelectedLaunchContextObservation,
parent_deadline)`. The reader requires the context's private seal, same Memory,
live context-reader connection, original Frame/owner/registry relationship
and original `Frame.started_ns + 100 ms` lease. It recovers a sealed context
copy and retains that exact parent proof. A fresh independently sampled parent
with the same public fields cannot replace it.

The new observation exposes a separate private proof and narrow pure
`sealed_copy(Memory, observation)`, `same_proof` and
`paired_with(Memory, observation, context)` methods. `current(Frame, now)`
checks the sealed values and exact current parent without reading Memory.
The revalidation API rechecks the original context before and after all
captured projectile dependencies. Its Frame overload also checks the original
Frame. Parent and child reader destruction invalidate descendants. No method
renews the original lease.

Each poll or revalidation uses one absolute deadline, at most 3 ms from its
own start and shortened by the caller's original absolute deadline. The limits
are 32 batches, 2304 requests and 65536 requested bytes, including both context
revalidations. The captured local dependency set is bounded to 128 fields and
4096 bytes. No additional time budget is started between stages.

## Ordinal exclusion and element-zero payload

The descriptor is the selected getter gun's `+0x3f0`; lane comes from `+0x678`.
This increment supports lanes 0/1. Other lanes are explicitly unsupported.
The lane stride is `0xa0`. Raw signed count at lane `+0xb0` is bounded by the
host to `0..64`; negative or larger counts are rejected. The `u16 +0x138`
ordinal uses divisor `N >= 2 ? N : 1`. Thus native zero count still selects
index zero through a divisor of one; it does not imply a null element.
Counts below nine use inline `lane+0xb8`; larger supported counts use its
indirect pointer. The reader captures the selected index pointer and element
zero separately.

The selected ordinal element's signed handle uses `element+4`, falling back
to `element+0` only for -1. Its positive/negative special-bank lookup guards
the actual bound, chunk and entry dependencies. A present entry finishes
with `selected_element_special_excluded` after final guards. It grants no
projectile proof and is never called the native-300 speed branch.

Only after that early exclusion is known absent does the reader resolve
**element zero** through the ballistic banks. Resource `+0/+4/+8/+0xc` supplies
drag mode, mass, caliber/order threshold and drag multiplier. Resource `+8`
remains distinct from muzzle speed. The later element-zero special lookup
independently selects `ElementZeroNative300`; otherwise speed is the real
`element_zero+0x20` float times native scale one. Settings `+0xd0` is not used
for this nonordinary same-owner branch. An unreadable lookup is unknown,
never an absent entry or default 300.

Both lookup types implement the native signed-bank split and separate
`n >> 27` chunk / low-27-bit index. Chunks above the conservative host bound
11 are rejected; bank range rejection/null chunk/null entry can establish
special absence only when the consumed inputs are captured and guarded.

## Environment and independent velocity

The raw environment flags implement only the audited full-`0x18000` path:
density uses its three outer gates and does not consume `Unit+0xf10` or the
ordinary auxiliary branch. Gravity uses its outer gates and retains the
actual `1 | settings[0x38]` byte when enabled. The byte is converted to the
public enabled Boolean only by a nonzero comparison. The reader does not
replace that OR with Boolean one or skip the settings dependency.

The three environment numeric values are live reads at `0x7ec1ed0`,
`0x7ec1edc` and `0x7ec1ee0`; no disk/default values replace unavailable reads.
Inherited velocity independently requires the same physics owner,
`vtable+0x80 == module+0x33fe9b0`, and the guarded double3 at physics `+0x1710`.
Each component is narrowed with the existing finite/bounded policy. A known
zero velocity is valid. Unsupported/nonfinite velocity remains invalid and
does not become zero; otherwise complete projectile parameters retain their
own validity.

All descriptor/ordinal/pointer/lookup/resource/speed/flag/environment/physics
and velocity dependencies receive a final byte guard, bracketed by exact
context proof revalidation. A group/weapon switch, registry/slot change or
physics change rejects the original proof rather than updating its identity.

## Immutable anchors and time-step boundary

Thirteen independently hashed `.15` chunks warm one per poll, each read twice.
Seven cover the raw inputs:
the first 1024 and remaining 724 bytes of `0xe88ae0`, shared initializer
`0x34b93f0`, drag conversion `0x34e6320`, velocity getter `0x33fe9b0`, the
shared consumer's velocity narrowing at `0x34b9b3f`, and native-300 constant
`0x72408d0`. The production API exposes no warmup bypass. Synthetic tests
only prime private state; no original executable bytes are committed.

The additional six bind the complete cached-preview clock/delta/step loop,
environment-conversion call, mode-zero coefficient return and the two actual
48 Hz constants. Their exact ranges and arithmetic are recorded in the
[bounded preview-step audit](m4-selected-preview48-audit.md). Only after all
13 chunks and the dynamic source pass does the observation retain
`native_step_hz=48` with explicit
`step_domain=SelectedLaunchStepDomain::NativeCachedPreview`. An unknown or
failed source retains rate zero/domain Unknown. The unrelated 1/96 constant
`0x7240950` is not a code gate. This domain is not an actual entity-projectile
simulation-rate claim, and the existing ordinary reader's 96 Hz policy is
unchanged. No physical muzzle, cache-executed claim or control capability is
created by this model binding.

## Validation

An independent Temp MSVC Release project at
`D:/Lenovo/Temp/wt-selected-projectile-isolated` built and ran the new tests:
**1426 checks passed**, exit 0. The observed logical peak across accepted
fixtures was **27 batches, 128 requests and 1154 requested bytes**, including
context before/after revalidation. This establishes a reachable bounded
synthetic path, not real-machine DMA latency or live source acceptance.

Coverage includes zero/one/two/eight/nine/64 counts, signed/host count bounds,
ordinal modulo, both supported lanes, inline/indirect containers, distinct
selected/zero elements, early special exclusion, later native-300,
positive/negative banks, fallback handles, nonzero chunks, all 64 outer-gate
combinations, raw gravity OR semantics, scale one, independent/zero/unknown
velocity, numeric partial validity, every baseline consumed dependency's
missing read/final race/post-capture change, actual special table/null-entry
dependencies, public/nested tampering, exact-parent substitution, same-Memory,
parent/child lifetime, Frame/lease and absolute-deadline rejection. It uses
genuine sealed context proofs and address-remapped synthetic memory.
Each of the six additional preview-step anchors has a missing/mismatched
warmup check: none can admit dynamic inputs or a step domain before all
required immutable chunks have been verified. The step domain is also part
of the sealed typed-output tampering checks.

No positive live field observation, composite launch admission, screen
alignment or physical response is claimed by these tests. The root's sole
acquisition owner remains responsible for bounded real-read acceptance.

## Root shared integration and real connection

The shared Release product links. Selected projectile 1426, selected world
299 and the existing ordinary bundle 132 directed checks pass (3/3, 0.21s).
Session integrates both new raw readers after the independent context in
explicit Observe/Group mode. All share one borrowed Memory wrapper, the same
original absolute optional deadline and aggregate 128 batches / 4096 requests /
65536 requested bytes; individual 3 ms child limits remain unchanged.

A new 20.143-second single-owner read-only window matched the current .15
build and recorded 519 valid / 4 invalid frames with zero reconnects, render
errors or input reports. Context 4/4, projectile 13/13 and world 26/26 code
chunks passed. The local carrier had state 2 and a false control predicate,
so context was unavailable and neither dynamic descendant was admitted.
No new launch/control capability or screen/hit acceptance is claimed. The
bounded owner exited, raw evidence remains private, and another unchanged
noncontrollable-scene sample is unnecessary.
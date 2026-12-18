# M4 selected-getter actual-group world source

2026-12-18. This increment adds only `wt/selected_launch_world.hpp`,
`src/transport/selected_launch_world.cpp`, its focused regression source and
this handoff. CMake, Session, integration, shared builds, acquisition and
commit/push remain with the root. No game process, native PE function, DMA
connection, input device or configuration was operated here.

## Source and exact parent contract

`SelectedLaunchWorldReader::poll(Frame, context, projectile, parent_deadline)`
consumes the exact sealed `SelectedLaunchContextObservation` and
`SelectedLaunchProjectileObservation`. The projectile must be paired to that
same private context proof on the same Memory and live originating readers.
Public tuple equality, flags or a different successfully sampled context do
not provide that relationship. The representative and resource threshold
come from those sources; no ordinary Candidate, temporary list, schedule,
selected inventory or producer-cache stamp is constructed.

The actual group is the complete context group in original order, with at
most four members and verified owner/group/slot backlinks. The reader
samples every member's applicable `e95f80` gates and, for contributing
members, its full supported `e959d0` pose inputs. `reduce_group` and
`native_group_world::evaluate/assess` provide the existing pure arithmetic.
The context's independently decoded, sealed physics pose supplies owner
world; Unit display position and cached `C+2150/C+2850` are not substituted.

`paired_with`, `same_proof`, `sealed_copy`, `current` and Frame/no-Frame
`revalidate` expose narrow downstream checks. The world proof seals every
published field, per-member fact and math result, the exact two children,
same Memory and reader lifetime. Changing even a mathematically unused
published diagnostic invalidates that observation's seal.

## Actual group sampling

The supported context has missing `0x8001` and complete `0x18000`, so the
guarded owner flags make both native P predicate results false. The reader
verifies the actual method-vtable identity and implements the remaining
ordered gates: `+755`, descriptor integer selection/nonzero, element-zero
ballistic resource, finite resource `+8 >= sealed projectile threshold`,
then `+760`. The signed16 override includes the descriptor bytes and, when
actually consumed, owner auxiliary pointer/byte. With non8001 flags the
`F90&100` branch's final flag conjunction is false; it does not invent a
value for owner `+32d0`.

The bounded descriptor lane and inline/indirect element-zero container,
signed handle fallback, positive/negative ballistic banks, bank limit,
chunk/entry and resource value are sampled and guarded. Failed dependencies
remain unavailable. The temporary-list descriptor `+4a4` filter is neither
read nor applied. No 5% tolerance replaces the actual one-sided resource
comparison.

For each admitted member, zero declared muzzles contribute one computed
pre-muzzle sample. Positive count enumerates all actual indexed 48-byte
transforms, up to four per member. The per-muzzle denominator is retained
across all members, including mixed zero/positive counts. A nonnull stored
default transform, a positive-count mechanism pointer, an out-of-bound
count, invalid pointer or unknown payload rejects availability explicitly;
no virtual mechanism return, stored transform provenance or default pose
is guessed. An empty contributing set cannot mint a world proof.

The local basis's `.03` squared-norm/dot tolerance is an explicit existing
host admission policy. World reference policy is likewise explicit
`{1e-8f,1e-8f,.5f}`. These are not inferred native limits. The math composes
the full world matrix before quaternion conversion and reconstructs the
audited +X direction. The result is an effective group world reference,
not a unique physical muzzle or proof the native producer ran.

## Original interval and bounded work

The world observation retains the Frame's original sample/finish times,
context physics sample time and `Frame.start + 100ms` lease. Neither this
reader nor descendants renew that lease. Its own acquisition/revalidation
deadline is `min(start+3ms, supplied absolute parent deadline)`. It is
therefore usable under the root's existing enclosing owner budget.

Before and after local payload capture the reader revalidates the exact
projectile. Each projectile revalidation checks its exact original context
before/after its own dependencies, thereby covering owner/registry,
selection/group/member/slot and the original 40-byte physics pose over the
world sampling interval. The world also compares every own dependency
before/after. Later world revalidation repeats those transitive parent
checks around its own sealed-dependency reread. Every nested call receives
the same remaining absolute deadline. Final math/proof construction is
checked against that deadline and the original Frame lease.

Acquisition and revalidation use the existing world-class cumulative caps
of 32 batches / 2304 requests / 65536 requested bytes. Own sealed dependency
rereads additionally cap at 256 requests / 16384 bytes. Read ranges and
aggregate budgets are checked before dispatch; incomplete reads, changes
and budget/lease expiration reject availability. The focused maximum
supported synthetic fixture (four members, four muzzles each, consumed
auxiliary branch) measured **19 batches / 350 requests / 7264 bytes**,
including both transitive projectile/context validations. These are wrapper
requests, not a claim about the native backend's transactions or live cost.

There are 26 bounded immutable chunks, warmed one per poll. They reuse the
independently audited .15 group, computed-pose, predicate/integer/lookup and
world-quaternion ranges. The world composition range and four actually
consumed quaternion constants are additionally checked; they are not
assumed immutable merely because the math helper compiled. All 26 hashes
were independently compared to the supplied private .15 PE without
executing it. The extra ranges are:

| RVA / bytes | SHA256 |
| --- | --- |
| `34b98a0` / 671, complete world composition | `fa443b086527898112bc4004b9b1323f4ffb241598b84acc01c6ea52f441216d` |
| `6bbc510` / 16, sign masks | `df141773470ba96aff5d6e9264a0bd638c9c6f3bb7ad30881cf4db943b5dd021` |
| `6bbc504` / 4, half | `d99e58435243d9fef9c88273b8d553b4fba4d0baf8009d29eae74fa99e0d9f57` |
| `6bbc564` / 4, negative one | `c68830a25204a09f8e77aada6bc5807f607cccaaa0ebb2a7122d317584478a8b` |
| `723bdd0` / 4, FLT_MAX | `6048235e823ffe3c303299c2d9ad4cbd9e5ec680a5dc19c9c4eb97538ea6498f` |

No raw PE bytes or live identities are exported. The input PE SHA256 and
arithmetic limits remain those in `m4-native-group-world-math.md` and
`m4-world-quaternion-arithmetic.md`.

## Focused validation and remaining acceptance

An isolated CMake project at
`D:/Lenovo/Temp/wt-selected-world-d7fe432d7f12406b9ff5d0f90bdd6660` compiled the
new reader/test with the real context/projectile readers, pure group/world
math and transport hash implementation. MSVC **19.44 x64 Release**, C++17,
`/W4 /permissive- /utf-8 /fp:strict` passed **299 checks**. No new-source
compiler warning was emitted; the initial full isolated build showed the
pre-existing `memory.cpp` member-shadow warning and MSBuild's Temp-directory
warning. `git diff --check` passed for this increment.

Directed checks cover a complete actual group differing from fallback
group, mixed/default and maximum 16-muzzle contribution, world-composed
rotation, non8001 P=false and irrelevant temporary filter, each member
exclusion, signed16/aux/flags branch distinction, equality/strict resource
threshold, indirect negative bank, explicit unsupported mechanisms/stored
poses/counts, no contributions, own payload/header/gate/resource races,
later group/slot/registry/selector/physics mutation, exact-parent replacement,
typed tampering, wrong Memory, original lease/Frame, expired deadline, slow
nested reads, failed reads, immutable rejection and originating-reader
lifetime. The rotated positive case retains an invalid speed while proving
the independent threshold/world input path. Its projectile child now names
the separately verified NativeCachedPreview 48 Hz domain; the world reader
does not require or choose that integration domain. The test's immutable
projectile preparation count was updated from 7 to 13 for that separate
projectile increment, with the same 299 world checks passing.

This increment does not choose a launch integration step or require one for
world-source availability. It does not create a composite launch bundle,
capability, actual launch velocity, native-cache update eligibility,
activation or device permission. Live positive acceptance remains with the
root's sole existing DMA owner and original acquisition bounds. Native
MXCSR/FTZ/DAZ and exhaustive compiled bit parity remain unobserved, as in the
existing pure math handoff. No shared build, commit or push was performed
by this agent.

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
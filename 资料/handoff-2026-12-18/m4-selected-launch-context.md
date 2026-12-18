# M4 independent selected18000 launch context

`SelectedLaunchContextReader` now independently captures the `.15` simple selected-getter context from the Frame original-local identity. A populated `LaunchReport`, cache owner or launch cache is not required. This is the first implementation of the selected-getter context described in [the nonordinary audit](m4-nonordinary-owner-source-audit.md). It establishes the selected representative, its actual group/member/slot bindings and the local physics pose; it does not yet establish a projectile, reduced group launch, physical active muzzle or control feedback.

Only `include/wt/selected_launch_context.hpp`, `src/transport/selected_launch_context.cpp`, `tests/selected_launch_context_tests.cpp` and this document were added by this pass. Existing readers, Session and CMake files were not changed. The root owns integration, the shared build, the sole acquisition owner and commit/push. No DMA, process or device was operated, and no runtime configuration was changed.

The root separately reported a prior real `.15` owner-mask observation of `0x18000`, labelled `selected_18000`, with inactive activation and zero input. That report motivates this source branch but is **not** a live acceptance result for this new reader. This pass only read the supplied PE from disk and used address-remapped synthetic test memory.

## API and independent source scope

```cpp
SelectedLaunchContextReader(Memory&, uint64_t module_base, BuildVersion);
SelectedLaunchContextObservation poll(const Frame&, uint64_t parent_deadline_ns=0);
static bool current(const Frame&, const SelectedLaunchContextObservation&, uint64_t now);
static optional<SelectedLaunchContextObservation> sealed_copy(Memory&, const SelectedLaunchContextObservation&);
static bool same_proof(const SelectedLaunchContextObservation&, const SelectedLaunchContextObservation&);
static SelectedLaunchContextRevalidation revalidate(Memory&, const Frame&,
    const SelectedLaunchContextObservation&, uint64_t parent_deadline_ns=0);
static SelectedLaunchContextRevalidation revalidate(Memory&,
    const SelectedLaunchContextObservation&, uint64_t parent_deadline_ns=0);
```

The reader borrows the existing acquisition owner's Memory and must be constructed anew on each bind. `poll` first verifies one immutable code chunk per call; no dynamic source read is accepted before all four chunks match. It has no production code-proof switch or native getter execution. The test-only friend can prime code state solely in the synthetic regression translation unit.

The observation preserves owner, Frame sequence/epoch/generation/build, original carrier start/finish, read/pose/guard times, original lease and bounded read counters. It captures distinct game/control/Unit/manager/physics identities, group range and selected record/list, complete supported group membership, selected representative and slot, availability/ammo, consumed mode/context/selector inputs, physics virtual identity/raw pose and the shared native float world transform.

There is no `GunFeedbackSnapshot`, `GunGroupInventoryObservation`, ordinary schedule, candidate insertion list or `LaunchState` in the API. `context_ready` means this independent context passed its complete guard; it conveys no input or solver permission. The result does not claim the native cache initializer executed.

## Exact supported getter subset

The initial root capture verifies that the unique active Frame local identity equals both `module+0x804dda8` original-local and `module+0x804ddb0` candidate. It verifies the `.15` Unit vtable, Unit id/registry slot, full registry header, raw native identity/state and original game root. Candidate/original divergence is rejected rather than extended to another actor.

F94 must be missing the full `0x8001` mask and have the complete `0x18000` mask. Only `F94 & 0x18001` is exposed. The raw owner-state gate conservatively rejects `F90 & 0x1000014`, including its native state-fallback bit; this first subset admits fallback selection only when the requested group is negative.

The full getter's earlier selector work is explicitly closed:

- `U+0x58 & 0x02` must be zero. Native `0x5526e6` then jumps past the `U+0x25b0`/type-23/`U+0x4080` special prebranch. A set `0x02` flag reports `selector_prebranch_unsupported`; no virtual branch is guessed.
- The raw game context `[game+0x410]` and its `+0x5e9` byte, together with alternate-root `module+0x8022460` and its `+0x60` byte when consumed, must establish the direct `[game+0x400]+0x488` mode path in both getter and selector. The alternate virtual-mode branch is rejected. A nonzero context byte correctly bypasses an allocated/active alternate root; unused alternate bytes are not read.
- Mode 24 is rejected, so its manager-special and linked-parent branches are not evaluated. The normal requested `U+0x2c70`, falling back to `U+0x2c48` only when negative, is then the native selector result for this subset. A type-23 group alone does not force rejection when its actual earlier branch has already been excluded.
- The representative is the first pointer of that actual selected group. Its `.15` gun vtable, owner, signed group and slot must match. The availability bit at `gun+0x4f8` for ammo byte `gun+0x679` must be set, with ammo less than eight. Otherwise `replacement_getter_unsupported` is returned rather than assuming a replacement pointer.

Manager owner `+0x278`, bounded group range `+0x368/+0x370`, slots `+0x1e0/+0x1f0`, each group member's owner/group/slot, unique member/slot identities and every slot `+0x10` backlink are guarded. Top groups/slots are capped at 64 and the actual group at four members. All actual group members must currently use the established ordinary gun vtable; other native member families remain unsupported. Those membership limits are conservative host scope, not newly asserted engine maxima.

This independent context is narrower than the complete `0xe88ae0` initializer: its descriptor ordinal-selected early special exclusion, element-zero resource/speed, environment and group reduction remain downstream work. It also does not prove the caller's separate `0x113da80/0x113dc80` execution prechecks. Neither limitation is silently represented by an ordinary producer/schedule proof.

## Physics, guards and exact parent links

Physics comes directly from the same Unit `+0xc88`. Its virtual `+0x58` must match `.15` `module+0x33fe970`. The 40-byte record at `physics+0x2d70` is captured, decoded with existing `native_pose::decode`, and included in the final byte-equality guard with every other consumed source dependency. Zero-quaternion native handling and numeric bounds come from that shared helper. No inherited velocity, physical muzzle or composed group launch is manufactured from this body-world pose.

The original lease is always `Frame.started_ns + 100 ms`, with saturating arithmetic. A downstream read never renews it. Dynamic work uses the earlier of its own 3 ms cooperative deadline and the supplied original parent deadline, at most 12 batches / 128 requests / 8192 requested bytes. The maximum currently supported four-member path is within those bounds; revalidation is one batch capped at 64 requests / 4096 bytes. A late in-flight read completes and then withdraws the observation. `read_deadline_ns` records the completed acquisition work limit; it does not replace or shorten the separate original Frame lease after acquisition.

Every accepted typed field, raw pose and derived transform is sealed in a private proof, along with the exact Memory instance, current connection lifetime and raw captured dependency bytes. Failures clear usable selected/member/pose data and all readiness bits. `current` additionally matches the current Frame/registry/local identity and original interval. `sealed_copy` checks same Memory, live proof, all typed fields and original lease without constructing a Frame. `same_proof` requires exact private-parent identity and unchanged fields on both copies, a live connection and unexpired original lease. Independently sampled contexts cannot replace one another merely because public tuples match.

Both revalidation overloads reread every original root/registry/selector/manager/group/member/slot/physics dependency, including raw state and availability, on the same Memory connection. The Frame overload first requires `current`; the overload without a Frame uses the original private carrier evidence and performs no synthetic Frame construction. Downstream projectile/world readers must still match their real Frame and retain this exact parent, and must bracket their payload with original-context revalidation. These narrow interfaces permit reuse without expanding friendship or forging a selected inventory/dummy schedule.

## Immutable evidence and validation

The code chunks reuse existing `weapon_layout.hpp` constants: `gun26315_anchors[0/1]` for `0x533c70` (440 bytes) and `0x5526e0` (818 bytes), and `launch26315_anchors[0/1]` for physics getter `0x33fe970` (112 bytes) and pose converter `0x5763d0` (418 bytes). Each live chunk is read twice and SHA256 checked independently. All four shared hashes were also recalculated against the supplied local PE and matched; no original bytes were committed. The disk PE identity is the same SHA256 recorded in the native audit.

An isolated temporary build, separate from the product build, used MSVC 19.44 x64 Release with `/W4 /permissive- /utf-8 /fp:strict` and passed **617 checks**. The new context/test code emitted no compiler warning; full Memory retains its existing C4458 warning, and MSBuild reports its usual temporary-directory warning.

Directed checks cover the actual four-member representative/slot round trip, absence of any launch-cache/feedback prerequisite or cache address read, requested/fallback and mode/context branches, selector prebranch/replacement rejection, mask distinctions, unrelated flags, all captured dependency final races and later proof mutations, missing initial/final reads, in-buffer F94 mutation, raw pose validity/zero quaternion, every public field's seal, exact-parent versus independent sample, same-Memory/lifetime/Frame identity rejection, parent deadline and original lease failure. `git diff --check` passed.

Root integration can add `selected_launch_context.cpp` to the existing acquisition library and the regression executable to CMake; the source links the existing `native_pose` implementation in `wt_aim_math` plus Memory/crypto dependencies already present. Those integration files were intentionally left to the root. Positive dynamic context acceptance, selected descriptor/projectile/world closure and a complete admitted launch remain pending; no new control source is enabled by this increment.

## Root integration and bounded connection

The shared Release context suite also passed 617 checks (0.07 seconds) and the
product linked. Session now observes this independent source in the existing
explicit Observe/Group turn under its original absolute optional deadline.
Preparation and source rejection do not depend on the ordinary producer
branch being admitted; this reader establishes its own owner/getter proof.
Address-free JSON retains original Frame/times/lease and the exact rejection.

A first 20.180-second window recorded 497 valid / 2 invalid frames but the
ordinary actor roots changed, so the initial branch-gated integration never
called this independent reader. That scheduling dependency was removed.
A separate bounded follow-up verified the four context code chunks, then
reported `local_identity_unavailable` in the observed scene. It did not admit
a context or manufacture a selected gun/physics observation. Complete live
context/projectile/world acceptance therefore remains pending. Both runs
used the unique existing DMA runtime and zero input; raw captures are private.

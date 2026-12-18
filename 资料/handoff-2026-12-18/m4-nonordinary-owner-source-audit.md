# M4 .15 nonordinary owner source audit

The next source gap is a different native representative-selection branch, not just an overly narrow flags check. In the native caller, a Unit missing the complete `0x8001` mask can reach `0xe88ae0` only when its `0x18000` mask is complete. That function obtains its representative through the Unit selected-gun getter. It does **not** use `0xe86fa0`'s filtered, deduplicated, time-interleaved candidate list. Removing `producer_owner_branch_unsupported` and passing such a Unit through the existing ordinary pipeline would therefore misidentify the actual native source.

This is a read-only static audit. Only this document was added. The root retains exclusive ownership of acquisition, world-source corrections, builds, integration and commit/push. No native function, process, DMA owner or device was operated. The existing local modifications were left intact.

Evidence is the supplied `.15` PE, read without execution using local pefile/Capstone: `D:/Lenovo/Downloads/aces (3).exe`, SHA256 `a9e6be91cc98a023a19be1107563fd08abfbc0aef27ed71bf545b6052747028b`, image base `0x140000000`. Addresses below are RVAs. No original executable bytes or live identities are included. The root's latest bounded observation reached `producer_owner_branch_unsupported`; this audit did not read its exact live flags. That rejection alone cannot establish the complete `0x18000` mask or a gameplay family.

## Native caller classification

The caller is `0xe84190..0xe84762`. Its candidate Unit U comes from `module+0x804ddb0` at `0xe8428c`; control C is the distinct `[game+0x400]` object. Existing caller context/state conditions precede this classification.

| Unit `F94 = u32(U+0x94)` | Caller source path |
| --- | --- |
| `(F94 & 0x8001) == 0x8001` | Ordinary branch; its later path calls `0xe86fa0` at `0xe845cb`. |
| Missing at least one `0x8001` bit, but `(F94 & 0x18000) == 0x18000` | Selected-getter path below. |
| Missing at least one bit in each mask | Jumps to `0xe84653`, skipping these launch-cache update paths. Do not label this a known independent launch family. |

At `0xe8440b..0xe84455`, the selected-getter path performs:

```text
require full 0x18000 mask
precheck_group = 0x113da80(U)
precheck_member_index = 0x113dc80(U, precheck_group, 0)
if precheck_member_index < 0: skip
0xe88ae0(C, U)
if [C+0x2850] == null: skip
0xe87da0(C, U, dt)
```

The precheck group/member is an execution condition, **not** the selected representative returned inside `0xe88ae0`. Native cache execution/freshness must also remain separate from reconstructing coherent independent source inputs. Neither a scene label nor defined input expressions proves the complete caller predicate. Preserve the existing `native_cache_update_eligible=false` contract unless that predicate is independently established.

`0xe86fa0` itself does not reject nonordinary flags at entry; it still reads the manager/groups and constructs its ordinary candidate list. This makes its expressions evaluable as a hypothetical diagnostic under other flags. It does not make that list the source the caller actually selects for this branch.

## Selected-getter source in 0xe88ae0

`0xe88ae0..0xe891b4` is 1748 bytes. Its initial gun comes from Unit virtual `+0x320`, whose disk Unit-vtable entry at `module+0x6cd9130+0x320` points to `module+0x533c70`. The native path requires a nonnull gun of vtable `module+0x6cf3970` and a nonnull physics owner `[U+0xc88]`. A host reader must reproduce a verified getter branch; it must never invoke the native getter or substitute a fabricated selected-gun observation.

The existing selected-getter analysis is reusable, with its original branch limits:

- Manager is `[U+0x1038]`, with 24-byte group records rooted at `manager+0x368`.
- The mode-24 branch can use the first pointer at `manager+0x5a8` when `manager+0x5b8` is nonzero.
- Replay/alternate context affects mode resolution through `game+0x410+0x5e9`, alternate-root `+0x60`, `U+0x4070+0x1bbc`, control `+0x2e0/+0x2f0`, and a mode-object virtual `+0x18` call.
- The normal path calls `0x5526e0(U,true)`. Requested `U+0x2c70` and fallback `U+0x2c48` are only parts of that selector; earlier mode, parent and linked branches cannot be silently omitted.
- The group's first gun can be replaced through availability/ammo conditions involving `gun+0x4f8`, `gun+0x679` and matching slot `+0x152`.

An initial host increment should support only an explicitly established simple getter branch and reject unknown virtual-mode/linked branches. It should not assume `U+0x2c70` is the selected group.

### Descriptor ordinal gate and element-zero payload are different

Let D be `[gun+0x3f0]`, lane be `0xa0 * u8(gun+0x678)`, and N be the raw 32-bit field `[D+lane+0xb0]`. At `0xe88c49..0xe88c87`:

```text
ordinal = u16(D+lane+0x138)
divisor = signed(N) >= 2 ? N : 1
j = ordinal % divisor
container = unsigned(N) < 9 ? D+lane+0xb8 : [D+lane+0xb8]
selected_element = u64(container + 8*j)
require selected_element != null
```

The native signed divisor comparison and unsigned inline/indirect comparison use the same field. A host must bound and validate N, the resulting index, descriptor/lane arithmetic and payload ranges; negative/unsupported counts or failed reads are not known absence. The native zero-count divisor is one, not zero. Do not infer a separate container tag or invoke a modulo operation with zero.

The selected element supplies a signed handle from `element+4`, falling back to `element+0` when the first handle is `-1`. Its early special-bank lookup uses positive `module+0x80392c8` or negative `module+0x8039330`:

```text
n = unsigned(handle) & 0x7fffffff
chunk = n >> 27
index = unsigned(handle) & 0x07ffffff
require n < u32(bank+0x60) and index < (0x80 << chunk)
then inspect nonnull chunk pointer and entry pointer
```

At `0xe88cf2..0xe88cf7`, a **present special entry causes the native reset path**. This early selected-element gate does not mean `NativeDefault300`. A failed dependency must remain unknown; native range rejection/null entries can mean known absence only after their actual consumed inputs have been read and guarded.

Later, `0xe88db8..0xe88e52` resolves the ballistic resource from **container[0]**, independently of j, using the existing ballistic banks `module+0x802f428` / `module+0x802f490`. The resource is stored at `C+0x2850`. Its `+8` float is the caliber/order threshold, not speed. The resource's drag mode, mass, caliber and drag multiplier remain the existing `+0/+4/+8/+0xc` payload.

At `0xe88e66`, the function reads the actual signed group index from `gun+0x10`. It indexes that group's record under `[U+0x1038]+0x368`, passes the **whole actual group** and resource `+8` threshold to the same `0xe95f80` reduction at `0xe88e91`, and then passes the local group result to `0x34b93f0`. There is no temporary all-group candidate insertion list, clock quantization, first-entry predicate or interleave representative selection here. Existing schedule proofs cannot be fabricated to represent this path.

The cache comparison at `0xe88cfd..0xe88db2` can return early when the cached physics/resource match. An independent source should reconstruct and guard the direct inputs; it must not require a previously populated `C+0x2150`/`C+0x2850` cache to become a valid source.

### Actual speed

Both producers start with native scale `1.0f`. Settings `+0xd0` is selected only when the gun owner equals the nonnull original-local Unit and that Unit has the complete `0x8001` mask. Thus a same-Unit nonordinary source retains **native scale 1.0**, rather than requiring or applying the ordinary settings speed scale.

The later speed calculation independently inspects **element zero** in the special banks: a present entry selects native `300.0f`; otherwise speed is `float(element_zero+0x20) * scale`. This is distinct from the earlier selected-element special exclusion. When j differs from zero, the early gate and later speed lookup can inspect different elements. Never substitute 300 for a failed lookup or use resource `+8` as muzzle speed.

### Environment: corrected density branch

Let K=`[module+0x804dc80]`, S=`[module+0x804b368]`, A=`u8(module+0x8055830)` and B=`u8(module+0x8055831)`.

```text
density_outer = A==0 && u8(K+0x2f09)==0 && u8(S+0x64)==0
gravity_outer = B==0 && u8(K+0x2f0a)==0 && u8(S+0x65)==0
```

These are short-circuit paths with guarded consumed pointers/bytes. An unreadable K or S is not a zero setting. The actual missing-`0x8001`, full-`0x18000` caller branch simplifies, as Boolean enabling conditions, to:

```text
density_enabled = density_outer
gravity_enabled = gravity_outer
```

In particular, density does **not** require `U+0xf10` or its auxiliary `+0x1d8` byte in that branch. At `0xe88fec`, CL is set to one; `0xe8903a..0xe89041` jumps directly to the density finish when the `0x18000` mask is complete. This corrects the earlier proposed density-aux simplification.

For completeness, a standalone nonordinary expression with an incomplete `0x18000` mask keeps density true when `F90 & 0x100` is nonzero; otherwise it becomes `aux!=null && !(u8(aux+0x1d8)&0x80)`, with aux=`[U+0xf10]`. This is not the actual selected caller path. Its gravity expression, inside the outer gates, is `full_0x18000 || S[0x38]!=0`; the `S+0x35` contribution is zero for nonordinary flags. The native gravity byte is formed by bitwise OR, including `S+0x38` even when the mask already supplies one. Preserve that consumed dependency and byte semantics if claiming exact raw reproduction; the Boolean enable result above only asserts nonzero.

Environment numeric sources remain the separately guarded gravity/density/height fields already described in [projectile source](m4-independent-projectile-source.md). Existing ordinary-owner environment code rejects nonordinary flags and cannot be made correct merely by deleting that rejection.

## Shared physics and distinct preview compensation

At `0xe8911d`, the alternate initializer supplies `[U+0xc88]` to the same `0x34b93f0`. No flag-selected alternate initializer physics offset was found. The current independently bound physics pose and inherited velocity therefore remain reusable under their existing immutable/source proofs:

- Physics virtual `+0x58` must match `module+0x33fe970`; pose is the 40-byte double-position/float-quaternion record at physics `+0x2d70`.
- Physics virtual `+0x80` must match `module+0x33fe9b0`; inherited velocity is the double3 at physics `+0x1710`, narrowed by the native path. Unavailable velocity remains unknown, not zero.
- The actual group's local reduction precedes physics-world composition and full world-matrix quaternion conversion, with +X launch forward as established by the [world audit](m4-world-forward-native-audit.md). Keep the root's current arithmetic corrections authoritative.

`0xe87da0` is a later cached trajectory/preview update, beginning with `[C+0x2150] == [U+0xc88]`. Its distinct lead/compensation velocity branches include ordinary `U+0xc80` double3 `+0x15b0`, or, for an active nonordinary/full-`0x18000` state, `U+0x25dc` float3 when `U+0x58==1`, otherwise `[U+0x2160]+0x5c` float3 with a native zero fallback when that pointer is null. Other flags can select zero. These are **preview compensation**, not replacements for initializer inherited physics velocity `+0x1710`. A later target-actor virtual `+0x88` read has yet another role. Do not merge these velocity identities.

## Caller prechecks are not representative selection

`0x113da80` scans manager groups 0/1/2 for a member whose vtable differs from `module+0x6cf4230`. Later branches use `(~F94 & 0x18020)==0`, local membership keys involving `+0xa24/+0xf18/+0x88`, fallback `U+0x4f40`, manager records around `+0x380/+0x390`, or groups beginning at 19 when at least 20 records exist. Those branches need their own consumed-input proof if caller execution eligibility is ever claimed. The exact excluded vtable does not establish a gameplay-family name.

`0x113dc80(U, group, 0)` scans that group's member pointers and returns the first index whose vtable differs from `module+0x6cf4230`, or -1. A host must enforce manager/top-group/member bounds even where the native code's bounds are weak. Neither helper's first acceptable member establishes the gun later returned by virtual `+0x320`.

## Smallest next implementation and acceptance boundary

First expose guarded raw `F90/F94` and a branch classification without weakening existing source rejection. Only the missing-`0x8001`, complete-`0x18000` case has the alternate caller path identified here. Keep all other unimplemented cases unknown and preserve the ordinary all-group/interleave pipeline unchanged.

Then add a separately sealed selected-getter source for an actually established supported getter branch. Its source proof must bind the original Frame, same Memory connection and original deadline, with before/after and later proof revalidation of every consumed dependency:

1. Build/immutable anchors; game/global candidate and original-local roots; exact Unit address/id/slot/registry entry; state/raw flags and context bytes. Initially require candidate U, original-local U and the Frame local identity to coincide, rather than extending remote/alternate actor support by inference.
2. Distinct C, U, manager and physics identities; manager owner backlink; bounded group begin/end; bounded slot table; getter branch inputs and selected gun. Verify gun vtable, owner, signed actual group/slot, membership in that actual group and the slot-to-gun backlink. Selection pointer equality alone is insufficient.
3. Descriptor/lane/count/ordinal/container, selected element j and its early special lookup, element zero and its ballistic resource/special-speed lookups, including bank bounds/chunk/entry dependencies. Seal the difference between selected element j and element zero explicitly.
4. The actual group's complete contributing membership, per-member native admission/pose fields, resource threshold, full supported muzzle inputs and final group reduction. Reuse existing group math and ordinary supported pose kernels; do not turn unsupported mechanism/stored-transform provenance into defaults.
5. Native speed branch/scale, consumed environment gates/numerics, physics virtual identity/pose/velocity, and final source guard. A group/source change or weapon switch must invalidate the original observation and all descendants. Partial projectile/world fields retain their own validity; no composite launch capability follows from partial success.

The source-kind/type and private parent proof must identify selected-getter semantics. The ordinary member/schedule/projectile/world proof chain currently encodes a different representative contract; public tuple equality, synthetic producer groups or a dummy ordinary schedule cannot bridge it. Consumers should require the exact sealed selected parent rather than a supplied `selected=true` flag. The original 100 ms Frame lease must not be renewed by downstream reads. Native cache update, active physical muzzle, control activation and device-send permission remain separate claims.

Meaningful implementation checks should include all three mask classifications; normal/unsupported getter branches; j=0 versus j!=0; inline/indirect and boundary counts; early special exclusion versus later native-300; positive/negative banks and failed/raced lookups; actual-group reduction despite a different precheck group; nonordinary scale one; the corrected density branch; exact-parent substitution, same-Memory/lifetime/lease failure; and per-event weapon/source/registry/slot/physics mutations. Positive live acceptance still requires the root's single existing acquisition owner. This document adds no implementation, synthetic acceptance result or device authorization.

## Reproducible bounded disk hashes

| RVA / bytes / role | SHA256 |
| --- | --- |
| `0xe8431e`, 289 / owner mask dispatch | `09274547aa54e60dbc279787d7ceba7262597880528b04e4dfc19155d0edee4b` |
| `0xe8440b`, 79 / alternate prechecks and calls | `5ca453b4bbe2ea4b0ea0a857ccb9424585c5cdba881b6149fe0ed7afe307e447` |
| `0xe88ae0`, 1748 / full alternate initializer | `7995412a7a8ca659df77ca5496f547d4e9de7afb791a5d9ed198dacd951bc3d5` |
| `0xe88ae0`, 1024 / first bounded initializer chunk | `f7a244ae07f2cd8a37d6772f0344f61101cdf1ff03b0767fce600d3354173666` |
| `0xe88ee0`, 724 / remaining bounded chunk | `76aeca507fb935482c7745b6f6c4a811de4f76949858dc5743f55b3fe23bd134` |
| `0xe88ae0`, 72 / virtual getter and initial rejection | `4162ec9027b1a6e5520ab069ef7931d8c316f61e78b0370620c7cf19ebc3e0f3` |
| `0xe88c22`, 219 / descriptor ordinal and early special exclusion | `832e62c15f8f0a66241920d53cf5e1fc534bf3a02b107eb2c2b1b55b4481fc70` |
| `0xe88e52`, 68 / resource threshold and actual-group reduction | `3e8f87d1c4ecd9937283c9fa1e9778e33b3c445496ad4b537f0f05d1cddaf707` |
| `0xe88e96`, 239 / speed scale and element-zero speed branch | `56647e0257a8727025acdfa01773c8c11652841aab70137c9dceeb38c9e65680` |
| `0xe88f85`, 262 / complete environment flag branches | `92f3893d07cd71ddcad749e9490e8d24b98bd7f6c212b55b3828c27334eb1c80` |
| `0xe8910f`, 165 / physics initializer and tail | `eb6a707adbfa6ff76d19a07fcb57b9040577ba8c8e25039ec70534bcd6244805` |
| `0x113da80`, 506 / precheck group selector | `9b0ae7ff574865beffd6f0ee459a6f478ef523ec9afc0e544e28d089db031c5a` |
| `0x113dc80`, 101 / precheck member scan | `726195ca8f21091c59fd9059d7fcf18009ca651d966fe155145a1ba471ecccb1` |
| `0x6cd9450`, 8 / Unit virtual +0x320 implementation pointer | `76ef17d789698299d12536cef0d6ded43c3fefd17a58093dc0d773b9908c35bf` |
| `0xe87f79`, 196 / preview compensation owner branches | `b8e8dfd3aea2c082e766b988724de78954252e812ceac4acfd3756cf5e63894e` |

These are disk RVA-mapped ranges and do not replace live immutable verification. Existing getter, selector, group-reduction and physics anchors remain independently required. Document validation is `git diff --check`; no shared build or existing-code test is needed for this audit-only increment.

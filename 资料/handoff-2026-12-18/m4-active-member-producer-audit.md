# M4 .15 launch-cache producer: offline audit

2026-12-18 semantic correction: references below to resource `+8` as speed are superseded. The native resource copy maps that float to the caliber field, not muzzle speed. The sampled offsets, ordering/filter operations and hashes remain unchanged. Current code uses `resource_order_value` without m/s units; see [independent projectile-field audit](m4-independent-projectile-fields-next.md).


Date: 2026-12-18. Initial repository inspection was at `6f35dd0485143a9b01442ca5880c0d03b09f76ec`; the follow-up static pass below was at `904766759f05c6b5bdb1d69624562b3cf06d83fc` (clean at each entry). Each audit pass changes this document only. No game EXE execution, DMA/KMBox connection, acquisition-owner change, build, test, commit or push was performed by this audit.

## Result and admission boundary

The .15 launch-cache producer, its interleave configuration writer, clock-selection branches, temporary member selector and gun-slot consumer have now been read directly from the supplied disk PE. The old `e86e36..e86e5d` comment in `gun_selection.cpp` identifies .9 code, not .15 code.

This does **not** close the live active-member binding. The producer's selected temporary-list entry is a representative for projectile-resource/group computation; the cache pointer is a projectile resource, and a later helper aggregates a group transform. Neither the cache pointer nor a clock modulo the selected group's original member count proves an individual physical barrel. Keep `multi_gun_cache_source_unbound` and incomplete-group capability gates in place.

## PE identity and existing material reused

| Item | Direct disk result |
| --- | --- |
| .15 file | `D:/Lenovo/Downloads/aces (3).exe`, 138356816 bytes |
| SHA256 | `a9e6be91cc98a023a19be1107563fd08abfbc0aef27ed71bf545b6052747028b` |
| PE machine / timestamp | `0x8664` / `1797497316` |
| ImageBase / SizeOfImage | `0x140000000` / `0x874e000` (141877248) |
| VERSIONINFO | `2.63.0.15` |
| Profile comparison | All identity fields above match `wt-dma/config/aces-2.63.0.15.json` |
| .9 comparator | `D:/Lenovo/Downloads/aces (1).exe`, SHA256 `ca2c5ed265d7c1227b3d304b670de97b26b6426f7a8f24f2cacd95904e163789`; matches .9 profile |

Reused the local `D:/CodexWork/wt-263-adaptation/launch-chunks.json`, `analyze_core.py`, `find_launch.py` and `match_launch_chunks.py` as historical navigation evidence. `analyze_core.py` explicitly loads `aces (1).exe` as its new image: its `e86e36` result is therefore .9 evidence. Existing local `pefile` and Capstone were sufficient; no installation or network lookup was used. This audit independently decoded .15 bytes and used PE exception-directory boundaries where the requested address actually lay inside a record. The leaf gate at `0xe83850` has no enclosing exception record and was decoded from its direct call target through its returns; the preceding exception record must not be assigned to it.

## Directly read .15 chain

All addresses below are RVAs. `C` denotes the producer's RCX control object; `U` denotes its RDX Unit. These are argument roles read from the function, not new live bindings.

1. The only direct `E8` call found to the producer is `0xe845cb`, inside exception-directory range `[0xe84190,0xe84762)`. It passes `RSI` as C and `R14` as U, then checks `C+0x2850` at `0xe845d0`. The producer itself is `[0xe86fa0,0xe87d9f)`; it saves U in RDI and C in RSI and loads the manager from `U+0x1038` at `0xe86fce`.
2. A temporary pointer/count vector starts zeroed at stack `+0x50/+0x58`. Group records come from `manager+0x368`, with stride 24, member pointer at `+0` and count at `+8`.
3. If `C+0xd36 == 1`, signed `manager+0x334` controls which records enter the list: values `<=2` use that indexed record (`0xe86fe6..0xe8702b`); value 3 uses groups 1 and 0 only when `U+0xee3 & 8` (`0xe8711e..0xe871a2`); the remaining branch feeds groups 1, 2 and 0. If `C+0xd36 != 1`, it also feeds groups 1, 2 and 0 (`0xe87030..0xe870e7`). These are the actual branches, not a claim that negative/corrupt selectors are admissible.
4. Each nonempty input is passed to `0xe95c30`, not copied verbatim. This helper calls `gun.vtable+0xd0` with `DL=1` (`0xe95cc6..0xe95cd3`), requires the .15 gun vtable `0x6cf3970`, and requires `abs(float[gun_descriptor+0x4a4]) < 2^-23` (`0xe95ceb..0xe95d00`). It resolves a descriptor selected by byte `gun+0x678`, then a signed resource handle (`+4`, falling back to `+0` when -1) through banks `0x802f428/0x802f490`. It orders by resource float `+8` descending and suppresses a candidate when the distance to its preceding entry is at most `candidate_value * 0.05` (`0xe95df2`, `0xe95e97..0xe95eaa`; constant `0x6be3060`). Distinct physical guns with equal/near values need not remain distinct entries.
5. If the filtered count is zero, the producer takes its cache-reset path at `0xe87358`. Otherwise, at `0xe870fb`, interval `<=0` takes the first temporary entry; a positive interval also takes that first entry when the gate `0xe83850(C)` returns true (`0xe87107..0xe87119`). Only the remaining branch time-selects an entry.
6. The time-selection block is `.15 0xe872c6..0xe872ed`: load a double clock, convert to float, divide by float interval, `ROUNDSS imm=9` (floor with suppressed exceptions), `CVTTSS2SI EAX`, unsigned `DIV EBX`, then choose `temporary_list[remainder]`. The divisor is the **filtered temporary count**, not selected-group membership count. Preserving float rounding and the signed-conversion/unsigned-division boundary matters; finite/range admission remains necessary.

### Interval and clock

`0x7ec2820` is the mutable float configuration `cannonsInterleaveInterval`, established from two independent writer sites:

- `0xfd1470` prepares default `-1.0`; `0xfd1478` references string `0x779826b`; `0xfd1487` calls the configuration float reader and `0xfd148c` stores its result to `0x7ec2820`.
- `0x34b37e5` reads the existing value as fallback; `0x34b37f3` references the same string; `0x34b3802/0x34b3807` read and store an override. Adjacent `turretsInterleaveInterval` is a separate field at `0x7ec2824`.

The disk initializer is `-1.0`. **That is not the current game's live interval.** Its writer is evidence of configurability, not a live-value measurement.

At `0xe871a7..0xe871df`, the producer loads game root from `0x804bd38` and the alternate/replay root from `0x8022460`. A nonnull alternate root with both bytes `0x8036c3b` and `0x8036c3c` zero selects double `[alternate+0x70]`. Otherwise `0xe8729f..0xe872c0` selects double `[game_context+0x638]` when `[game+0x410]` is nonnull and its byte `+0x5e9` equals 1; the final fallback is double `[game+0x2e0]`. These exact load/type/branch facts are static evidence; the semantic names and live admissibility of the two global flags have not been established here.

The first-entry gate `0xe83850..0xe838ee` reads game `+0xf3`, candidate root `0x804ddb0` and candidate state `+0xf08`, then control `+0x488`, a jump table at `0x725dc1c`, and in some branches candidate remote-control `+0xf98/+0x2de`, control `+0x484/+0x2f0/+0x2e0`, or control byte `+0x98`. It is not valid to replace this entire predicate with `mode != 24`.

### Cache resource, group pose and slot identity are different proofs

After choosing a temporary gun into RBX at `0xe872ed`, the producer resolves its descriptor/handle through the resource banks and writes the resulting resource pointer to `C+0x2850` at `0xe8765a`. It does **not** store RBX there. Resources can be shared, so resource-pointer equality does not identify a gun. The early-return path at `0xe87562..0xe875bc` also compares that cached resource and a squared difference against `0.01`; sampling a matching pointer alone does not establish a new producer update.

At `0xe8766e..0xe876a2`, the producer reads the chosen gun's signed group field `gun+0x10`, fetches the **whole group**, and passes it plus resource float `+8` to `0xe95f80`. That helper loops through the group and, for accumulated sample count >1, divides accumulated values by the count and normalizes directions (`0xe962a0..0xe96312`), including averaged translation outputs at `0xe96455..0xe96474`. Its result is copied to `C+0xdd0/+0xde0/+0xdf0`. The follow-up below establishes that this denominator counts muzzle/default samples, not admitted guns. This is direct evidence of a group-derived pose; it does not establish a physical selected-muzzle transform or complete firing-group semantics.

The separate ordinary selected-gun getter `0x533c70` calls selector `0x5526e0` at `0x533d1a`, indexes the selected group's 24-byte record, and reads its **first gun** at `0x533d4f/0x533d52`. The selector has `U+0x2c70` requested and `U+0x2c48` fallback branches (`0x5527c1`, `0x552802`, `0x5529f1`, `0x552a05`). This chain must not be conflated with the producer's aggregated/interleaved list.

An independently decoded gun transform consumer binds the slot calculation: `0x15ac069` reads `gun+8` owner; `0x15ac06d` reads owner `+0x1038`; `0x15ac07d` reads `gun+0x24`; `0x15ac080/0x15ac087` compute `[manager+0x1e0] + slot*0x2a0`; `0x15ac091/0x15ac097` bounds-check against `manager+0x1f0`. Getter `0x533dcc` independently reads each slot's gun pointer at slot `+0x10`. At the initial audit baseline the <=4-member inventory lacked those per-member backlinks. The separate increment documented in [m4-inventory-slot-backlinks.md](m4-inventory-slot-backlinks.md) now guards those round trips; it does not close the producer predicates, aggregated pose or live active-member provenance.

## Reproducible code-range hashes

These are SHA256 over disk bytes resolved by PE RVA mapping, not hashes of live memory or authorization to enable a capability.

| Build / RVA / bytes | SHA256 |
| --- | --- |
| .9 producer `0xe86b10`, 3583 | `c1b8b94d5dddc53125fb2bbca607e71359947bf9155933b030ea627de228696a` |
| .15 producer `0xe86fa0`, 3583 | `3e3da4cffde85383df8641525c88bda2c35cfe183d00e64339b49f5aad8cad89` |
| .15 clock roots `0xe871a7`, 61 | `534709c8ba7fdeacff8e5d3558d42d41dbfedce321e44de555b7cee16212f3cc` |
| .15 clock/ordinal `0xe8729f`, 81 | `0a65596ea2acab4ba21a41c03d82a3b3d644547ad5e6bcef7ea3cf7a9b0f2d27` |
| .15 filter/list helper `0xe95c30`, 843 | `ef3467cee9ce2879e16d5235964af4ac05586ca76d15c4588291e322693d3fde` |
| .15 first-entry gate `0xe83850`, 158 | `14c32e8c95c6a4e577f44f73015397123c3ee844ed9cf40c73cc8477c795c325` |
| .15 interval initialization `0xfd1470`, 36 | `b24202715b28649ad5f849d2a8af678c03acdb2ad3cf7d1878d2318087807f20` |
| .15 interval override `0x34b37e5`, 42 | `16d48596ad3c49275bdfaf84ec0ad7f73e260eb493a3705aea0fa5d3b2090d61` |
| .15 slot consumer `0x15ac04d`, 78 | `6c3fb987a10ba21f2565fea684e96a4771a7d96d038368dc7de1397f74397b32` |
| .15 group-pose helper `0xe95f80`, 1379 | `3508fdd75448e2a4df510133f595ec8633f4f0a59641389b5066304fb0a1f8ad` |

## Follow-up: implementable member admission and group reduction (.15 only)

This section is a second direct disk decode, not a live positive sample. All scalar loads below retain their native widths. Bounds/pointer/finite checks required for a host reader are additional admission gates, not implied native checks. The native functions do not make all of these checks and must not be called in the game.

### Owner/visual predicate `P(gun)` at `0x15b06c0`

The complete exception-directory range is `[0x15b06c0,0x15b07ad)`. This predicate is used twice in succession by both the `vtable+0xd0` method and the group-pose admission path. It is not a general owner-valid/alive predicate:

```text
owner = u64(gun+8)
if owner == 0 or (u32(owner+0x94) & 0x8001) != 0x8001: return 0
k = i32(gun+0x3f8)
if k < 0: return u8(gun+0x304)        // raw byte; caller tests nonzero
visual = u64(owner+0x1010)
if k == 0:
    k = cached body_dm key           // module+0x804ab98 if +0x804ab9c == 1
table = u64(visual+0x3c8)
if u32(k) >= u32(table+0x6e0): return 0
entries = u64(table+0x6d8)
packed_index = u16(entries + 6*u32(k)) // first word of a six-byte entry
if i16(packed_index) < 0: return 0
byte_index = packed_index >> 1
if u32(visual+0xc30) <= byte_index: return 0
states = u64(visual+0xc28)
nibble = u8(states+byte_index) >> ((packed_index & 1)*4)
return (nibble & 0x0e) != 0
```

For `k==0` and an uninitialized cache, `0x15b0716..0x15b0753` first sets the cache to zero/initialized and resolves the literal `body_dm` (`0x7785fc4`, length 7) via `0x275600` and `0xecd60` using the name registry at `0x804ab18`. The resolved integer is then used at `0x15b0759`. A host implementation can consume the already-initialized, guarded key; it cannot assume zero is the final key when the initialization byte is unset or resolve it by calling the game's functions. Missing visual/table pointers are unknown in the host reader; the native dereferences are not evidence that they are always safe. Out-of-range native returns zero mean “predicate not asserted,” not proof of healthy state. This pass establishes the packed status extraction but does not assign gameplay names to its three mask bits.

### `vtable+0xd0` admission and the identical inlined group branch

`.15 gun vtable 0x6cf3970 + 0xd0` points to `[0x153abd0,0x153ad3c)`. With its Boolean argument true, it returns false if the first `P(gun)` call is nonzero, `u8(gun+0x755)!=0`, or the second `P(gun)` call is nonzero, in that order. After these gates let `D=u64(gun+0x3f0)` and choose an integer using the exact branch below:

```text
use_signed16 = false
if u8(D+0x1a) == 1:
    if u8(D+0x1b) != 1:
        use_signed16 = true
    else if (u32(owner+0x90) & 0x100) == 0:
        aux = u64(owner+0xf10)
        use_signed16 = aux == 0 or (u8(aux+0x1d8) & 0x80) != 0
    else:
        use_signed16 = (u32(owner+0x94) & 0x8001) == 0x8001
                       and u32(owner+0x32d0) != 0
if use_signed16: integer = i16(gun+0x2d8)
else: integer = u32(D + 0xa0*u8(gun+0x678) + 0x134)
return integer != 0
```

The argument-false path instead sums the `D+0x134+0xa0*i` dwords for `i=0..u32(D+0xa8)-1` with wrapping 32-bit additions, then tests that sum nonzero, except that the same signed16 override takes precedence. This path is not used by `0xe95ccb`. The integer's ammunition/count interpretation is still not independently established; its exact zero/nonzero role is established.

The group helper's `0xe96090..0xe96136` inlines the true-argument logic exactly. A host extraction must preserve the two observed predicate calls as one coherent snapshot of their dependencies; treating a failed/out-of-range read as native false would incorrectly admit a member.

### Group-member order and speed condition

`GroupPose(out48, {member_ptr,count}, selected_resource_speed)` at `[0xe95f80,0xe964e3)` zeros all 12 output floats **before** testing group count. It visits member pointers in original group order, not the sorted/near-speed-deduplicated temporary producer list. For each member:

1. Skip null or vtable unequal to `module+0x6cf3970` (`0xe9607f..0xe9608e`). Apply the ordered P/`+0x755`/P and integer-nonzero gates above.
2. Select descriptor lane `lane=0xa0*u8(gun+0x678)`. At `D+lane+0xb0`, a dword `<9` uses the inline container starting at `D+lane+0xb8`; `>=9` uses the pointer stored there. Read the first element pointer of that container. Use its signed dword `+4`, or dword `+0` when `+4 == -1`, as resource handle `h`.
3. Choose bank `module+0x802f490` if `h<0`, otherwise `module+0x802f428`; `chunk_offset=(u32(h)>>24)&0x78`, `element=u32(h)&0x07ffffff`; resource is `u64(u64(bank+chunk_offset)+8*element)`. The native block reads bank `+0x60` but does not bounds-check it here. The host needs valid guarded handle/bank bounds independently.
4. At `0xe96192/0xe96196`, skip when `selected_resource_speed > float(resource+8)` (`UCOMISS` followed by `JA`). For finite inputs this admits speeds **greater than or equal to** the representative speed. There is no 5% tolerance in this helper. The upstream near-speed deduplication and this one-sided group filter must stay separate. Unordered native comparison does not skip NaNs; a host finite-input gate must reject them explicitly.
5. Skip when `u8(gun+0x760)!=0`. Zero a local 12-float sum and local integer count, call `0xe959d0(gun,&sum,&count)`, add every component into the running 12-float sum in group order, and add that count to the running signed 32-bit count (`0xe961aa..0xe9629b`). No group-helper gate on descriptor `+0x4a4` exists here; that earlier filter belongs only to the temporary-list helper `0xe95c30`.

### What contributes a sample: `0xe959d0`

The complete exception-directory range is `[0xe959d0,0xe95c29)`. Its `R8` argument is an output count pointer. It uses the exact 12-float identity matrix at module `0x722d8b4` as the third argument to the native transform function `0x15abfe0`:

- If `m=u32(gun+0x210)>0`, iterate `i=0..m-1` in ascending order. For each call use `(gun, &sample48, &identity48, R9B=1, stack_arg5=i, stack_arg6=1)`; sum its 12 returned floats componentwise using scalar float additions. Return that sum and `count=m`. It does **not** average each gun before returning.
- If `m==0`, call once with `(gun, &sample48, &identity48, R9B=0, stack_arg5=-1, stack_arg6=0)`, copy its 12 floats, and return `count=1`. Thus a default transform contributes one sample; zero declared muzzles is not zero contribution.
- The multi-muzzle loop rereads `gun+0x210` as its loop bound and again for returned count. A host snapshot needs a stable header; a concurrent count change cannot be silently converted into a coherent count/sum pair.

The explicit argument flags have a material consequence: `0x15ac7cf` tests saved R9B and jumps straight to the pre-muzzle output path when it is zero. The default call above therefore does **not** take the `gun+0x188` explicit-muzzle fallback at `0x15ac8f5`; it uses the pre-muzzle result (or the earlier stored `gun+0x260` fast path described next). For positive-count samples it uses the indexed 48-byte muzzle at `[gun+0x200]+48*i` (`0x15acac0`) unless the mechanism branch is active. That branch requires `gun+0x4c0` nonnull, its virtual `+0x20` predicate true and `gun+0x495!=0`, then remaps/interpolates muzzle selection through virtual `+0xd8/+0xb8`, clock, `gun+0x324/+0x4f4` (`0x15ac802..0x15ac8ca`, `0x15ace1e..0x15acfea`). It cannot be reproduced by merely enumerating muzzle transforms.

For both calls the third argument is identity, not the sampled physics-world transform. `0x15ac050..0x15ac307` selects the stored `gun+0x260` path only when nonnull and stack_arg6 is zero; otherwise it invokes `0x15ad010` with the owner/manager slot. Consequently sample input contracts must distinguish base/mount and optional mechanism/index paths; the production selected-gun `compose(owner_world, local, mount, muzzle)` is not established as identical to this helper for all branches.

### Exact reduction, zero/one/default behavior

Treat a 48-byte transform as basis vectors `A=out[0..2]`, `B=out[3..5]`, `C=out[6..8]`, translation `T=out[9..11]`. After all admitted contributions, let `N` be the sum of helper counts, not the number of member pointers or admitted guns:

```text
if N <= 1: return accumulated_12_floats
inv = float(1.0f / float(N))
A = unit_or_zero(float3(accum.A * inv))
temporary_B = unit_or_zero(float3(accum.B * inv))
C = unit_or_zero(cross(temporary_B, A))
B = cross(A, C)
T = float3(accum.T * inv)
return {A,B,C,T}
```

Here `unit_or_zero(v)` computes `len=sqrtf(sum_of_float_squares(v))`; uses float reciprocal `1/len` only when `len>float(module+0x722d930)`; otherwise multiplies by zero. That epsilon's exact disk bytes are `4a1eec20` (float `3.99999987306209e-19`). It does **not** substitute an identity basis for a zero/parallel-vector sum. For A and temporary B the square-add association is `(z*z+y*y)+x*x`; for their cross product it is `z*z+(y*y+x*x)`. Every scalar multiply/add/subtract is SSE float; no double accumulator or FMA is present. Preserve loop order, float count conversion and cross-product order for numerical parity. The B and C construction is exactly as written, including possible reflected bases; changing it to the usual opposite cross order would change native output. The accumulated C is overwritten for N>1, and the corrected B is not normalized again after its final cross.

An empty group or no admitted members returns 12 zero floats. One default/explicit sample returns that transform without group normalization. A single gun with multiple explicit muzzles can already make `N>1`; a group of three guns with counts 2, 0 and 1 has denominator 4 if all pass the filters. These are control-flow consequences, not newly executed test cases. Native signed count overflow and nonfinite transform behavior are not a host admission contract; bounded counts/finite transforms remain required before publishing a usable result.

### Small ranges for independent verification

SHA256 is over .15 disk bytes using the same PE mapping and exact file identity above.

| RVA / bytes / role | SHA256 |
| --- | --- |
| `0x15b06c6`, 68 / owner and signed-key entry | `61455c86bf650ca60b12ed9142390ea5d86bf6af075d67b2d9196cd4870fe61d` |
| `0x15b0759`, 84 / visual table and packed status | `8adb149440a5a2857d12125c106e5d7daf128b91382fee455b75a682ebe30eea` |
| `0x153abdb`, 180 / true-argument member gate | `2a663cae3eab619594e7579c1813cc001f319e2ee4fde9ec9c300db4c0350d78` |
| `0xe9607f`, 299 / group identity, admission, resource speed | `a587e42161c298168838167eeb36ebd279fc32a0c50bb7bc8294b2876effb7a3` |
| `0xe961aa`, 246 / component sums and contributed count | `2aad6ad01f0075c26510def129e6983c0018905dee84f2309c727733f18bfc7f` |
| `0xe95a34`, 76 / muzzle count and positive-loop setup | `108e1a8ddfdee9ac1bce8b00f54f15e33dbaabb051e7270c2f26e62ee80f576e` |
| `0xe95b77`, 77 / positive-count return and default call | `79cdd96503cb4188de3253e842bbf2ddc5caccf8ae68e6666beb82179629edd8` |
| `0xe962a0`, 229 / N branch, A/B averaging and normalization | `584ab9389ca2003d77e9fa550bd2fd7d3b6a8a800a7db8b689eab5b265c236dc` |
| `0xe96385`, 245 / cross products and translation mean | `a81603b969029852e4fd5b2841439f85043d39055bd3ef5c75512ddd1320269f` |
| `0x15ac7cf`, 94 / R9B and explicit/mechanism branch | `63ba516a9f6b9da6c30db4953d2444f51d25102aa1173563e6186c750df257a8` |
| `0x15acac0`, 64 / indexed 48-byte muzzle input | `d4708d555b0ad088c404efed92092285c52c32a6ce6f92a8c88aa5bb90b5abe8` |

The complete extra function hashes are `0x15b06c0`, 237 bytes: `3df75525adefeb29499c14102a35da78d4957ad3cc0792780de4dcc2451ebba7`; `0x153abd0`, 364 bytes: `a714a3350483a5b52689b607c26bc5586afcff452786e4213e758a681fb8015a`; `0xe959d0`, 601 bytes: `d408f386dc8784aa745b2e487c2012958fb9f1e5afe41b2b118ea7801bd58362`.

## Ordinary per-sample transform closure and production comparison (.15)

The final ordinary branch pass directly decoded `0x15ac050..0x15ac307`, the unrolled composition through `0x15ac7cf`, `0x15ac8cf`, and the entire `0x15ad010` source helper. It did not follow all linked actors or mechanism code and did not execute native instructions. The distinction below is specific to the `0xe959d0` call flags, not a correction to the separately defined selected-barrel feedback contract.

Use `compose(X,Y) = T_X(T_Y(v))` and the existing basis-vector 12-float storage. Let `A=TM(gun+0x98)`, `Y=TM(gun+0xf8)`, `D=TM(gun+0x128)`, `B=TM(gun+0xc8)`, `P=TM(gun+0x158)`, `M=TM(gun+0x1d0)`, and `Q_i=TM([gun+0x200]+48*i)`. Let `R` be the third argument to `0x15abfe0`; `0xe959d0` supplies the identity matrix, whereas the current selected-gun world calculation supplies an independently observed owner-world transform.

The native entry copies that third argument into RBX and chooses the path before reading muzzle flags:

```text
stored = u64(gun+0x260)
if stored != 0 and stack_arg6 == 0:
    S = xyz columns of four 16-byte vectors at stored+0x00,+0x10,+0x20,+0x30
    return compose(R,S)             // early return; no roll/mount/muzzle appended
owner = u64(gun+8)
manager = u64(owner+0x1038)
slot = null
if manager != 0 and u32(gun+0x24) < u32(manager+0x1f0):
    slot = u64(manager+0x1e0) + 0x2a0*u32(gun+0x24)
L = compose(compose(compose(compose(A,Y),D),B),P)
if slot != null and abs(float(slot+0x10c)) >= 2^-23:
    r = float(slot+0x10c)           // radians; native trig helpers return float
    old_B = L.B; old_C = L.C
    L.B = cos(r)*old_B + sin(r)*old_C
    L.C = cos(r)*old_C - sin(r)*old_B
V = compose(compose(R,L),M)
if R9B == 0: return V
if explicit index is valid and ordinary mechanism branch is admitted:
    return compose(V,Q_i)
otherwise: take the separately selected default/mechanism branch
```

This is the algebraic composition order of the decoded scalar instructions, not an assertion of identical rounding association to the generic C++ `compose` helper. Native intermediate multiply/add order and trigonometric-library results need an explicit tolerance/parity contract before claiming bit equality. The roll mask uses `0x6bf4a70` and threshold `0x722d95c` (`2^-23`); source helper `0x15ad010` reads `slot+0x10c` at `0x15ada66`. Current C++ reads the same byte location via `.15 slot_motor=0x78` plus buffer index `0x114-0x80=0x94`; the old-looking symbolic indices do not make it `.15 slot+0x114`. Missing slot makes the native helper omit roll; a host ordinary binding should retain the stronger required slot/backlink proof rather than interpret a missing read as this omission.

The stored branch is a **64-byte, four-16-byte-vector input**, not a contiguous 48-byte TM: its xyz columns occupy offsets `0/4/8`, `0x10/0x14/0x18`, `0x20/0x24/0x28`, `0x30/0x34/0x38`. It is multiplied by R and returns at `0x15ac2f4`. No producer or coordinate provenance for this stored pointer has been established; the safe ordinary reproduction scope rejects nonnull `gun+0x260` for the default sample until that provenance is independently bound. Do not substitute the inline `gun+0x188` matrix or copy the first 48 bytes of this storage.

For the two actual group-helper calls this yields a small, concrete comparison:

| Case | Native group sample with R=identity | Reusable current C++ step and additional source |
| --- | --- | --- |
| Positive muzzle count, ordinary indexed path | `compose(compose(L,M),Q_i)`; stack_arg6=1 forces computed L even if `gun+0x260` is nonnull | Reuse the `with_roll(A*Y*D*B*P,roll)` intermediate, mount composition and explicit 48-byte muzzle composition, in local coordinates. Do not use `world_tm`. Need all indexed muzzles and their branch gates, not just member headers. |
| Zero muzzle count, `gun+0x260 == 0` | `compose(L,M)`; R9B=0 skips all explicit/default muzzle composition | Reuse the same intermediate through mount only. Current `local_tm` has already appended `gun+0x188`; current `world_tm` also contains owner-world pose. Neither final value is this sample. Keep the pre-muzzle local value. |
| Zero muzzle count, `gun+0x260 != 0` | `S`, from the early stored path | Current source does not read this pointer or its 64-byte payload. Reject for this scope; no source substitution is justified. |

The computed group sample is in the Unit/owner attachment coordinate domain: its matrices and slot come from that gun/owner, and identity R adds no physics-world orientation or translation. This matches the current reader's *local* intermediate mathematically. The separately sampled `LaunchReport::owner_world_tm` is the transform that makes current selected feedback world-space; it is absent from the `0xe959d0` call. The stored branch is only known to be consumed in the same API position; its actual producer coordinate semantics remain unknown. Do not label stored S world-space or apply/remove an owner-world transform by assumption.

The current ordinary `.15` guarded selected source already reads A/Y/D/B/P, M, roll, owner-world pose and at most one explicit/default muzzle. It rejects multi-gun feedback and multiple explicit muzzles, and its multi-member inventory publishes headers/slot backlinks rather than the full per-member matrices. It does not guard `gun+0x260`, the `P(gun)` visual dependencies, descriptor-integer admission, per-member resource-speed filter or `gun+0x760`. For positive-count samples the native ordinary-versus-mechanism predicate also includes the mechanism virtual `+0x20` result; current `mechanism && special_flag` rejection is conservative, not proof of that native result. Keep rejecting that ambiguous mechanism scope instead of assuming a virtual-call return.

Therefore **the complete group pose cannot yet be accurately reconstructed from the already-published guarded source alone**. The pure ordinary calculation is now specified: admit the full per-member source and branch fields above, retain local `L*M`, append explicit Q only for positive-count ordinary samples, then use the already specified sample-count reduction. A current single explicit ordinary sample has a reusable mathematical local result after its source predicates are admitted; zero-count/default requires the new guarded `gun+0x260==0` fact and a distinct pre-muzzle intermediate. These are source/call-contract differences, not a reason to enable capability from a close numerical match in a single-member scene.

Additional small .15 disk anchors:

| RVA / bytes / role | SHA256 |
| --- | --- |
| `0x15ac050`, 100 / stored pointer versus forced computed path | `52e6e8e1d7c9ce54786865780d16820f83cac9ec72ad53a146979208bdc9fb8a` |
| `0x15ac2f9`, 19 / computed-source helper call | `265cb4ff26ae089af9d31054e680d2cde832081246aebcb5f6dd6f31503fdb30` |
| `0x15ac55d`, 69 / mount composition input | `495ee2bbe291c786a0ef000c24ae33d731018a3fad225e3c0a7e51d62599bf36` |
| `0x15ac7cf`, 51 / include-muzzle flag and index gate | `89e6b9c63b988c16ad174944d833ed72eeb3db3227761897d2b44d4456d96619` |
| `0x15ac8cf`, 38 / R9B=0 pre-muzzle output | `f21e4ee13da71bb980db9e970f2d0e8e71b849f14fcd37d324978a0c078b1ccf` |
| `0x15ada5d`, 205 / slot roll, trig, B/C update | `28e2ac5a83edc88db4774e84a0488055451b767f39e7df8b64e6d6490d2d81c4` |
| `0x15ad010`, 2936 / full computed local source | `4f576013d94802640640bba8106cafe244818bf707fd52c8c2d08235b3e82c93` |

## Remaining live boundary

The named ordinary static gaps now have exact input/branch contracts. Stored-transform provenance and the mechanism/linked-source families remain outside this bounded ordinary scope and must stay rejected. No production extraction, capability or controller change is part of this document.

For a live admission increment, the existing single owner would still have to guard C/U/manager identity, producer group selector, each contributing group/list, each member's owner/group/slot and **slot backlink**, descriptor/handle/resource banks, mutable interval, exact first-entry predicate, selected clock branch and quantized ordinal across the observation. A running clock is not a byte-equality identity guard; interval-boundary crossing cannot be accepted as one stable selection. Cache reuse, producer timing and common-control/group-pose equivalence remain separate evidence requirements. No such multi-member live observation was made by this audit. The previously reported T55 single-member/default-muzzle-zero scene cannot demonstrate a multi-group case, time selection or actual multiple muzzle origins.

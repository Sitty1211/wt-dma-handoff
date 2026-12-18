# M4 .15 producer context gate: hangar state and independent owner source

This is an independent read-only static audit. Only this new document was added. No reader, existing document, process, local setting or build was changed; no game PE/function was executed, no DMA/device was connected, and no commit/push was performed. Root retains the unique live acquisition owner.

The supplied `.15` disk PE is `D:/Lenovo/Downloads/aces (3).exe`, SHA256 `a9e6be91cc98a023a19be1107563fd08abfbc0aef27ed71bf545b6052747028b`. Local pefile/Capstone was sufficient. Addresses below are RVAs, and dynamic-field values are not inferred from disk initializers.

## Result

`producer_alternate_context_unsupported` is the current host reader's label for a nonzero byte at `module+0x8036c3b`. That byte is **directly associated with hangar state**, rather than established as a replay/alternate-owner selector. The audit found a hangar-loaded writer that sets it to one and a hangar-leave writer that clears it. A nonzero live byte is therefore compatible with a stable loaded hangar, as well as temporary scoped activity around hangar loading. It is not by itself proof of an unsupported physics object or a replay world.

The native caller does indeed skip its cache-producer update when this byte is nonzero. That is an execution condition in the containing update function; it is not an extra mathematical input gate inside the ordinary group/resource helper itself. The existing independent evaluation can therefore be extended to observe a coherent hangar/transition-tagged input source without requiring a cache producer execution. Such a result must describe its scene/source scope and must not infer a live-combat source, native execution or control permission from the relaxed execution gate.

The byte does not choose another Unit or physics owner. For a valid original-local observation, the independently usable physics binding remains `U=[candidate_root]=[ordinary_local_root]`, then `physics=u64(U+0xc88)` with the existing `.15` physics getter/pose/velocity proofs. No static evidence in this branch justifies reading a different owner from the alternate root or accepting matching physics pointers in place of Unit identity equality.

## Native gate and actual branch target

The complete caller is exception range `[0xe84190,0xe84762)`. It retains C in RSI at `0xe841b1`. Its relevant entry path is:

```text
0xe8427c  RCX = u64(C+0xd50)
0xe84283  test RCX; zero -> 0xe84662
0xe8428c  R14 = u64(module+0x804ddb0)       // candidate Unit U
0xe84293  test R14; zero -> 0xe84653
0xe8429c  EDX = u32(U+0x90)
0xe842a3  test DL,0x10; asserted -> 0xe84653
0xe842ac  compare u8(module+0x8036c3b),0
0xe842b3  nonzero -> 0xe84653
```

`0xe84653` loads `C+0xd50`, passes the caller's saved RDI as RDX and calls `0x1a03600`; it then reaches the timestamp/return path. It does **not** bind an alternate Unit and does not call the launch producer. Only the ordinary path eventually reaches:

```text
0xe845c5  RCX = C
0xe845c8  RDX = U
0xe845cb  call 0xe86fa0
0xe845d0  compare u64(C+0x2850),0
```

The group-producing function `[0xe86fa0,0xe87d9f)` takes those explicit C/U arguments, reads `U+0x1038`, builds the actual 1/2/0, indexed or pair/empty group feed, filters eligible resources, selects a representative and reduces that representative's actual group. It does not contain an entry rejection equivalent to the caller's `0x8036c3b != 0` check. The byte is later a clock-source dependency where time selection is required, as described below.

Other caller execution gates such as `C+0xd50`, Unit aux `+0x4a18`, or the cache pointer are not automatically new prerequisites for an independent pure reconstruction. They only belong in its source contract if the chosen computation actually consumes them. The member/group/projectile/world readers must still guard all inputs that they do consume. This distinction does not authorize native calls or writes.

## Writer evidence: loaded hangar, leave, loading

The following writer sites were independently resolved by RIP-relative operands, then decoded from their exception-range function entries:

| Field / writer | Direct static evidence |
| --- | --- |
| `0x8036c3b=1` at `0x7c1af0` | Function `[0x7c1990,0x7c1df0)` references `units__onAfterSpawn` near its entry. After this store it clears `0x8036c3c` at `0x7c1b3d`, and at `0x7c1b83..0x7c1b95` logs the literal `hangar loaded` from `0x78512ed`. |
| `0x8036c3b=0` at `0x77520b` | Function `[0x774fa0,0x77538b)` references `guihangar::leave` at `0x774fbf` and `hangar.onLeave` at `0x77527b`. The clear is on that leave path, after `0x7751ea` calls `0x7753c0`. |
| Scoped `0x8036c3b=1` at `0x7bd708`, restore at `0x7bd71e` | In large hangar-load function `[0x7bd450,0x7c198d)`, `0x7bd701` saves the current byte in BL, the next instruction sets one, then `0x7bd719` calls `0xff38a0` and the byte is restored from BL. Thus a one value can also surround a temporary callback, rather than being an independently observed stable loaded scene. |
| Another scoped set/restore `0x7bdef7/0x7bdf61` | A second RIP-relative write pair exists in the same hangar-load function. No gameplay meaning beyond its scoped write was needed for this conclusion. |
| `0x8036c3c=1` at `0x7bd5f1` | Same hangar-load function. Nearby path logs `some units are loading when loading hangar` at `0x7bd651`; this worded literal does not prove every value of this byte has only that single meaning. |
| `0x8036c3c=1` at `0x7c3ba6` | Function `[0x7c3ba0,0x7c3c3e)` sets the byte before waiting/checking loading counters, and references `some units are loading when loading hangar` at `0x7c3bfe`. |

The appropriate conservative semantic name for the first byte is therefore **hangar-state/context flag**. `hangar_loaded` is a supported writer event, but a generic live one value alone should not be overstated as a complete stable-scene certificate. The second byte is associated with hangar loading; retaining its raw branch value plus a separately known/guarded scene tag is preferable to claiming a full lifecycle model from these few writers.

## Clock branch is a separate dependency

The raw pointer at `module+0x8022460` is not an alternate Unit or physics owner in the group/time-selection path. At `0xe871a7..0xe871df`, the function:

1. Loads game from `0x804bd38` and the alternate timing root from `0x8022460`.
2. Uses double `[alternate+0x70]` only when that pointer is nonnull **and both** bytes `0x8036c3b` and `0x8036c3c` equal zero.
3. Otherwise, at `0xe8729f..0xe872c0`, uses double `[context+0x638]` only when `[game+0x410]` is nonnull and its byte `+0x5e9` equals one; else it uses double `[game+0x2e0]`.

Thus a nonzero hangar/context byte intentionally selects the game/context fallback clock. It does not make the native clock expression undefined and does not require substituting an arbitrary clock or clock interval. The typed schedule reader's existing exact branch and full signed-ordinal guards can be reused for this scope once the parent group observation no longer rejects solely because of the caller's execution gate. A nonpositive interval or known true first-entry gate still consumes no clock.

The two uses must remain distinct: `caller may update cache only when flag==0` versus `independent time-selection expression chooses a fallback clock when flag!=0`. Renaming the flag does not remove the need to guard it across the observation and preserve the original frame lease.

## Why `OwnerUnavailable` does not answer the independent owner question

The cached `LaunchReader` reads the control owner's cache/state field `C+0x2150` for `.15` and returns `OwnerUnavailable` when that value is zero. It checks this cached pointer before interpreting the independently read Unit physics pointers. This failure therefore does not establish that `U+0xc88` is zero or unusable.

The native constructor at `0x34b940c` stores its R8 physics owner to state `+0x10`; its call has `RCX=C+0x2140`, so that store lands at `C+0x2150`. The group producer supplies R8 from `U+0xc88` at `0xe87bc4`. A caller path that skips the producer can leave that cached owner absent while the Unit still has its actual physics object. The relationship makes the observed combination plausible, but this audit does not prove the full temporal cause of any particular live `OwnerUnavailable` sample.

The independent world/projectile reader can establish an owner tuple without C+0x2150 by reading and guarding:

- The **same** original-local/candidate Unit EntityKey and registry round trip.
- `u64(U+0xc88)` as the physics owner, and the owner's vtable identity.
- For world pose, vtable `+0x58 == module+0x33fe970` and the 40-byte double3/float-quaternion tuple at physics `+0x2d70`; the getter points to `0x5763d0` through that offset.
- For inherited velocity, vtable `+0x80 == module+0x33fe9b0` and the float64 triple at physics `+0x1710`.
- The full actual member/resource/schedule/world/projectile dependencies, exact common producer parent, same Memory/connection, original frame sequence/epoch/generation/build and bounded original lease.

It must not use Unit display position `+0xc70`, `Entity.velocity`, the alternate timing root, cached owner equality alone, or a currently matching resource pointer as substitutes for these proofs. A nonzero hangar flag provides none of them by itself.

## Smallest bounded acceptance change, if root chooses this scope

No source code is changed by this document. A minimal implementation can separate **context observation** from **native-execution admissibility**:

1. Capture and seal both raw context bytes, game/local/candidate roots and the normal actor/registry/manager/group branches. Keep candidate==original-local Unit equality for this first scope. Do not silently fall through to another Unit when roots disagree.
2. Do not label a successfully reconstructed hangar source as `producer_executed`, live-combat, cache-fresh or input-eligible. Preserve a scene/context diagnostic such as `hangar_context_observed` or an opaque raw-branch tag. Capturing a stable tuple remains necessary even for diagnostic acceptance.
3. Retain the complete existing group/member completeness gates and the independently selected representative's actual group. Never recover by using the ordinary selected group or first raw member.
4. Select the exact clock branch using both flags and all native timing roots. A group-context flag must not be copied into an invented clock Boolean. Preserve signed ordinal across the relevant bracket.
5. Read the independent Unit physics pose/velocity/getter tuple and final guards. Source identity, manager/group/member, context-byte, parent-proof or frame-epoch changes withdraw the observation. The same owner handles any bounded live read; there is no reason to create another DMA connection.

The remaining live acceptance question is concrete: in the current scene, are both Unit roots equal, does that Unit retain a stable supported manager/group set and `.15` physics getter/pose/velocity tuple, and do the sealed resource/settings branches survive one bounded window? The present reader returns before these fields when the context byte is nonzero, so the prior failure alone supplies no positive or negative evidence about them.

## Reproducible disk ranges

| RVA / bytes | SHA256 / scope |
| --- | --- |
| `0xe8427c`, 61 | `0d4cc1660547c92957657fd9f6ceb5533b7846069e5aed7545f55d2a1dbd97d2` — candidate/flag execution gate |
| `0x7751ef`, 42 | `5438d2bd6d712becf1da0af8288c761378fa52b19716de3e7a1c84853da65f4f` — leave-path flag clear |
| `0x7c1ad6`, 196 | `d6b0df6ca1177dc382c7db041df2c853f74b0d80ae084096be6167d3cae3daa3` — flag set/loading clear/`hangar loaded` reference |
| `0xe871a7`, 61 | `534709c8ba7fdeacff8e5d3558d42d41dbfedce321e44de555b7cee16212f3cc` — alternate timing-root and both flag gates |
| `0xe8729f`, 81 | `0a65596ea2acab4ba21a41c03d82a3b3d644547ad5e6bcef7ea3cf7a9b0f2d27` — context/fallback clock and native ordinal |

The semantic strings and bounded source relationships above are sufficient to correct the old `alternate_context_unsupported` explanation. They are not a new capability grant or evidence that a native cache producer executed in the sampled scene.

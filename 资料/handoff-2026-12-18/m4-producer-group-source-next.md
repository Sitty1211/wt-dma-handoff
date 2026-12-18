# M4 .15 producer group-set source: next bounded increment

Date: 2026-12-18. This is a read-only source audit and implementation proposal.
Only this document was added. No game process/PE execution, DMA/KMBox access,
acquisition owner, source/CMake/status edit, build, test, commit or push was
performed in this follow-up. Existing producer/member/pose work was read and
preserved. Native addresses below are RVAs unless described as object fields.

## Result

There **is** a directly provable single-group producer branch:
`u8(C+0xd36)==1` and signed `i32(manager+0x334)` in `0..2`. It feeds exactly
that indexed group's members into the temporary-list helper. This is separate
from the ordinary selected-gun branch's `Unit+0x2c70/+0x2c48` choice. Equality
between those choices must be measured and guarded, never inferred from mode,
member count or a currently selected resource.

The cheapest useful next increment can therefore prove a **complete producer
input group set for this one supported branch** and reuse the existing bounded
member reader only when that group equals the guarded ordinary inventory.
That result still does not prove the producer's final filtered candidate list,
its chosen representative, a new cache update, an active physical barrel or
control capability.

There is also a new actor-binding prerequisite: the producer's Unit argument
is loaded from the **candidate** root `module+0x804ddb0`, whereas the current
member reader binds the ordinary local root `module+0x804dda8`. For an initial
local-vehicle implementation require both roots to equal the inventory's Unit.
Matching physics-owner pointers alone is weaker and cannot substitute for the
Unit equality/identity proof.

## Disk identity and exact call chain

Python `pefile` and Capstone independently read the supplied local file
`D:/Lenovo/Downloads/aces (3).exe`. Its SHA256 was rechecked as
`a9e6be91cc98a023a19be1107563fd08abfbc0aef27ed71bf545b6052747028b`.
No native function was called.

1. The direct call found to `[0xe84190,0xe84762)` is `0x1c8056d`, in
   exception range `[0x1c800b0,0x1c80b09)`. At `0x1c8054c` it loads the game
   root from `module+0x804bd38`; `0x1c80553` loads RCX from `game+0x400`.
2. `0xe841b1` saves that C argument in RSI. `0xe8428c` loads R14 from
   `module+0x804ddb0`, not `module+0x804dda8`.
3. `0xe845c5` sets RCX=RSI; `0xe845c8` sets RDX=R14; `0xe845cb` calls
   `0xe86fa0`. Thus `C=[game+0x400]` and `U=[candidate_root]` on this chain.
4. `0xe86fc8/0xe86fcb` retain U/C. `0xe86fce` loads the manager pointer
   from `U+0x1038`.

Existing `LaunchReport.weapon` is C (a control object), while
`LaunchReport.owner` is the physics owner, not U. The inventory's
`owner.address` is the Unit. Keep these three identities distinct.

Necessary conditions visible in the containing caller include nonnull
`C+0xd50`, candidate U, `U+0x90` bit `0x10` clear, global byte `0x8036c3b`
zero, and the ordinary `U+0x94 & 0x8001 == 0x8001` path. Immediately before
the target call, at least one of group counts `1,2,0` is nonzero and
`u64(U+0x4a18)!=0`. These are **not a complete caller-execution certificate**:
earlier branches/helpers can select other work and mutate state. The proposed
group-set observation describes the inputs the target function would use if
called on the guarded C/U. It must not expose `producer_ran` or freshness.

## Exact group branch and traversal order

Let `M=u64(U+0x1038)`, `B=u64(M+0x368)`, and
`G(i)=B+24*i`. Each consumed record has `u64(G(i)+0)` member-array pointer and
`u32(G(i)+8)` member count. Count is loaded as a dword and zero-extended before
forming the helper's stack pointer/count pair. The producer only invokes
`0xe95c30` for nonzero counts, but zero-count records must still be captured
and guarded as known empty records.

| Branch inputs | Record order supplied to helper | Instruction evidence |
| --- | --- | --- |
| `u8(C+0xd36)!=1` | `1,2,0` | `0xe86fdd..0xe86fe4`, `0xe87030..0xe870e7` |
| `u8(C+0xd36)==1`, `i32(M+0x334)` is `0..2` | exactly `selector` | `0xe86fe6..0xe8702b`, common call `0xe870e7` |
| same byte, `selector==3`, `(u8(U+0xee3)&8)!=0` | `1,0` | `0xe8711e..0xe871a2`, common call `0xe870e7` |
| same byte, `selector==3`, `(u8(U+0xee3)&8)==0` | empty input set | `0xe87127..0xe8712e` jumps to `0xe870ec` |
| same byte, `selector>3` | `1,2,0` | `0xe8711e..0xe87121`, `0xe871e4..0xe8729a` |
| same byte, negative signed selector | host Unknown/unsupported | native `MOVSXD` and signed `JG` at `0xe86fe6..0xe86ff1`; negative values take unchecked negative record indexing |

Do not rename `C+0xd36` a Boolean ordinary-mode flag: its exact comparison is
to byte value 1; other byte values take the triple-group branch. Do not rename
`M+0x334` the ordinary selected group or use its raw value as a modulo divisor.
Selector values above 3 statically take the triple-group branch; their gameplay
meaning/legal producer states have not been established. An initial host may
reject them as unsupported policy, but must not report a known empty set.

Within each helper invocation, members are visited in original group order.
The shared temporary list is not reset between invocations. The overall
candidate insertion/deduplication order is therefore group `1` members, then
group `2` members, then group `0` members (or `1,0`), not sorted group index and
not one independently filtered list per group followed by concatenation.
Equal-order value insertion and preceding-neighbor suppression make that order
observable. Every nonempty raw member still needs the member-reader predicates,
descriptor/resource proof and actual native insertion kernel before the final
temporary candidate list can be called complete.

The producer rereads `U+0x1038` and then `M+0x368` after helper calls at
`0xe87065/0xe8706c`, `0xe870a9/0xe870b0`, `0xe87165/0xe8716c`,
`0xe87219/0xe87220`, and `0xe8725d/0xe87264`, while some later payload loads
reuse the originally retained manager. A host must bracket the whole capture
with stable manager and group-array roots. Reading three headers separately
without their common final root guard is insufficient.

## Why the current reader is selected-group evidence only

`GunGroupInventoryObservation` is produced by the ordinary getter path. It has
one group record/list, `selected_group`, `fallback_used`, ordinary
`selection_mode`, and at most four members with slot backlinks. Its scope is
`guarded_group_membership_only`.

`LaunchMemberReader::poll`:

- binds `[module+0x804dda8]` to that Unit and its manager;
- derives group-array start from the inventory record/index;
- rechecks ordinary `Unit+0x2c70/+0x2c48`, flag `Unit+0x90 & 0x10`,
  and control `+0x488` against the inventory's selection;
- checks only that selected group/list and its one-to-four member identities;
- seals those identities and the member eligibility/resource dependencies.

It currently does not read or seal candidate root, `C+0xd36`, `M+0x334` or
`U+0xee3`, nor does it capture other groups consulted by the producer. Its
`candidate` values are thus candidates **from the ordinary selected group**.
Neither all members being eligible nor a single-member group closes the
producer's group-set source.

The first-entry schedule gate is also distinct. `LaunchScheduleReader` reads
the interval/first-entry predicate/clock policy from its own source. Its control
`+0x488` branches do not choose the producer's input groups. The first-entry
gate can avoid time selection only after a complete filtered list exists; it
cannot reduce an unobserved triple-group input to the ordinary selected group.

## Minimum fields and final guards

The following is the bounded source tuple, not a serialized raw-address log.
All fields must be read before dependent dereferences and rechecked after the
last member/resource/payload observation. Reuse the existing owner Memory and
original Frame/inventory times; do not issue another connection or renew a lease.

| Source | Width | Required meaning/guard |
| --- | ---: | --- |
| `module+0x804bd38` | u64 | same game as Frame registry/LaunchReport |
| `module+0x804dda8` | u64 | same local Unit as Frame/inventory |
| `module+0x804ddb0` | u64 | producer U; initial support requires equality to that same Unit |
| `game+0x400` | u64 | same C as `LaunchReport.weapon`, valid pointer |
| Unit `+8` and registry header/slot | u16 / existing widths | original EntityKey ID/slot round trip and same Frame sequence/epoch/generation/build |
| `U+0x1038`, `M+0x278` | u64 / u64 | same manager and manager owner backlink U |
| `M+0x368/+0x370` | u64 / u64 | common group-record start/end; native uses start, host validates aligned nonempty record range |
| `C+0xd36` | u8 | exact equality-to-1 branch |
| `M+0x334` | i32 | consumed only when byte equals 1; signed selector branch |
| `U+0xee3` | u8 | consumed only for selector 3; bit 3 branch |
| each consulted record `+0/+8` | u64 / u32 | member list/count, including known-empty counts |
| each nonempty member list | count * u64 | original order and full bounded contents |
| each member and slot backlink | existing widths | vtable/owner/group/slot, distinct identity and slot, guarded round trip |
| ordinary selector/mode fields | existing widths | needed only when reusing the current ordinary inventory/reader proof |
| original carrier/launch/inventory source | typed metadata | same source identity and unchanged original lease; never overwrite with later poll time |

For the first single-group increment, continue the existing total four-member
host budget and at most 64 slots. Do not silently read only the first four of a
larger group. Future `1,2,0` support should also use an explicit total raw-member
budget across all consulted records and preserve known-empty records. Invalid
range, missing nonempty pointer, duplicate member across group records,
negative selector, over-budget count, failed read or final mutation is Unknown.
No guessed truncation or false/excluded conversion is acceptable. The native
helper does not prove the group's member pointers are unique across records;
the current pure candidate kernel rejects duplicate member identities, so a
host duplicate must withdraw until that native case is separately supported.

## Smallest implementation path

Start with a small typed producer-plan observation, separate from ordinary
inventory. One possible interface is:

```cpp
enum class ProducerGroupBranch {
    Unknown, IndexedSingle, SelectorThreePair, SelectorThreeEmpty, Triple
};
struct ProducerGroupRecord {
    std::int32_t index;
    std::uint64_t record_identity, list_identity;
    std::uint32_t declared_members;
};
// Includes original actor/frame/epoch/build/source lease, C/U/M identities,
// exact branch input scalars and an opaque dependency proof.
struct ProducerGroupPlanObservation {
    ProducerGroupBranch branch;
    std::vector<ProducerGroupRecord> groups_in_native_order;
    bool group_set_known;
    // No final-candidate, representative, producer-update or input permission.
};
```

The production reader's `poll` should take the actual `Frame`,
`LaunchReport` and optional existing guarded ordinary inventory, not user
supplied `C/U/manager` pointers or a `code_verified` Boolean. It needs its own
per-connection immutable code proof or an opaque sealed proof exported by the
schedule reader; public schedule JSON is not such a proof.

For the minimum positive branch:

1. Validate current ordinary inventory, Frame and LaunchReport binding; read
   and guard candidate-root equality, C and M roots, branch byte and selector.
2. Accept only `IndexedSingle` with selector `0..2` equal to the ordinary
   inventory's `selected_group`. Its captured record/list/count must equal
   that inventory. Record other known branches accurately but return
   unsupported for member-list completion in this first increment.
3. Invoke the existing member reader without altering/fabricating the ordinary
   inventory. Extend its private proof with the producer-plan dependencies, or
   have the plan reader revalidate its opaque proof at the end of the member
   read and again at downstream use. An input bool cannot replace this seal.
4. When every raw member's temporary admission is either known Eligible or
   known Excluded, feed all Eligible candidates, in raw native order, through
   `produce_candidates` once. Any Unknown member makes the complete list
   Unknown; an all-known-excluded result is a **known empty filtered list**.
5. Revalidate the complete plan/member proof after schedule selection and any
   pose payload. Keep all original source stamps/leases. Only then report
   diagnostic list completeness for this branch.

For `Triple`/`SelectorThreePair`, do not fabricate a separate ordinary inventory
with `selected_group` replaced per record: that would violate its ordinary
selector proof. A later small internal refactor can share the field-extraction
routine behind `LaunchMemberReader` while accepting an opaque producer plan
and explicit per-member native group index. Every group record gets a complete
raw member list and per-member `gun+0x10 == group.index` check; all candidates
enter one insertion pass in the listed native group order. No need to build a
second acquisition service or expand the pure solver.

## Code anchors suitable for the new observation

These hashes were calculated over PE RVA-mapped disk bytes in this audit.
The existing schedule reader already checks the full producer in two chunks,
but that internal state is currently not a reusable typed proof. A new
lightweight plan reader can verify the branch fragment plus the actor-argument
chain independently, chunk by chunk, before dynamic reads.

| RVA | bytes | SHA256 | Scope |
| --- | ---: | --- | --- |
| `0x1c8054c` | 38 | `b89b5e34d6a972debf5933c00e732b1cf476b275d4bcb7f41a9ddeff13c2170a` | C from game `+400` into caller |
| `0xe84190` | 1490 | `fdbe3bfc486e44d9c17d85bcfad0dcac56b725d17090ab8d02a70ee28cee2006` | complete caller including saved C, candidate U and target arguments |
| `0xe8427c` | 61 | `0d4cc1660547c92957657fd9f6ceb5533b7846069e5aed7545f55d2a1dbd97d2` | candidate U global and early guards |
| `0xe84593` | 61 | `3fc9f80633016a82ea9a9a1f979e0db6f92a339ab9af877869e8e636107a5bbe` | counts/Unit aux and C/U call arguments |
| `0xe86fc8` | 727 | `e088228bc6d9f8619295340a829dff3e1e04751ae3df198a1dea477a3ec3dd5c` | saved C/U plus all group-set branches through `e8729a` |
| `0xe87667` | 64 | `fad0884d0020732df3f865259c8c2111a83f66ede7772cfcda207d4dbe834ae5` | representative's signed gun group selects later whole-group pose |

The branch-fragment hash ends at `0xe8729f`; it covers the complete group-set
branches, including the backward common-helper jump. The downstream member
reader separately checks the helper/eligibility/resource code, so this fragment
does not replace that proof.
For actor binding use the complete caller anchor rather than relying on its
two short navigation fragments: the short chunks do not cover the initial
`RSI=C` save and every intervening instruction. Each proposed anchor fits a
two-read, less-than-4-KiB per-poll verification budget.

## Remaining evidence and next acceptance

This audit supplies static branches, native widths and a feasible local-Unit
admission path. It did not read live `C+0xd36`, `M+0x334`, `U+0xee3` or prove
candidate/local Unit equality in the current scene. It does not establish
whether the normal sample uses the single, pair, triple or empty branch.

The next synthetic tests should target branch-byte values 0/1/2, selectors
negative/0/1/2/3/>3, bit-3 pair/empty, current ordinary group disagreement,
candidate/local disagreement despite equal physics owner, native group order,
empty vs missing nonempty lists and each final branch/root/header mutation.
After those tests, the existing unique DMA owner can observe a bounded positive
single-group tuple and confirm all code chunks and source guards. An inactive
actor must still withdraw before dynamic group sampling. No device input is
needed for that acceptance.

Complete group inputs are one source gap. Native cache freshness/update phase,
filtered representative selection across the actual interval boundary,
representative-resource versus physical-barrel identity, downstream group-pose
and world/control equivalence remain separate. In particular the current
diagnostic round-robin member request is not native producer selection and
must retain its existing explicit label.

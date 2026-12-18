# M4 producer groups to all-member eligibility/resource binding

2026-12-18. This increment modifies only the member-reader header/source/tests,
the producer observation's two minimal friend declarations, and this note.
The integrating root owns CMake/Session/pipeline integration and commit/push.
No DMA/KMBox connection, PE execution, native call, new acquisition owner or
input transmission was performed by this worker.

## Connected typed source

`LaunchMemberReader` now has two explicit overloads:

```cpp
poll(const Frame&, const aim::GunGroupInventoryObservation&);
poll(const Frame&, const LaunchProducerGroupsObservation&);
```

The original ordinary selected-group API retains its source checks, original
lease and behavior. `LaunchMemberObservation::source_kind` distinguishes
`SelectedGroupInventory` from `ProducerAccessedGroups`. `source` is valid only
for the former; `producer_source` retains the complete original sealed producer
observation only for the latter. The producer path leaves the old inventory
unverified/default, including a zero launch timestamp. It never fabricates a
per-group ordinary inventory or uses `Unit+0x2c70/+0x2c48` to select producer
groups.

For the producer overload, the reader flattens every guarded requested group's
member array once in the producer's native traversal order. Every fact carries
the true signed `group_index`, member identity and slot. A single batched field
extraction applies the audited P/`+755`/P, integer, lane, resource handle/bank/
order value and `+760` semantics to at most twelve members across all accessed groups.
No group is filtered independently and no candidate list is concatenated after
per-group sorting/deduplication.

`candidate_inputs` retains eligible candidate inputs in original group/member
order, before `produce_candidates` sorting/suppression. Its
`candidate_inputs_complete` flag is true only when **every raw accessed member's
temporary-list admission is known Eligible or known Excluded**. One Unknown
member makes this flag false even when other eligible candidate inputs exist.
All-known-excluded members produce a complete empty input list. Zero-count
groups and the selector-3-empty branch also produce a complete empty input list.
The flag describes known host helper inputs, not proof that the game executed
the producer or emitted that list at the observation instant.

The earlier audited ordinary/temporary/group-pre-order value distinction remains.
In particular descriptor `+0x4a4` belongs to the temporary-list filter and is
not a group-pose gate; missing source values are Unknown rather than false.
The existing host finite/nonnegative ordering value and lane/chunk bounds are unchanged.

## Identity, original time and complete guard window

The producer overload requires matching Frame build, sequence, epoch, telemetry
generation, original start and finish, unique local EntityKey and live registry
evidence. It performs the parent producer proof's same-Memory revalidation
before reading eligibility fields and again after their final guard. The parent
proof covers candidate/local equality, C/Unit/manager roots, exact producer
branch inputs, all requested headers/lists, every member identity/backlink and
muzzle metadata. The member reader additionally captures/rechecks its own
vtable method pointer, owner flags, Frame game/registry/slot/ID and every used
eligibility/resource dependency.

Every own dynamic field is reread at the final byte-equality guard. A mutation
or incomplete read in any group's parent source or any eligibility/resource
dependency withdraws the entire member result and clears candidate inputs and
completeness. Facts keep no admitted result from a failed window. The producer
source's original Frame start, finish and exactly 100 ms deadline remain in
`producer_source`; the member observation's read/guard times are separate and
cannot renew the original lease. It consumes no launch/cache timestamp.

## Sealed parent association and downstream use

The member observation's private proof seals source kind, the unchanged old
source value, every member fact including `group_index`, every candidate's
member/resource/order value bits, candidate input order/completeness, own memory
dependencies and original read/guard times. It also retains the complete parent
observation and the **exact original private parent proof identity**.

`LaunchProducerGroupsObservation` adds only friend access for
`LaunchMemberReader` and `LaunchScheduleReader`; its source implementation is
unchanged. This permits an opaque identity association without exposing a public
proof bypass or making raw capture bytes public.

`LaunchMemberReader::revalidate` for a producer source checks that exact parent
identity and revalidates the parent before and after rereading all member
dependencies. Replacing the parent with another separately collected, valid
parent fails even when it describes the same actor/groups/Frame. Mutated parent
fields, changed leases, modified fact group indices, changed candidate order or
completeness, another Memory instance, destroyed reader connections and source
expiry also fail. Copying the **same** sealed parent observation is allowed.

Downstream pose code must match the explicit representative to a sealed member
fact, select only that fact's actual `group_index`, collect every member of that
group from `producer_source`, and keep the whole member/parent proof around the
pose payload. A representative from group 2 must never be reduced against the
old ordinary selected group 0. The parent/member proof still covers the other
accessed groups' source facts. This increment itself does not choose a timed
representative or publish a pose.

## Bounded reads

The old selected-group API retains its 3 ms, 16-batch, 384-request, 8192-byte
budget and one-batch/192-request/4096-byte revalidation bound.

The producer overload keeps **the same 3 ms deadline and original 100 ms lease**,
with bounded maxima of 18 batches, 768 requests and 16384 requested bytes. The
larger request allowance accounts for up to twelve distinct member dependency
chains (roughly 240 unique spans, read twice) plus two whole-parent revalidation
batches (at most 128 requests each). It does not widen supported source branches
or silently truncate groups/members.

Producer member revalidation is at most three batches: original parent before,
all own dependencies, original parent after. Bounds are 640 requests, 16384 bytes
and 3 ms total; own dependencies additionally have a 384-request/8192-byte bound.
All counters include parent proof reads. The root's optional-work total budget
must still bracket the complete pipeline; these local maxima do not authorize
that pipeline to overrun its absolute deadline.

## Targeted validation

The independent MSVC Release member target was rebuilt with the existing
producer-groups implementation and passed **331 checks**, including the earlier
259 selected-group checks and producer integration cases. No unrelated suite
was repeated. The final two twelve-member cases measured:

| Synthetic branch | Poll batches / requests / bytes | Revalidation batches / requests / bytes |
| --- | --- | --- |
| Twelve ordinary members, native groups `1,2,0` | `10 / 446 / 5052` | `3 / 280 / 3606` |
| Twelve visual-predicate members with aux and indirect containers | `16 / 530 / 5414` | `3 / 322 / 3787` |

The producer tests check native all-group/member order, exact fact group indices,
single/pair/triple and known-empty inputs, all-known-excluded versus Unknown,
all twelve member sources, parent/root/header/backlink/resource mutations,
Frame sequence/epoch/generation/start/finish/registry mismatches, foreign Memory,
typed-field tampering and replacement with another valid parent. Ordinary API
tests continue to pass. These are explicit address-remapped synthetic fixtures,
not retained DMA captures. The new source emitted no MSVC warning.

The root subsequently completed shared product linking and connected this
overload to typed schedule/representative selection and pose chaining; the
new 78-check composition suite also passed. No real positive all-group
eligibility/resource sample was collected by this worker. Real source
acceptance remains open. Complete
helper-input evidence still does not identify an active physical barrel, prove
native producer execution/cache freshness, establish a world firing source or
grant input permission.

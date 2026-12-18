# M4 typed producer schedule evaluation

Date: 2026-12-18. This increment adds a consumable typed source to
`LaunchScheduleReader`, independently of the legacy launch-cache diagnostic.
No DMA connection, native function call, device action or input permission is
performed by this implementation work.

## API and source boundary

`poll(const Frame&, const LaunchProducerGroupsObservation&)` returns
`LaunchScheduleObservation`. It starts from the producer reader's sealed
accessed-group observation, revalidates it before and after acquisition on the
same Memory object, and keeps its exact private proof token. A different
otherwise valid parent cannot replace that token. Frame sequence, epoch,
telemetry generation, build, original start/finish, local EntityKey, registry
header and roots must match. No `LaunchReport`, selected-gun cache, world
launch, physics-owner/cache pointer or JSON reverse mapping is required.

The existing `poll(const Frame&, const LaunchReport&)->Json` body, its
250 ms diagnostic cooldown, counters, retained report and original JSON
fields are preserved. The typed overload shares immutable code verification
state but does not reuse old JSON or retained observations. Its caller owns
sampling cadence.

Typed values retain the original float interval, full native-width first-entry
dependencies, control/context/root identities, clock branch and raw double
clock endpoints plus their actual host sample times. These internal identities
and absolute clocks are for composition; they are not a new address-bearing
diagnostic export. `sampled_ns` and `valid_until_ns` retain the original Frame
lease rather than replacing it with a later schedule or clock read.

## First entry and time selection

A finite interval <= 0 takes `FirstEntry` without reading the first-entry
predicate or any clock. Its `first_entry.evaluated=false` is an unused
predicate, not a false unknown input that blocks the native bypass. For a
positive interval the complete audited e83850 predicate is read at its native
byte/word/dword widths, including every required mode-14 remote/list/member
dependency. A true predicate also takes `FirstEntry` without imposing any
clock prerequisite.

Only `TimeRequired` chooses the audited alternate/context/game clock branch
and reads its double value. Every nonclock dynamic field is reread and
byte-guarded. A running clock may advance: finite, nondecreasing endpoints
with at most a 100 ms same-observation difference are allowed. Clock equality
is not an identity requirement.

Both endpoints call the shared existing
`launch_group::quantize_ordinal(double,float)`. That routine is also used by
`select_candidate` and preserves double-to-float conversion, float division,
floor, valid int32 conversion and the subsequent unsigned modulo boundary.
The typed reader compares the full signed ordinal. Crossing an ordinal is
rejected even if modulo by the eventual filtered count would choose the same
entry. Overflow/nonfinite values are rejected. The original `clock_seconds`
remains available to the pure selection kernel; the guarded endpoint does not
replace it.

## Opaque proof and revalidation

The private proof seals the complete typed record, the originating reader
lifetime, Memory object and exact producer parent proof, plus all original
dynamic dependency bytes. Revalidation requires these seals and the original
lease, brackets current static dependency checks with producer-proof checks,
and brackets the operation's running clock with two new reads. Later clock
samples may verify the same original ordinal; they never update the returned
source clock, sample, or expiry. A later boundary crossing withdraws the proof.

One cooperative 3 ms deadline covers each typed poll or revalidation including
parent checks, guards, quantization and proof creation. Typed work is bounded
to 16 batches, 384 requests and 12288 bytes, including producer-proof
revalidations. Memory calls cannot be preempted; an overrun is rejected when
they return. The containing pipeline must still impose its original absolute
optional-turn deadline, rather than treating these ceilings as extra time.

This observation describes a guarded evaluation snapshot. It does not prove
that the native producer ran at either clock endpoint, updated a cache,
selected a physical barrel, or authorized input. Producer execution freshness
and actual firing-source/common-control equivalence remain separate gates.

## Verification

The unchanged legacy cases are retained. Added synthetic cases create genuine
producer proofs with invented address-remapped Memory; they cover absent
LaunchReport/world launch/cache prerequisites, native first/remote predicates,
unused predicate/clock branches, all clock root choices, legal advancing
clocks, ordinal crossing/overflow, interval races, every remote dependency,
Frame and parent mismatch, foreign Memory, exact-parent substitution, typed
copy tampering, reader lifetime and total-budget rejection. A pure-kernel
consumption case passes the returned clock/interval/predicate directly into
`select_candidate`.

The root agent completed the shared MSVC Release product and schedule-test
builds. All four focused suites passed in 0.17 seconds: **schedule 285 checks**,
member 331, group pose 309 and group kernel 68. Static `git diff --check`
passed. The root's separate connected composition target subsequently passed
78 checks and the product linked successfully; see
[pipeline integration](m4-producer-source-pipeline.md).
No live producer evaluation or physical source acceptance is claimed.

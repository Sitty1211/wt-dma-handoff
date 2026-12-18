# M4 connected producer evaluation pipeline

Date: 2026-12-18. This increment connects previously separate source readers
into an actual bounded native group evaluation. The whole M0–M7 objective
remains active; this does not establish full vehicle/weapon coverage.

`LaunchProducerSourceReader` borrows the existing acquisition Memory. One
private wrapper is shared by the producer-group, all-member, typed schedule
and group-pose readers. It creates no device, worker or second DMA owner.
Its absolute deadline is the earlier of caller-provided original optional
deadline and eight milliseconds from entry. Per-reader three-millisecond
budgets remain. Late native calls are rejected on return; counters include
all nested proof revalidations. Global bounded ceilings are 96 batches,
4096 requests and 65536 logical requested bytes.

## Connected behavior

1. Observe the actual candidate/local Unit and requested producer groups from
   Frame, preserving branch order, original identity and 100 ms Frame lease.
2. Read all bounded raw members in that native order. The new member overload
   consumes the exact sealed producer proof, not invented ordinary inventory
   or a fabricated launch sample. Facts retain real group indices.
3. Require every temporary-list member's admission to be known. Unknown is
   never treated as exclusion. Pass complete eligible inputs once through
   native descending insertion and preceding-only five-percent suppression.
4. Consume typed first-entry/interval/clock dependencies from the same original
   parent. Selection and schedule validation use one shared native float,
   floor, signed32 and unsigned-modulo quantizer. Initial or final ordinal
   crossing rejects even if the modulo candidate index would be unchanged.
5. Pass the selected resource/member to the ordinary pose reader. It resolves
   only that member's actual group, applies its resource ordering value cutoff and
   reduces actual muzzle samples in original order. It does not average the
   entire producer group pool or substitute the ordinary selected group.
6. Revalidate the original schedule after the pose bracket. The original
   member/resource proof brackets pose payload reads. Root guarded status
   requires the composed sources, code gates and deadline; no missing stage
   is replaced with a stale result or Boolean promise.

A complete empty/all-excluded candidate pool is a guarded no-candidate
evaluation and consumes no dynamic time selector. It supplies no selected
resource or local pose. Unknown pools have a distinct
`candidate_members_unknown` result. Finite native numeric output can still
have an unusable basis; that does not become an available local pose.

## Snapshot semantics

`evaluation_started_ns/evaluation_finished_ns` identify the past pose payload
bracket shared by the eligibility/resource and schedule observations. For a
guarded empty pool they identify the member-observation bracket. `finished_ns`
is merely pipeline execution completion. The original source lease is never
extended by any later check.

This is not a report-completion freeze of all game values. A resource/interval
update after the proved payload window does not alter the retained past
evaluation. Updates within the bracket, source-identity changes and clock
ordinal crossings are covered by guards. Eventual device control still needs
the existing final live preflight. No native producer execution/cache update,
unique active physical barrel, common-control equivalence, world muzzle,
ballistic solution, live response or input permission follows from this result.

Session Group diagnostics now call this one component at most once per
250 ms after ordinary publication, retaining the original eight-millisecond
optional deadline and skipping calibration-priority work. Independent paired
round-robin group diagnostics are replaced; the representative is now chosen
by complete candidate insertion and typed scheduling. Pure report helpers
serialize only bounded scalar/count/slot/group facts and clearly label
retained diagnostics `current=false`. The ordinary selected-inventory and old
JSON schedule APIs remain compatible.

## Validation and remaining work

Shared MSVC Release product and four changed component suites passed:
member 331, pose 309, typed/legacy schedule 285, native kernel 68 (0.17 seconds).
The new composition regression is documented separately in
[pipeline tests](m4-producer-source-pipeline-tests.md). Its shared MSVC Release
target and product also built successfully; **78 directed checks passed**
in the new composition suite (0.08 seconds). No unrelated suites
or unchanged inactive live scenario were repeated.

Source contracts and directed component evidence:
[member binding](m4-producer-member-binding.md),
[schedule binding](m4-typed-producer-schedule.md),
[pose binding](m4-producer-pose-binding.md).

The last real connection still reported an unsupported alternate context,
inactive activation and unavailable launch. The online code chunks were
verified in preceding increments, but no positive real all-group member/
schedule/pose combination has been accepted. No new production AIM source is
enabled before that evidence. World/physical muzzle source, full projectile
fields and classification, controls by platform/weapon family, M1 response
and final M7 release acceptance remain open. Private data and binaries stay
outside Git.

The connected source increment was pushed as `94a30d7`; the subsequent
resource-value semantic correction was pushed as
`af9aafcd371a6fca67fc401dfcf881fb790dc071`, both remotely verified. The corrected
clean product is `D:/CodexWork/releases/wt-product-20261218-af9aafc`, with ZIP
SHA256 `2f8315baac924357c5391dd80b5d926b533f8a7fa6febf9f3acf768e71faaf14`.
Embedded source identity and 263-to-generic Group CheckOnly pass; that check
opens no device. The final correction changes only names/diagnostic units,
not sampled offsets or native arithmetic, so established algorithm tests
were not repeated; the product and composition target were rebuilt. Earlier
packages are preserved as historical artifacts, with their misleading
resource-speed diagnostic name explicitly superseded. No unchanged inactive
scene was sampled again.

Next implement the independent actual launch speed, resource mass/caliber/
drag, environment and inherited-velocity tuple from the
[exact projectile-field audit](m4-independent-projectile-fields-next.md).
This can compute from guarded native inputs directly and does not require
the game's cached producer to have run beforehand. Positive real sources,
world/physical pose and final live control gates still apply separately.

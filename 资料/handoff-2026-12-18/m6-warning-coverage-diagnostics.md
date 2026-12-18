# M6 production missile collection and coverage diagnostics

Date: 2026-12-18. This increment continues the existing native Rocket reader and `8bbb543` Collector path. It does not add a second acquisition owner, change native field bindings, run a product process, access DMA/KMBox, or send input. M6 remains incomplete.

## Actual production integration

`Session::publish_missile_batch` already passed native batches through the CPU-only Collector and published its immutable result. The missing part was a sampling denominator: existing `rocket_display_cache`/`rocket_we_sources` described the most recent cache, while the renderer only exposed a current admitted subset. Cached samples were not a count of new input observations.

The Collector now attaches its own `CollectionDiagnostics` to that real output `Batch`. Existing readonly missile rendering consumes it as `evidence.missile_collection`; no new Session scheduling, reads, JSON probe, control branch or standalone contract module is involved.

| Field | Meaning |
| --- | --- |
| `last_batch` | Exactly one Collector publish call, before cache-union expansion. |
| `cumulative` | Saturating uint64 counters since explicit `Collector::clear()`. Namespace/local/clock resets retain this statistics window and increment `resets`; existing explicit clear starts a new window. |
| `batches_ready` / `batches_unavailable` | Fresh admitted source batches versus unverified, missing identity/time, late or republished-union batches. Unavailable includes source-unverified; it is not a DMA failure count. |
| `batches_complete` / `batches_partial` | Source enumeration coverage on admitted ready batches. Their sum is `batches_ready`. This does not establish warning completeness. |
| `samples_seen` | Input rows before cache expansion, including rows rejected with an unavailable batch. |
| `samples_accepted` | New guarded identity/active/position/lease observations admitted into the Collector; source owner/team/target or warning confirmation is a separate gate. |
| `samples_rejected` | Rows rejected by source/batch admission or existing Collector row validation. |
| `samples_unchanged` | Same or older original timestamp for a retained identity/provenance segment; these are not new accepted observations. |
| `withdrawn` / `expired` | Existing positive withdrawal/guarded covered-scope absence and expiry/cache-capacity events, respectively. Namespace reset is represented separately by `resets`. |
| `cache` | Current cached sample, source-bound, same/opposing/self-source and conflict gauges at publication, never cumulative observation totals. `source_fresh_now` states whether that published source batch is still current at rendering. |

Each ordinary counter window satisfies `samples_seen = samples_accepted + samples_rejected + samples_unchanged`. Empty partial pages can preserve a fresh cached sample while all three input-row outcomes remain zero. Redrawing the same immutable batch changes no counters. Incoming diagnostics are overwritten, never accepted as acquisition evidence. No lease or source-binding transition changed.

The sampling population is actual Collector publish calls. Optional scheduler skips, disabled collection and exception paths that clear the mailbox without publishing a batch are outside that population; these counters cannot serve as every-frame uptime or whole-session availability. This increment leaves existing clear/scheduling behavior intact.

## Coverage and local-target semantics

The existing UI now reports `scan_coverage = unknown|partial|complete`, explicitly scoped to the supported native Rocket population. Ready/current native source coverage and `counts_complete` remain separate: a complete source scan with unknown/conflicted target evidence cannot establish a complete local threat count.

- Partial empty result: `导弹扫描不完整，本车目标威胁未知`.
- Complete empty admitted count: `完整扫描未观测到已确认以本车为目标的导弹`.
- Observed unknown target: `导弹已观测，本车锁定关系尚未确认`.
- Unavailable/unverified/stale scans: coverage is unknown and the unavailable/unknown source message remains.

The evaluator also separates `confirmed_other_target_count` from `unverified_target_count`. A source-conflicted row was already excluded from all alerts; it now also prevents `counts_complete`, so excluding it cannot make a false complete zero-threat summary. Only a fresh guarded unique native target reference equal to the full local key produces an alert. Source opposition, seeker tracking, contributor association, proximity and CPA remain insufficient.

## Verification

Extended existing `missile_collector_regression` with denominator conservation, duplicate/older timestamp, cache-only partial page, native withdrawal, expiry, namespace reset, incoming-metadata overwrite and unavailable/late/republished input cases. Extended `live_missile_display_regression` with partial versus complete empty, complete unknown target, conflicted source, confirmed other target, stale/unverified coverage, and the actual Collector-to-readonly-UI path, including repeated redraw without inflation. These are synthetic and do not represent live samples.

The root task executed the shared MSVC Release build and validation: product linked successfully; all 7 related CTests passed (41.54 s total). The relevant missile results were `missile_collector_regression` (0.04 s), `live_missile_display_regression` (0.06 s) and `native_rocket_reader_regression` (0.50 s). The same run also passed the existing legacy assist checks (1,942 checks, 0.01 s), pixel setup (55), Service (269) and runtime (175). `git diff --check` passed for this increment's source/tests. This subtask did not start an independent or shared build. These checks validate synthetic/offline behavior and product linkage; they are not live DMA, local-target or device/input acceptance.

## Still not accepted

The earlier `.15` readonly sample established a guarded opposing source, not a unique local target and not full enumeration. This increment adds production diagnostics and conservative unknown semantics; it does not close real local-target, other-target, target transfer/unlock/disappearance, local replacement or partial-to-complete live acceptance. It does not establish unguided rocket AIM, missile guidance control, bomb/torpedo support or M6 completion. Existing current source and input gates remain authoritative.

# Current product read-only startup and Home discovery latency

Date: 2026-12-18. Product source: `813f3263349b1912e2e85bc2fc8d72b14afe0118`, clean embedded identity. The actual product directory and its unified `Start.ps1` were exercised, rather than a copied research executable. Both runs used explicit Observe and the existing local DMA runtime. No KMBox connection, master, calibration, move or input report occurred. The acquisition process stopped normally after each bounded run; no second acquisition owner was present.

## Product startup evidence

The 38.08-second run accepted the exact `.15` identity and all 17 core anchors, produced 1252 valid and 4 invalid frames, rendered models, and stopped with no render errors. Selected gun and launch were ready in 1104 of 1136 unique diagnostic observations. One complete 30-second diagnostic window was retained, with 890 unique observations and unknown scenario qualification. These observation counts are not duration availability or a qualified 95-percent result.

The current source was T-55AM-1. No in-range admitted enemy was available: selection reported `no_enemy_in_range`, and AIM geometry admission had zero candidates. Consequently no target point, convergence, accuracy or speed improvement is accepted by these runs. The user still needs a near-target fixed-view scene for M1 response acceptance.

This closes the package's actual Observe startup/core/source/render-submission check for this ground-vehicle context. It does not establish visual alignment, Live device behavior, all vehicle/weapon coverage or final M0/M7 acceptance. Original status/session files remain local and ignored.

## A measured acquisition stall

With no matching kernel-file directory supplied, Home's cold discovery failed with `key_code_unreadable`. Across four discovery attempts, eight synchronous module queries consumed 1803.40 ms in total, with a 465.91 ms maximum. The Home stage exceeded 100 ms eight times; the largest following frame publication gap was 493.73 ms. Its advertised 2 ms cooperative budget checks only before entering a vendor call and cannot preempt that call. Publishing the current frame before polling Home does not prevent a delay in the next frame.

The matching local `win32kbase.sys` candidate was then supplied explicitly using the launcher's existing `-HostHomeImages` parameter. Header matching, current code anchors and binding renewal still ran; disk bytes alone did not authorize a key source. A separate 20.11-second Observe window produced 619 valid/2 invalid frames and no render errors. Home reached `ready` with fresh real samples in the live status, and the final session recorded 474 samples, one discovery attempt and no binding failure. Only the initial module query exceeded the 2 ms poll budget (173.41 ms); the other 620 polls did not. No key edge was manufactured and no control input was sent.

This identifies an avoidable source of acquisition gaps, not the exclusive cause of the user's slow-follow report. Core reads and geometry also had isolated long calls; no target-response episode was available to attribute their effect on tracking. Initial module lookup remains synchronous even with a matching disk candidate.

## Implemented preparation/runtime boundary

Cold discovery now has a distinct preparation phase on the same acquisition owner. `HostHomeReader::poll()` defaults to `RuntimeOnly`; explicit `Discovery` must be driven by preparation. Continuous capture admits only an already accepted binding's real key reads and guarded renewal. The runtime admission is checked before every state-machine step, including after a failure in the current poll. Loss of identity, code or session-chain proof withdraws events and requires reconnection; it cannot fall through into process enumeration/module discovery. Late reads and deferred edges retain their original 150 ms lease. Missing candidates remain unavailable until explicit reset/discovery, rather than automatically re-running every five seconds. Reset alone does not permit a runtime poll to discover a source.

Session prepares the source before entering continuous capture, with a five-second cooperative deadline. Existing frames, AIM sources and key queues are withdrawn before preparation; the game identity is checked again before capture resumes. Enabling host-key observation after startup also enters a separate preparation turn and discards the old turn rather than attaching discovered keys to a pre-discovery frame. Calibration priority defers this optional preparation. The existing “连接 / 重连 DMA” action constructs a new source for another attempt; no new connection, input transport or arbitrary key logging was introduced. A vendor call already in progress cannot be cancelled, so the deadline is not a hard latency bound.

## Targeted validation and actual comparison

The Release product and new `wt_host_home_tests` target build. The new `host_home_regression` passes 185 checks in 0.06 seconds using invented process identities, synthetic PE exports and code patterns, and a controlled non-device clock. Both complete EAT and complete code-scan routes reach the original verification stages. The checks cover real release/press admission, held-key suppression, two-second renewals without module discovery, PID/session/identity/code/EAT/read/API/clock failures, initial failure latching, reset without automatic discovery, late samples/final proofs, and pending F6/trigger withdrawal. They never construct a VMM runtime or skip production proof stages. Established unrelated suites were not repeated.

Two separate `.15` T-55AM-1 Observe runs then exercised the changed production binary, one owner at a time:

| Source preparation | Matched local kernel candidate | No local candidate supplied |
| --- | --- | --- |
| Total run | 18.08 s | 18.12 s |
| Preparation | 317.32 ms, accepted | 894.98 ms, unavailable |
| Discovery attempts | 1 | 1 |
| Valid / invalid frames | 557 / 2 | 545 / 2 |
| Runtime Home polls | 559 | 547 |
| Maximum runtime Home poll | 0.816 ms | 0.0032 ms |
| Runtime Home polls above 20 ms | 0 | 0 |
| Home real samples | 559 | 0 |
| Post-preparation source status | ready/fresh in live status | needs_reconnect, key_code_unreadable |

Both runs matched the exact game binding, had zero game revalidation failures and render errors, and stopped normally with KMBox/master/moves/input reports all zero. Missing-file discovery did not retry despite the run spanning multiple old five-second retry intervals. Long module lookups were confined to preparation; accepted-source renewal kept its existing uncached headers/anchors/process/session proof. Other core/geometry acquisition gaps still occurred, so these results establish removal of Home cold discovery from streaming, not an overall latency ceiling or a measured AIM response improvement. No near target was present to finish M1 convergence/accuracy acceptance.

Game availability must be determined through the existing DMA process/PE/anchor validation on the game host. Absence of `aces.exe` from the companion computer's local process list says nothing about the remote game. The local process list is only an advisory check for competing acquisition owners.

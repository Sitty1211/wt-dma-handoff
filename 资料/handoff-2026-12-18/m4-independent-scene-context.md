# M4 independent group inputs across scene-context flag values

This increment changes only `launch_producer_groups_reader.hpp/.cpp`, `tests/launch_producer_groups_reader_tests.cpp` and this new document. It follows the independent [context audit](m4-alternate-context-audit.md). The root separately owns diagnostics, product integration, the single live acquisition owner and commit/push. Existing friend declarations in the producer observation were preserved.

The producer-groups reader now continues its independent C/U/registry/manager/group input verification when `module+0x8036c3b` is nonzero. It no longer reports `producer_alternate_context_unsupported` solely because the native caller skips a cache update in that context. No native function executes, and no cache execution/freshness or active physical muzzle is inferred. The full existing identity, state, group/list, member, slot-backlink, build and original-frame lease gates still apply.

The first read now captures both native-width scene bytes independently:

| Field | Meaning in this observation |
| --- | --- |
| `context_flag_3b` | Raw byte at module `+0x8036c3b`; writers associate it with loaded/temporary hangar context. |
| `context_flag_3c` | Raw byte at module `+0x8036c3c`; writers associate it with hangar loading. |
| `scene_context_observed` | Both bytes and the source tuple survived the observation's final guard. |
| `scene_context` | `hangar_or_transition` if either raw byte is nonzero; otherwise `unknown_noncombat`. A zero pair does not prove combat. |
| `native_cache_update_eligible` | Always false. This reader does not prove the complete native caller execution predicate under any flag value. |

The bytes remain raw unsigned values, not collapsed Booleans. They participate in the same before/after capture and opaque producer proof as every other dependency. A context-byte mutation during acquisition withdraws the group/source observation; a later mutation also fails original-proof revalidation. The proof seal includes both raw bytes, the observed flag, scene label and cache-eligibility field, so typed field changes cannot reuse the original proof. Failures mark the scene unobserved and use `unknown_noncombat`; retained raw values, if any, have no accepted-observation meaning.

The source signature and existing successful membership status remain unchanged. Parent consumers—member reader, typed schedule, actual-group local pose, independent projectile/world source and the unified producer source—retain the whole producer observation and call its exact proof revalidation. They therefore inherit these context dependencies without another public tuple or fabricated inventory. The typed schedule continues to choose its existing native clock branch from both raw context bytes; this increment does not change its clock expressions, interval or ordinal policy. Root's separate diagnostic summary can expose the guarded scene tag/bytes without interpreting them as input eligibility.

This increment deliberately does not touch ordinary `LaunchReader`, legacy cache-owner acceptance, desired feedback, capability, activation, Service, KMBox or device transport. A successfully observed hangar group is an independent calculation source in a labelled scene, not evidence of combat or permission to control. It may reveal the next concrete missing Unit/manager/resource/physics dependency that the former early rejection prevented reading; it does not supply a default for any such missing field.

## Validation

An isolated MSVC 19.44 x64 Release target `wt_launch_producer_groups_reader_tests`, compiled with `/W4 /permissive- /utf-8 /fp:strict`, passed **371 synthetic checks**. The isolated source/build are under Windows Temp; no shared build was used by this agent. The new code emitted no compiler warnings. The full Memory dependency has its existing C4458 shadow warning, and MSBuild reports its normal temporary-output-directory warning.

Directed additions cover raw context combinations `3b={0,1,2,255}` × `3c={0,1,255}`; continued real C/U/group verification; correct label and always-false native-cache eligibility; both context bytes in final acquisition and later proof guards; typed byte/label/observed/cache-eligibility tampering; failed reads of either byte; a known empty hangar group; and a manager-owner mismatch that must still reject. Existing branch-order, bounds, duplicate, source-identity, lease, connection, immutable-gate and per-field mutation tests remain in the same target.

Affected repository targets are `wt_transport`, its producer-group/member/schedule/local-pose/projectile/world/unified-source consumers, and `wt_launch_producer_groups_reader_tests`; the main `WT-DMA` product relinks through the existing library. Root can run the existing component and pipeline targets to verify the copied-parent contracts. No test or implementation outside the four agreed files was changed by this agent, and no DMA/device connection, process/configuration change, commit or push was performed.

## Root integration and bounded real connection

The shared MSVC Release product linked successfully. Only the four affected
producer-group/pipeline/projectile/world suites were run, passing 4/4 in
0.37 seconds (371 / 87 / 514 / 29 checks). Prior unrelated suites were not
repeated. Root added address-free guarded scene fields to the diagnostic JSON.

A newly built 30.075-second Observe window used the existing runtime and one
DMA owner, then exited normally. The `.15` core binding matched; 2,858 valid /
6 invalid frames were recorded with no reconnects, render errors or input
reports. The new projectile 9/9, world 4/4 and internal local-pose 16/16 code
anchors passed. Instead of stopping at the scene byte, the reader reached
`producer_owner_branch_unsupported`: the current Unit did not satisfy the
already supported ordinary-owner branch. This branch was not relaxed.
Activation remained inactive and cached launch returned OwnerUnavailable.
No positive dynamic projectile/world source or new AIM control is accepted.
Raw captures remain private in the local ignored evidence directory.

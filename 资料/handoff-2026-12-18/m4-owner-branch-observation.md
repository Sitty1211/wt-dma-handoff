# M4 guarded owner-branch observation

The producer-groups reader now reports which supported flag-mask branch was observed even when it still returns `producer_owner_branch_unsupported`. This closes the diagnostic gap between a generic rejection and a guarded mask classification. It does not implement the alternate selected-getter source described in [the native audit](m4-nonordinary-owner-source-audit.md), or establish that the current runtime took that path.

Only `launch_producer_groups_reader.hpp/.cpp`, its existing regression test and this document were changed by this increment. The root separately owns JSON integration, the shared build, the single live acquisition owner and commit/push. No device, process, runtime configuration or shared build was operated by this pass.

## Observed fields and mask classification

`LaunchProducerGroupsObservation` adds:

| Field | Contract |
| --- | --- |
| `owner_branch_observed` | True only after existing owner/registry dependencies passed their final byte-equality guard and the original Frame lease check. |
| `owner_flags94_masked` | `u32(Unit+0x94) & 0x18001`; it exposes only the three relevant mask bits. |
| `owner_branch` | Typed `LaunchProducerOwnerBranch` classification below. |
| `owner_branch_read_started_ns` | Monotonic timestamp immediately before the existing batch containing `Unit+0x88`, size 16, which already covers F94. |
| `owner_branch_guard_finished_ns` | Monotonic timestamp after the matching final dependency guard. This is separate from membership `guard_finished_ns`. |

| Enum value | Diagnostic label | Mask predicate, in priority order |
| --- | --- | --- |
| `Ordinary8001` | `ordinary_8001` | `(F94 & 0x8001) == 0x8001`. This takes precedence even when the full `0x18000` mask is also set. |
| `Selected18000` | `selected_18000` | Ordinary predicate false, and `(F94 & 0x18000) == 0x18000`. |
| `Unsupported` | `unsupported` | Both prior predicates false. |
| `Unknown` | `unknown` | No accepted owner-mask observation. |

The labels describe the native **mask dispatch**, not a gameplay platform, selected gun identity, complete caller execution predicate or control permission. In particular, `Selected18000` does not establish that `0xe88ae0` executed, or that its required selected-getter/resource/group/physics sources are available. The prior real observation exposed no accepted mask value; this increment supplies no new live result by itself.

## Partial refusal and complete membership remain separate

The unsupported-owner branch still occurs after the same build, Frame/local-registry identity and owner-state checks. Before returning, it reuses its existing capture's `guard()` and original lease check. Only the five fields above are then published. The status remains `producer_owner_branch_unsupported`.

For this partial result, `guarded=false`, `group_set_known=false`, membership `guard_finished_ns=0`, no groups/requested group indices exist, the group-selection branch remains Unknown, and no private source proof is created. Control, manager, slot-table and group identities are not published as accepted source bindings. The existing manager-pointer bytes are included only because they were already part of that original capture; no manager payload is followed. `scene_context_observed=false` and `native_cache_update_eligible=false` remain unchanged. The scene label remains `unknown_noncombat` because this is only an owner-mask observation.

No new payload address is read. The partial path reads the original five root/context fields and six owner/registry fields, then rereads exactly those 11 dependencies: **3 batches, 22 requests, 192 requested bytes**. The extra final guard fits the existing 3 ms / 10 batch / 256 request / 8192 byte cooperative limits. An incomplete read, dependency mutation, invalid identity/state, exception, expired original Frame or elapsed budget clears the observed flag, mask, enum and both branch timestamps. A failed or stale read never becomes a known-zero mask.

The normal complete-membership path publishes the same classification only after its existing final guard and lease check. Its five new typed fields participate in the private proof seal, and the captured raw F94 bytes were already included in acquisition and later proof revalidation. Changing a public mask/classification/timestamp cannot reuse the original opaque proof. The existing guarded negative-selector result also retains an owner classification after its final guard, while keeping its original unknown-group status and absence of a membership proof.

Consumers must retain the original Frame sequence/epoch/generation, lease and branch read/guard interval when displaying a partial fact. `owner_branch_observed` is an observation made in that interval, not a durable current-value guarantee. It does not enable the ordinary member/schedule/projectile/world pipeline; that pipeline still requires the existing complete group/source proof. No activation, capability, production launch, KMBox or input path was changed.

## Validation and remaining integration

An isolated temporary source/build used MSVC 19.44 x64 Release with `/W4 /permissive- /utf-8 /fp:strict` and passed **626 checks** in the existing producer-groups regression. The new reader/test code emitted no compiler warning; its full Memory dependency retains the existing C4458 shadow warning, and MSBuild reports its usual temporary-directory warning.

The directed additions cover all eight relevant mask combinations with unrelated bits suppressed; ordinary-mask precedence; a separate partial observation interval and untouched membership timestamps; the exact unchanged payload address/size sequence plus final guard; no partial source proof; every partial root/registry dependency mutation; initial and final flag-capture read failures; in-buffer F94 mutation; failed identity/state checks; lease/budget expiry during the partial guard; all five typed field tamper cases; and owner-branch changes during original complete-source revalidation. Existing scene, group, slot-backlink, bounds, lifetime and same-Memory tests remain in the target. `git diff --check` also passed.

Root integration still needs to expose the enum as the bounded label above, preserving `owner_branch_observed`, mask, original lease and both branch times. The root can then run the affected shared targets and, if appropriate, one bounded Observe window through the existing sole owner to obtain a new branch fact. This pass neither repeats the earlier unready scene sample nor claims positive dynamic launch-source acceptance.

## Shared integration and real branch evidence

Root integrated the bounded label/mask, original branch interval and source
Frame sequence/epoch/generation/expiry in diagnostic JSON. The shared Release
product linked and the 626-check owner suite passed; six affected neighboring
consumer/source suites also passed without live input.

A new 20.115-second single-owner Observe window matched `.15`, recorded
451 valid / 4 invalid frames, and exited with zero reconnects, render errors
or input reports. The guarded partial observation returned **selected_18000**,
masked flags `98304` (`0x18000`), with its original read/guard/lease.
This confirms which native owner-mask branch applies to that sample; it does
not infer platform class or producer execution. The ordinary group status
correctly remained `producer_owner_branch_unsupported`, activation inactive
and no admitted group launch bundle. Raw evidence remains private.

The next source work is the independently sealed selected-getter branch in
[the nonordinary audit](m4-nonordinary-owner-source-audit.md), rather than
removing the ordinary pipeline's source condition.

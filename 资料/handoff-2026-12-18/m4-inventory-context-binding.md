# M4 inventory identity and typed-context admission

Date: 2026-12-18. Follows the membership-only producer in `d051427`.

The inventory now retains its owner full key, frame sequence/epoch, telemetry
generation, exact compiled build, manager/slot-array/group-record/group-list
identities, slot count, selected group/mode and fallback branch. Its sample
time precedes the reader's dynamic work; its expiry is capped by the original
core-frame, launch and inventory times. Its final guard time cannot renew that
lease. `current_group_inventory` rejects incomplete or duplicate membership,
wrong backlink/default-header facts, overlong/expired/future/reversed times,
unknown builds, and an invented complete-firing-group assertion.

`WeaponSnapshot` now has an explicit owner and adapts this evidence before the
selected-gun availability gate. Thus a valid multi-member observation can
survive the intentional `multi_gun_cache_source_unbound` refusal without
inventing a selected `WeaponKey`, muzzle pose or launch. `MuzzleSet` copies the
same typed observation; its capability report exposes
`group_membership_ready` independently of selected-source readiness. Copies
must match every member and the original metadata/lease. This is visible in
Service status as bounded booleans/counts, without exposing raw identities.

The inventory does not supply active-member producer selection, eligible
resources, per-member world poses, a complete firing group or common control.
`expected_count`, active world-muzzle members and complete-muzzle capability
remain absent. No group kernel, predictor or sender consumes membership as an
active firing source. Launch refresh and the explicit preview fallback clear
old inventory observations.

## Diagnostic correction

An unattempted read is now labelled explicitly. Launch getter diagnostics
distinguish `not_attempted`, `read_failed`, `final_guard_unverified` and
`observed_stable`; selected-gun extraction reports
`not_attempted_launch_unavailable` after a failed launch. No new DMA read is
needed. The earlier live handoff was corrected: its default getter
`readable=false` followed `source_diagnostics.attempted=false` and did not prove
a failed getter read or a binding regression.

A separate 18.07-second Observe run of the clean `d051427` product package
retained 1,516 valid frames, matched the `.15` identity and stopped normally.
The retained T-55AM-1 had Plan reason `owner_not_active`, activation `inactive`
and launch `OwnerUnavailable`; optional getter inspection was unattempted.
Device connection/master were false, input reports were zero, and render
errors were empty. This establishes current scene unavailability, not a
positive member-source or response result. Raw evidence stays local at
`D:/CodexWork/releases/wt-product-20261218-d051427/evidence/run-20261218-063502-334/`.

## Verification

The Release product and five targeted suites build and pass: selected gun
228, AimContext 57, weapon capability 27, launch observation 44 and dispatch
374 synthetic checks. The new cases cover removal of prior output after a
native guard fails, owner/frame/epoch/generation/build pairing, independent
membership with no selected gun, original lease retention, member/backlink
substitution, and unattempted-read status. Existing unrelated suites were not
repeated. This does not close M4 or all-vehicle AIM.

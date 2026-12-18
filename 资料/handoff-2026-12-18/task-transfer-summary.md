# WT-DMA M0–M7 transfer summary

For day-to-day build, test, package, runtime and security procedures, use the
more detailed [maintenance handoff](maintenance-handoff.md).

This is the current handoff point for transferring the full task-book work to
another engineer or agent.

## Repository and release

- Repository: `D:/CodexWork/wt-replay-missile-warning`
- Branch: `codex/m3-doc-count-sync`
- Remote `main` at handoff creation: `5089683bfcd1848a8689df7a770dfbb56136fc56`
- Current clean package: `D:/CodexWork/releases/wt-product-20261218-09ba1b3`
- Package source: `09ba1b3fa493feea0080f34c2d4d61de1d3cdd6d` (documentation-only
  commit after the source-only implementation)
- ZIP SHA256:
  `68ad4436e43af62c1545c1286037ef984ac41a393719ec295871f56a9c6b6750`
- EXE SHA256:
  `ee0b9be269a5579db7b2d498d31a774d121f4380e0b784a178733d99f6398a38`

The build is x64 Release, game profile `aces-2.63.0.15`, and default mode is
Observe. A clean CheckOnly opened no device and found no known owner.

## Invariants

Keep one DMA acquisition owner. Keep KMBox transport, physical hold, identity /
epoch / generation checks, original timestamps and leases, final preflight,
explicit confirmation, and uncertain-send non-replay. New fields require a
real DMA observation before enabling capability. Observe/Group and synthetic
tests do not authorize control or prove hit accuracy. Do not commit raw DMA
sessions, identity/address data, local device configuration, credentials,
runtime DLLs, models or binaries.

## Latest positive source evidence

The dedicated source-only Observe/Group run is recorded in
`handoff/2026-12-18/m4-source-only-live.md`:

- 20.049 seconds, 526 valid / 3 invalid frames, zero input/reconnects/render
  errors.
- 67 actual selected-source polls.
- 20 complete projectile observations and 20 complete world observations.
- 20 admitted selected calculation bundles; 19 bundle-bearing frames passed
  the final publication boundary.
- 63 body payloads/current checks, 62 enriched frames actually published.
- Zero duplicate, regressed, wrong-run, unmatched or stale-publication events.
- Last guarded world: group 19, one member/slot 0, 11 batches / 222 requests /
  2622 bytes, with the exact sealed projectile-parent resource lineage.
- Last source status: `admitted_selected_group_launch`, 37 batches / 414
  requests / 4490 bytes, diagnostic only.

The source bundle remains `control_ready=false`. It is not yet consumed by
`Session::latest_preview`, and it does not establish physical muzzle, desired
axis, UI alignment, control response or hit accuracy.

## Current next task

Sub-agent `/root/preview_consumer` is auditing/implementing a narrow read-only
preview consumer. It must preserve physical `gun_feedback` / inventory priority
and only return a selected bundle when all of these still match:

1. core Frame sequence, epoch, build, telemetry generation, start/finish and
   registry/local identity;
2. `AdmittedLaunchBundle::current(frame, now)` and its original lease;
3. selected body proof, if used, with its own `current` check;
4. no desired motor, physical muzzle, control identity or input permission.

Required tests cover bundle current, expired bundle, core mismatch, body-only,
and physical-preview priority. Do not turn the bundle into universal AIM.

## Milestone state

- M0: documentation, build identity, package boundaries and geometry baseline
  are substantially present; final live/presentation scope remains.
- M1: acquisition/cooldown diagnostics and counted source windows are present;
  slow-follow response, convergence, overshoot and layered performance remain.
- M2: typed context/prediction/geometry contracts are present; complete live
  source dispatch and independent target-point acceptance remain.
- M3: pixel/legacy split, profile repository, preparation preferences and
  device/session safety are present; full menu/config and live response review
  remain.
- M4: ordinary and selected source readers, projectile/world bundle and one
  positive selected group window are present; actual/desired motor pairing,
  physical multi-muzzle semantics, control and per-weapon acceptance remain.
- M5: WE aircraft/naval arithmetic and selected body observation are present;
  aircraft/helicopter/ship sources, axes, control and live/replay acceptance
  remain.
- M6: missile lifecycle/relationship diagnostics and static selector analysis
  are present; unique current local target evidence and warning acceptance
  remain disabled.
- M7: incremental commits, component packaging and status docs are present;
  final legacy removal, unified release acceptance and full support matrix
  remain.

Do not mark the M0–M7 objective complete from this source positive, one vehicle,
offline reference vectors or a clean package. The next defensible increment is
the strict preview consumer, followed by paired actual/desired motor source
work and then per-family live acceptance.

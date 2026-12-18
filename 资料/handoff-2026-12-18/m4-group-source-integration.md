# M4 member/resource/local-pose integration

Date: 2026-12-18. Full M0–M7 remains active. This is a source-diagnostic
increment, not a newly supported vehicle/weapon class or a response-speed fix.

## Implemented

- Ordinary singleton inventory joins the same typed membership contract as
  bounded multi-member inventory. Its slot-to-gun identity now survives the
  final ordinary feedback guard. Multi-muzzle singleton inventory also reads
  and guards that backlink; neither enables unsupported single-muzzle AIM.
- `LaunchMemberReader` reads the ordinary P/+755/P/integer branches, resource
  handles/banks/order value, distinct temporary-list and gates before the resource-value comparison.
  Its private proof seals source identity/times, derived facts, every sampled
  dependency, exact Memory instance and reader-connection lifetime.
- `LaunchGroupPoseReader` revalidates that proof before and after its own
  guarded ordinary local matrices/slot-roll/indexed-muzzle observation. It
  uses the existing exact-order float group kernel and original lease.
  All-excluded output has no available local pose. Stored default transforms
  and positive-count mechanisms remain explicitly unsupported.
- `--launch-group-diagnostics` requires a real live Observe/AIM-telemetry
  window. It borrows the existing owner after ordinary publication, at most
  once per 250 ms, and uses one shared Memory wrapper for both readers.
  Each stage is capped at 3 ms; both share the original absolute optional
  deadline (`optional_begin + 8 ms`). Late native calls cannot be preempted;
  their results are withdrawn on return. Schedule diagnostics do not stack
  with group diagnostics. Calibration-priority turns skip both.
- Reports are bounded and address-free, preserve original source times and
  explicitly label retained diagnostics `current=false`. Member/resource
  counts and local contribution counts do not enable solver or input.
  Candidate requests rotate through eligible observed members solely to
  inspect possible local helper results. They never claim native producer
  ordering, active selection, complete participating set or world muzzle.

Reader evidence: [member source](m4-member-source.md),
[local pose source](m4-group-pose-source.md).

## Validation

Shared MSVC Release product links successfully. Only affected source checks
were run: member reader 259, selected gun 246 and local group pose 227
synthetic checks. The two reader agents additionally verified their own
bounded source fixtures; established unrelated suites were not rerun.
The existing selected-gun count was 228 before the singleton/backlink cases.

A copied, tested member-only development executable ran once in Observe:
`D:/CodexWork/wt-replay-missile-warning-msvc/m4-group-member-20261218-064520/`.
The final session contains 20.04186 seconds, 1,830 valid frames, four invalid
frames, zero reconnects and no rendering errors. The exact `.15` build
passed and all five new member code chunks verified. The retained local
vehicle is T-55AM-1, application activation is inactive and launch is
OwnerUnavailable. Selected-gun acquisition was correctly not attempted;
member diagnostic is inventory_not_current with zero guarded positive
samples. Device connection/master remained false and input_reports_sent=0.
This does not establish broken getters or a successful resource/group read.
Raw sessions and executable/DLL copies remain local and are not committed.

Clean source `447f439` was packaged with the existing public whitelist and
passed embedded-identity and CheckOnly checks. ZIP SHA256:
`cd82b8c5af0c78b9db73f9f22644a8b8298ae34cb09e68a24c4248cac914187e`.
Its new pose-reader code gate was then checked on the same real connection
in one bounded 18.1319771-second Observe window:
`D:/CodexWork/releases/wt-product-20261218-447f439/evidence/group-pose-20261218-065146/`.
All five member and all sixteen local-pose code chunks verified. The final
session contains 1,610 valid/four invalid frames, no reconnects, no rendering
errors and no input reports; device/master are false. Activation and launch
remain inactive/OwnerUnavailable, so guarded member and pose counts are both
zero. This closes the new online code gate only, not dynamic source or AIM.
That unchanged inactive scenario will not be resampled until new evidence
or a newly added source path makes another read useful.

The generic/263 PowerShell entry now accepts
`-LaunchDiagnostics None|Schedule|Group`, default None. It forwards one
diagnostic mode only in Observe with an AIM-enabled build; CheckOnly exposes
the chosen mode without opening a device. A private scratch copy using the
clean product executable verified 263-to-generic Group forwarding and early
Live+Group rejection; no new test suite or repeat device sample was needed.

## Remaining

The local `.15` caller passes the candidate Unit to the producer; selected
local-group inventory is not proof of that producer's full input group set.
Actual candidate/local correspondence, mode-dependent group selection,
complete participating list, clock-selected representative, cache update
freshness and world/physical muzzle sources still need binding. The new
readers are usable components toward that task, not permission to substitute
a guessed active gun or broaden a source gate. A foreground, actively driven
scenario is still needed for positive dynamic and later response acceptance.

# M3 common control-proposal host protocol

Date: 2026-12-18. Baseline: `e13776f`. This is a typed host-boundary increment,
not a new solver, vehicle source or device permission.

`ControlProposal` is a small immutable record shared by the two current AIM
backends at the Service host boundary. It carries backend, kind, host id,
action counts/duration, connection generation, frame sequence/epoch/telemetry
generation, backend source tags and a bounded host-nanosecond lease. It owns
no target, queue, model, master state, device, retry or confirmation state.

The legacy adapter copies the current frame/Plan identity, selected weapon and
muzzle tags, target id/slot tags and an explicit 100 ms host lease. The pixel
adapter copies the original WE proposal id/tags/counts and calibration kind;
its monotonic-seconds lease is converted once into the same bounded host
nanosecond accounting domain. Nonfinite, reversed, extended or zero-motion
proposals are not current. Raw backend proposal and confirmation objects remain
unchanged and still drive their own response machines.

Both Service send paths create this record and include its backend, kind, id,
generation, tags and lease in the bounded control trace. The record does not
replace existing preflight: legacy still rechecks physical state, frame/Plan/
feedback and native response context; pixel still runs `pixel_preflight` and
checks the original proposal expiry. `DeviceSession` remains the only actual
`move_auto` call site. A common record cannot authorize a write, refresh a
lease or make an ACK a hit proof.

Validation in the MSVC Release tree:

- `wt_live` and the existing Service target build passed.
- New pure protocol test: **20 checks**, including inclusive lease boundaries,
  backend/kind/tag preservation, pixel seconds conversion, invalid/nonfinite/
  reversed/overlong lease rejection and zero-motion rejection.
- Existing Service regression: **269 checks passed**; no device or DMA IO.
- `git diff --check` passed. The common proposal record is now production-
  observable in traces, but a full common host state machine and remaining
  configuration migration are still open.

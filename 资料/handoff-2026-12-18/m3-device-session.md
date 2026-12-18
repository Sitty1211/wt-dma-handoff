# M3 shared device lifecycle and single-dispatch boundary

Date: 2026-12-18. Baseline: `20e6337`. This is a production integration increment
within the full M0–M7 objective, not final M3 or all-vehicle acceptance.

`DeviceSession` now owns the lazy `DeviceFactory`, the one active `Device`,
successful connection generation and input-profile key. Explicit setup performs
the existing connect and physical-monitor subscription once each. A generation
is published only after both correlated setup results and profile-key lookup
succeed. Failed setup is closed and cannot publish usable input; failed cleanup
must succeed before a device can be replaced. Construction, preview and status
do not create a transport or read a private configuration.

The shared component forwards existing physical observations without rewriting
producer/receive/poll times, button validity, motion or evidence generations.
It stores neither a response model nor a target, master, held state, pending
proposal, queue or retry timer. The KMBox protocol/options/config parser and
its existing transport implementation are unchanged.

Both production Service backends now call the same `dispatch_once` boundary,
the sole `Device::move_auto` call site in control orchestration. The existing
KMBoxDevice still delegates that call to its existing Client. A request carries
counts, duration and the original successful connection generation. The host
must first run its unchanged physical-state/latest-frame/profile/target
preflight. The dispatch boundary requires a final time callback; the pixel host
checks the original proposal expiry in its existing seconds domain, and legacy
checks original frame/feedback/Plan leases at dispatch. The pixel connection
epoch comes from the pending proposal's `tags[0]`, not a refreshed generation.

The actual API start/finish times and attempted result are returned to the same
diagnostic channels and backend confirmation ledgers. Preflight and final-time
refusals never become transport attempts or ACKs. Exceptions after an attempt,
uncertain delivery, a failed result with positive sent-byte evidence, or an
invalid completion clock latch uncertainty before any further movement. The
potentially sent command is never replayed. Only explicit successful setup
opens a new generation, which still rejects requests tagged for the old one.
A definite zero-byte NotSent result stays separate from uncertainty and does
not by itself grant a new proposal or retry. Correlated headers retain their
existing meaning; the stricter WE packet/attempt confirmation stays unchanged.

Service retains source/frame ownership, target latch, master/physical-input
policy, backend-specific preflight, final context checks, confirmation and
native response observation. No model is restored or master enabled by
`DeviceSession`. No DMA reader, real device, running game or private config was
operated during this increment.

Validation in the existing MSVC Release tree:

- `wt_live`, the new device-session test, Service and WE runtime targets built.
- Targeted CTest run: **3/3 passed in 64.33 seconds**. Device session: **100**
  synthetic lifecycle/dispatch checks; Service: **269** synthetic plant checks;
  WE runtime: **175** synthetic frame/plant/transport checks.
- Session checks cover lazy construction, setup/monitor failures and exceptions,
  cleanup failure retention, input evidence forwarding, exact counts/duration,
  connection generations, explicit final time/refusal/exception, inclusive
  expiry, movement/clock exceptions, positive-write contradictions and blocked
  replay before/after reconnect. The real KMBox Client is never constructed.
- Existing host checks retain measured calibration, direct/predict follow,
  release and physical-motion final-poll rejection, focus/context withdrawal,
  uncertain delivery, reconnect without inherited arming, and pixel setup/model
  restoration behavior. Unchanged unrelated suites were not repeated.
- Read-only subagent review found three exception/classification gaps in the
  initial component; all were fixed and covered before this final run. Final
  review found no further actionable issue. `git diff --check` passed.

Remaining M3 work includes the common backend proposal/host protocol and
remaining configuration boundaries, plus actual menu/multiple-context/device
response acceptance. This does not establish faster tracking, new platform or
weapon support, unique-local-target missile warnings, or M0–M7 completion.

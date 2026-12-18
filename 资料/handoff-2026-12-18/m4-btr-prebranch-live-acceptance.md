# BTR selected-context prebranch read-only acceptance

2026-12-18. Clean product source `887657858687c52908001b5b03a9af7ddb6b1664`
ran on the existing unique owner in Observe/Group mode for **20.107 seconds**.
The bounded process exited. No KMBox connection, master, calibration or input
was enabled. The run recorded **510 valid / 4 invalid frames**, zero reconnects,
zero input reports and no render errors. The `.15` exact core binding passed.

The BTR-82AT carrier remained state0/controltrue. Unlike the previous
prebranch rejection, the new selected context successfully guarded its native
selector and original-local physics:

- consumed prebranch state: 1;
- original requested group: -1; fallback and actual group: 19;
- selector source: ordinary_fallback; one group member, selected slot0;
- context/representative/physics ready, original source-Frame current at
  collection, 8 batches / 64 requests / 736 requested bytes;
- context pose interval and original Frame lease retained; input eligibility
  and native cache-execution proof remained false.

This is a positive **context/selector/native physics observation**, not a
complete firing bundle. In the retained final probe, projectile work reached
15 batches / 53 requests / 495 bytes and its original budget expired. The
joint collector then withdrew body/launch publication, preserving the guarded
historical context in diagnostics. World preparation did not complete in that
probe. No dynamic mass/speed/world/aim alignment or control is accepted.

The next implementation concern is independent code preparation starvation:
once earlier readers start dynamic work, they can exhaust the optional budget
before later world code verification progresses. Prepare each existing code
gate without unnecessary preceding dynamic payload work, on the same owner
and original limits, then separately retry the complete dynamic chain.
Do not extend the 3ms child / 8ms aggregate deadline or publish an expired body.

The new M1 event recorder also exercised **513 actual AIM attempts** and one
cooldown event. Its non-collision work was 196.7442ms, with expired read budget
and original Frame age224.3951ms. The scheduled cooldown was100ms; the next
attempt started316.0896ms after the triggering start,119.3454ms after finish,
19.3454ms after its deadline. No intervening blocked scheduling opportunity
was observed. This establishes one long read/host-work interval plus the
existing scheduling decision, not that cooldown alone caused slow tracking.
This run has no hold/profile/device-response stimulus or t50/t90 evidence.

Raw observations/identities stay in the ignored local evidence directory.
Only bounded source facts and counts are included here.

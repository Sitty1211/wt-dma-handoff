# M4 live connection evidence

Date: 2026-12-18. This is a read-only live acquisition record; it does not
claim AIM or new vehicle coverage.

## Run

- Product package: `wt-product-20261218-67a202b.zip`
- Game profile: `aces-2.63.0.15`
- Mode: `Live`, 30-second bounded run
- Local evidence: `D:/CodexWork/wt-product-live-67a202b-2/evidence/run-20261218-060733-631/`
- Device input reports: `0`
- Reconnects: `0`

## Observed

The DMA session connected, passed the current 2.63.0.15 identity and code
anchor checks, and published a stable frame stream. The local vehicle was
identified as `T-55AM-1`; the run contained approximately 2,746 valid frames.
Core geometry/ESP acquisition continued, so this is a real-session source
observation rather than an offline fixture.

The AIM source remained ineligible: the launch source status was
`OwnerUnavailable` and the guarded trajectory source was not verified.
Selected-gun extraction was therefore not attempted. The optional getter
diagnostic also had `source_diagnostics.attempted=false`; its default
`readable=false` is not evidence that a getter read failed. No barrel or
projectile feedback was promoted to control input. This run does not
distinguish an inactive retained vehicle from an incomplete weapon binding;
that requires a confirmed actively driven source observation.

Host Home preparation was also withheld because the current live
`win32kbase.sys` had no matching local image and the key-code source was
unreadable. That path is independent of the weapon-source blocker and no
input was sent while it was unavailable.

## Consequence

This run closes the connection/identity observation only. It does not close
M4, M1 response, or all-vehicle AIM. The next implementation step is to make
confirm an actively driven source and then inspect the selected-weapon/owner
binding. A verified live source (or an explicit rejection) is required before
any solver or KMBox path can become input-eligible.

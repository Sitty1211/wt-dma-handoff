# M4 world resource reuse: bounded read-only result

Clean source `487a9320de675bd321ac919fe4287bbdad4734f0`, default Observe/Group,
ran on the existing sole DMA owner for20.102 seconds and exited. It recorded
1940 valid /4 invalid frames, no reconnects/render errors and zero input.
No KMBox, calibration or AIM master was enabled.

The retained BTR-82AT observation has guarded context (group19, one member,
slot0, fallback) and a complete projectile:17 batches /122 requests /1114B,
2.4846ms,30mm,970m/s,0.4kg,drag0.25687,environment/inherited velocity valid.
Core and selected4/13/26 code checks are valid.

World reached `parent_after` after12 batches /214 requests /2602B,elapsed
2.2849ms. Its final parent phase performed3 batches /92 requests /924B in
0.6961ms before expiration. The complete source's37 batches /398 requests /
4450B exceeded the unchanged original absolute parent deadline. That retained
attempt correctly publishes no bundle/body/control. These are retained
per-probe observations, not aggregate source success rates for the whole run.
Ordinary producer's separate rejection remained `producer_owner_branch_unsupported`
(3 batches /22 requests /192B).

M1 recorded631 attempts and zero cooldown events, so this is not evidence for
a new cooldown-triggering spike or a live-follow response improvement. The
remaining immediate optimization is to overlap the already admitted members'
mandatory local transforms/roll with their known-address muzzle headers;
dependent explicit muzzle arrays still need their subsequent read. It must
preserve the exact dependency set and final checks, rather than enlarge leases
or treat the partial world observation as usable.

The clean package is `D:/CodexWork/releases/wt-product-20261218-487a932`.
Its embedded commit/clean identity and Group CheckOnly passed before the live
probe; CheckOnly opened no device and saw zero known owners. ZIP SHA256
`4980c189823c5b45bd0a16f6cc262247bf02988471ec7f9ed1a8ab794ee8ff90`;
EXE SHA256 `a73f3c6932fd9ff875d3c178cff11873bd88194a54203457b9b374690af20270`.
Raw sessions and identities stay in ignored local evidence. This package is
the tested source increment, not the completed M0–M7 release.

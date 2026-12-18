# M4 counted source window: actual calls and publication

Clean source `d0a0a39778615422f96e407e19a17dba7efde914` ran Observe/Group for
20.090 seconds,then exited:520 valid /3 invalid frames,zero input/reconnects/
render errors. One DMA owner, no KMBox/master/calibration. This scene's latest
reader report contains548 raw units; BTR-82AT now selects requested group19.
The ordinary physical source is available in this window. This is not the
earlier lower-load fallback scene, so frame-count/timing differences do not
isolate a code performance regression.

Unlike prior retained-only summaries, the new worker counters cover actual
selected poll calls across this entire run:

| Layer/event | Actual denominator and result |
| --- | --- |
| Collector | 64 polls,25 parent budget expirations,0 admitted bundles |
| Context | 64 calls:4 preparation+60 dynamic;59 guarded/complete |
| Projectile | 37 calls:13 preparation+24 dynamic;0 guarded/complete;27 not called |
| World | 26 preparation calls;0 dynamic;38 not called |
| Body/publication | 35 body payloads returned,current at host boundary and actually published |
| Enriched publication | 64 checks,35 publishable/actual Frames,0 bundle publications |
| Accounting | Zero duplicate/regressed/invalid/wrong-run/unmatched events;zero publications without fresh evidence |

Not-called and preparation are separate from dynamic failures. These are
diagnostic call/event counts, not per-frame all-vehicle availability or control
acceptance. The retained projectile expires during Config after11 batches,
55 requests /537B,1.751ms: its *remaining parent cutoff* is earlier than its
own3ms limit. World's retained code metadata has no call timestamp and correctly
adds no dynamic attempt. Retained summaries do not overwrite aggregate counts.

Normal AIM's latest attempt consumed4.642ms. Both source diagnostics currently
follow it inside the same absolute8ms optional turn. Alternating producer/
selected priority prevents one diagnostic branch monopolizing the other,
but cannot recover the budget already consumed by ordinary AIM. No new lease
or input is justified. The next increment reserves the existing explicit
Observe/Group diagnostic turn for independent source reads, with ordinary AIM
on intervening turns and the original absolute deadline/owner/proof rules.
This is a new affected scheduling change, not an unmodified repeat sample.

The clean package `D:/CodexWork/releases/wt-product-20261218-d0a0a39` passed
embedded identity and Observe/Group CheckOnly (0 known owners,no device).
ZIP SHA256 `857eccab638d066775ae316abddf96c1f08ac0ef0c2019ac13c09c2231825698`;
EXE SHA256 `a01f23f80888dd6a9b7c6531f065d43ec285c637dd49bc2b234485bf810036e6`.
Raw data/identity stays private. This accepts body observations/event accounting,
not group launch,physical muzzle,new control,screen alignment or M0–M7 completion.

The existing physical single-gun path is separately positive in this window:
`WorldVerified`, selected/muzzle/actual world axis and mechanical angle pairing
verified, integrator/applied-cache/matrix-shape consistency true; default muzzle,
no axis locks and parent indices -1. Actual-shot preview is valid and remains
`actual_selected_barrel`, collision unknown due to missing scene. However
`mechanical_model_verified=false`, remote-owner path is active with same linked
Unit, and no input/response/alignment acceptance was performed. It cannot be
attached as the new effective group's desired/control proof or treated as a
general negative-remote subset. These facts belong to this particular current
window, rather than retroactively changing the previous OwnerUnavailable runs.

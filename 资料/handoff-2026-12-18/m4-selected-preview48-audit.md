# M4 selected source: verified cached-preview step domain

2026-12-18. A bounded read-only audit of the supplied `.15` executable closes
the **native cached-preview** 48 Hz contract. It does not establish the
simulation step of an actual projectile entity. The file is the same supplied
`aces (3).exe` identified by SHA256
`a9e6be91cc98a023a19be1107563fd08abfbc0aef27ed71bf545b6052747028b`.
The audit used local pefile/Capstone without executing the image, opening DMA
or operating devices. Addresses below are RVAs; no executable bytes are stored
in this document or its address-remapped tests.

The selected `0xe88ae0` path passes its physics owner and calls initializer
`0x34b93f0` at `0xe891aa`. The already bound 564-byte initializer includes
`0x34b95a0..0x34b95be`: it widens the float clock, multiplies by double
`0x723ec78 = 47.99999856948857` and truncates to the counters at state
`+0x438/+0x43c`. The factor is the reciprocal of the widened float step,
not a separately assumed exact double 48.

In consumer `0x34b9630`, instructions `0x34b96b9..0x34b96d1` perform that
same clock conversion, subtract the original `state+0x438`, and retain the
positive delta as the step count. `0x34b96f6` loads float `0x723de44`, value
`0.02083333395421505` (binary32 1/48), into XMM7. `0x34b9743` copies the
delta to R13D, which is decremented at `0x34b9849` and loops at `0x34b984c`.

The environment conversion is the existing `0x34e6320` called at
`0x34b9c5e`, with density/gravity bytes loaded at `0x34b9c36/3b`. It produces
the existing mode-0 coefficient q and vertical gravity from the resource and
environment fields. The per-step call `0x34b978b -> 0x34ee480` starts by
copying XMM1 to XMM0. For drag mode zero, decrementing ECX produces unsigned
`0xffffffff`, so the unsigned branch goes directly to `0x34eea6e`; the return
preserves that q. It does not substitute another drag-mode calculation.

The guarded loop then performs the existing native mode-0 arithmetic, with
binary32 operation order: x=`speed * dt * q`, factor=`1 + x/(1-x)` (or the
native epsilon fallback), scaled velocity, vertical `gravity * dt`, then
`position += new_velocity * dt`. Those operations are at
`0x34b9793..0x34b9842`; dt is the XMM7 float loaded above throughout. This
closes actual step usage, rather than inferring a rate from a nearby constant.

The distinct call `0x34ba590 -> 0x34e6590` also passes literal float
`0x3caaaaab` as its step at `0x34ba56d`. This corroborates a preview solver
domain but is not required by the new reader's model binding. Actual entity
simulation and its separately observed 96 Hz policy remain separate.

The selected projectile reader now binds `SelectedLaunchStepDomain::NativeCachedPreview`
and rate 48 only after all 13 immutable chunks have passed live double-read
and hash verification, plus a guarded dynamic source. The existing initializer
and converter chunks remain required. Six additional anchors close the loop,
mode-zero dispatch/return, caller conversion and the two time constants:

| RVA | Bytes | SHA256 |
| --- | ---: | --- |
| `0x34b96b9` | 449 | `3d9234ba4fc8350eedc57903a7d59e235cf19e393d4c6d0db8593903340425fc` |
| `0x34b9c36` | 45 | `1a5c9d329b40d292e083cea7132683aa8328b8ba812c9053818725dea4955aeb` |
| `0x34ee4b2` | 14 | `6140c7405e8bfcc6ad093c342f3da8cdb4e1cbfcbb21f2031dd9ac2557cf8a60` |
| `0x34eea6e` | 51 | `eab0f94c583045bde32c875845168619331bd912121048d0ba8233716337d7be` |
| `0x723ec78` | 8 | `964021299c4b25d60422c026b7471b09106049045c06f8fb468f67590ddb8ba7` |
| `0x723de44` | 4 | `a60095c850564375438e204f214ba9ce743365ceb84e0fdf2caec984fb94011c` |

The unrelated 1/96 constant `0x7240950` is not a gate for this source. No
ordinary-reader policy is changed. Consumers must retain the explicit step
domain and must not relabel this rate as verified entity-projectile parity.
The root owns runtime integration and real-read acceptance; this static audit
alone establishes neither live source success nor control readiness.

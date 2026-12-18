# M4 selected-getter composite launch source

2026-12-18. This increment adds `wt/selected_launch_source.hpp`,
`src/transport/selected_launch_source.cpp`, its focused regression and this
handoff. The root owns the existing bundle extension, CMake, Session,
diagnostics, shared build and commit/push. This agent did not alter those
files, operate a process/device/DMA owner, change configuration or commit.
The previous world test was updated only for the separately completed
projectile preparation count/domain: 13 chunks, NativeCachedPreview 48 Hz;
its existing 299 checks passed again with unchanged world implementation.

## One collector and an exact historical joint proof

`SelectedLaunchSourceReader` borrows the acquisition owner's Memory. Its
three child readers share one private Memory wrapper and run synchronously
in context/projectile/world order. The wrapper enforces one absolute
`min(start+8ms, supplied deadline)` interval and cumulative 128 batches /
4096 requests / 65536 bytes, checking limits before forwarding a batch.
Each child additionally retains its own 3ms deadline and original Frame
100ms lease. No thread, device connection or ordinary schedule is created.
Immutable preparation can progress on absent dynamic parents; missing
context/projectile/world proofs cannot admit a bundle.

Composition requires the actual world private proof to pair to the exact
context and projectile acquired in that poll, on the same wrapper and live
reader connections. It retrieves sealed copies and requires all three
current against the original Frame, including registry and unique local
owner identity. Public flags, equal identity tuples, different genuinely
sampled parents or a modified typed result cannot bridge that relationship.

The joint evaluation window is the world's actual
`local_sampled_ns..guard_finished_ns`. World acquisition begins and ends
with exact projectile revalidation. Each such call revalidates the original
context before/after the projectile dependencies; the world also guards all
its own local payload dependencies. Those overlapping observations close
the context/physics, projectile/environment/velocity and actual-group local
inputs over that historical window. Composition therefore performs pure
seal/current checks and no duplicate Memory revalidation. It does not
freeze the running game after the final read or replace later control
preflight.

The 20ms source-skew check uses real context, physics, projectile,
environment, inherited-velocity, local-payload and guard timestamps. The
carrier Frame timestamp is not inserted into this dynamic-source skew
enumeration. The original Frame times still bind identity and impose the
independent `Frame.start+100ms` final expiry. A 21ms-old Frame with freshly
coherent dynamic sources can consequently qualify without renewing expiry.

## Admitted calculation contract

Only the separately verified `NativeCachedPreview` domain with **48 Hz**,
drag mode zero and `ElementZeroTimesOne` speed is admitted. This names the
recovered native cached-preview consumer; it is not the separate 96 Hz
projectile-entity domain and does not change the ordinary source. A native
300 special-speed branch, unknown/unsupported mode, missing velocity or
partial environment leaves the raw world evaluation available but does not
mint a bundle.

The source constructs the existing private `AdmittedLaunchBundle` with
`NativeSelectedGroupReference` and a matching key kind. Its immutable
`selected_world` carries the full exact context/projectile/world evidence,
actual group and muzzle contributions. The effective key binds owner,
epoch/generation/build, distinct control/physics/manager/group identities,
signed group/slot, representative gun, ballistic resource, descriptor,
element-zero identity and lane. Ordinary projectile/world fields remain
empty. No GunFollowIdentity, selected physical feedback, muzzle identity,
temporary candidate or schedule is fabricated.

Launch origin/axis come from the sealed world reference. Speed, mass,
caliber, drag mode/multiplier, inherited physics velocity and environmental
flags/numerics retain their independent original stamps. The existing
`app::native_mode0_environment` performs conversion; the formula is not
copied. Initial velocity uses the normalized group world axis times actual
speed plus the independently verified inherited velocity. Norm, parameter,
finite-value, model/domain, Frame/identity and common-window checks must
all pass. The bundle records the original dynamic sample and pose times,
historical evaluation window, admission time and original 100ms expiry.

`control_ready` is always false. This effective group calculation does not
identify a unique physical barrel, establish native cache execution or
activation, or supply device permission. Existing selected-muzzle collision
and control evidence cannot be inferred from this source kind.

At final publication a late aggregate operation revokes the bundle and
current aggregate availability flags while retaining raw child diagnostics
as historical observations. Final pure bundle/current and outer-deadline
checks occur after constructing all immutable data. Parent-reader lifetime,
Frame/epoch/generation/registry/local-identity changes and the original
expiry invalidate downstream bundle use.

## Focused validation

The focused source regression passed **70 checks**. It exercises the real
three private source readers through the collector, private bundle creation
and production `actual_shot` consumption; the resulting trajectory carries
the group reference without forged physical weapon/muzzle identities. Other
directed cases cover all 16 supported group muzzle samples, an older carrier
Frame with fresh dynamic stamps, missing inherited velocity, unsupported
drag mode, distinct native-300 branch, a different genuinely sampled
context, typed domain/world tampering, selector/physics/registry mutation
during payload acquisition, missing reads, expired/slow outer deadlines,
immutable rejection and originating-collector lifetime. Constructor access
is checked at compile time.

The maximum recorded successful case was **44 batches / 532 requests /
9660 requested bytes**, including every nested acquisition and proof read.
These are wrapper counts, not native transport transaction estimates.
There is no synthetic live-device acceptance claim.

An isolated CMake build at
`D:/Lenovo/Temp/wt-selected-source-be9a0a8797564556921f5578d159ebe5` used MSVC
**19.44 x64 Release**, C++17 and `/W4 /permissive- /utf-8 /fp:strict`, real
source/child/bundle/math/environment, production `shot.cpp`/`launch_source.cpp`
and collision/impact code. For that small link, only the unchanged
`valid(Settings)` and `fresh(timestamp)` utility functions were extracted
verbatim from production `core.cpp` into a Temp file; unrelated prediction
and control code was not stubbed. No helper/fixture binary was committed.
The initial isolated full-core link correctly reported missing unrelated
prediction/control dependencies; the final focused link and 70 checks
passed. No new source warning was emitted; the initial compilation showed
the existing memory/contact shadow warnings and MSBuild's Temp warning.

The root independently reported the actual shared MSVC target and product
link passing, and the same **70 checks / 44 batches / 532 requests / 9660
bytes** against the full production dependencies. This is separate from
the isolated validation performed here. `git diff --check` passed.

Live source acceptance, source-family semantics beyond the supported simple
getter, native MXCSR/FTZ/DAZ/exhaustive bit parity, screen alignment, physical
barrel/control and device event acceptance remain outside this increment.
The root's single existing DMA owner retains all live acquisition authority.

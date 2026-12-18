# M4 independent representative projectile source

2026-12-18. This increment adds an independent read-only projectile-input
reader and targeted rejection tests. The integrating root owns CMake/Session,
shared build, live acceptance and commit/push. No DMA/KMBox connection, native
call, second owner or input was used here.

## API and source contract

`LaunchProjectileReader::poll(Frame, sealed LaunchMemberObservation, sealed
LaunchScheduleObservation)` consumes the same producer parent through both
sealed observations. It rejects a replaced parent even when another valid
observation has identical public fields: the member and schedule producer
sources must share the exact private parent-proof identity. It also keeps the
same Memory instance, reader lifetime and original Frame 100 ms lease.

The result exposes only independent typed projectile inputs:

- representative member/resource identity, producer `group_index` and slot;
- resource `drag_mode`, `mass`, `caliber`, `drag_multiplier` and the raw
  resource ordering value through the representative Candidate;
- actual `muzzle_speed` plus an explicit branch
  (`AmmoElementTimesScale` or `NativeDefault300`);
- environment flags and the three guarded `.15` environment values;
- independently sampled inherited owner velocity;
- per-field validity and sample timestamps, original Frame metadata and
  bounded read counters.

It deliberately does not create `LaunchState`, origin/world validity, a firing
pose, producer-executed proof or input permission. `parameters_known` covers
resource fields, actual speed and environment only; inherited velocity retains
its separate validity bit.

The reader recomputes candidate insertion and native ordinal selection from the
sealed member candidate inputs and sealed schedule. It does not accept a
public selected bool or reuse `Frame::launch`/`C+0x2850` as its source.

## Exact resource and speed paths

The representative resource first fields map to existing `LaunchState` fields:

```text
resource+0x00  u32      drag_mode
resource+0x04  float    mass
resource+0x08  float    caliber / producer ordering value (not muzzle speed)
resource+0x0c  float    drag_multiplier
```

This follows `.15` `0xe87ba8` -> `C+0x2140` and `0x34b9404` copying resource
bytes into `C+0x2190`, which is `LaunchBytes+0x38/+0x3c/+0x40/+0x44`.
`0x34e6320` independently consumes `+4`, `+8` (area factor), and `+0xc` for
the native drag calculation. The ordering value remains the exact float used
by native insertion and group speed filtering; it is never labelled m/s.

Actual speed follows `.15` `0xe8792d..0xe87a1c`: default float `300.0` at
`0x72408d0`; when the checked separate special-resource lookup does not find a
special object, `float(first descriptor element+0x20)` is multiplied by the
guarded scale (`1.0` at `0x6bbc55c`, or ordinary local `settings+0xd0`) and
stored at `C+0x2188`/`LaunchBytes+0x30`. Missing or unsupported reads remain
Unknown; the reader never substitutes 300 for an unreadable branch.

The special lookup uses banks `module+0x80392c8` / `module+0x8039330`, distinct
from the resource banks `0x802f428/0x802f490`. It guards the bank `+0x60` bound,
chunk pointer and entry. The reader uses a conservative host chunk bound and
withdraws unsupported chunks rather than guessing.

## Environment and inherited velocity

The reader evaluates the audited `.15` enable-flag branches from guarded Unit
flags (`+0x90/+0x94`), settings/config pointers and bytes, including the
`+0x64/+0x65`, `+0x35/+0x38`, `+0x2f09/+0x2f0a`, `+0x32d0` and auxiliary
`Unit+0xf10/+0x1d8` branches. Missing branch dependencies are Unknown. The
three live values are read from `0x7ec1ed0` gravity, `0x7ec1edc` reference
density and `0x7ec1ee0` height threshold. Disk initializer values are never
used as fallback.

Inherited velocity is read directly from the producer Unit's `+0xc88` physics
owner, requiring vtable `+0x80 == module+0x33fe9b0` and guarded float64[3] at
owner `+0x1710`. It is narrowed with the existing finite/bounded policy. A
missing velocity does not become zero and does not erase otherwise valid mass,
caliber, drag or speed fields.

## Code proof and bounded I/O

Nine `.15` immutable anchors warm up in separate polls, with two reads and
SHA256 per chunk before dynamic reads: `0xe8792d`, `0xe87a1f`, `0xe87ba8`,
`0x34b93f0`, `0x34e6320`, `0x33fe9b0`, `0x34b9b3f`, `0x72408d0`, `0x7240950`.
The production API has no code-proof bypass; synthetic tests only prime private
state.

Each poll keeps a 3 ms deadline and bounded maxima of 32 batches, 2304 requests
and 65536 requested bytes, including the member and schedule proof
revalidations. Its own captured dependency set is capped at 128 fields/4096
bytes. The original Frame deadline is never renewed. Revalidation repeats the
same parent/member/schedule source checks, rereads the sealed projectile
dependencies and retains the original lease.

## Validation

The shared MSVC Release target passes **514 checks** with genuine private
producer/member/schedule proofs. These include independent caliber versus
actual speed, the filtered/time-selected second gun, 16 environment flag
combinations, positive/negative special banks and the native-300 branch,
known-zero versus unavailable/nonfinite inherited velocity, required-read
failures, final dependency races, exact-parent substitutions, reader lifetime
and original lease expiry. The production API has no proof bypass.

The positive fixtures are address-remapped synthetic memory, not DMA captures.
Positive live parameter observations and an admitted coherent world/projectile
bundle remain pending. This reader does not claim native producer execution,
cache freshness, production source admission or new AIM support.

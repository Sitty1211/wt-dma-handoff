# M4 .15 independent projectile inputs: exact next binding

2026-12-18. Static read-only audit. Only this document was added; no source,
CMake, status, device/owner, build, commit or push was changed. Python pefile and
Capstone read `D:/Lenovo/Downloads/aces (3).exe` directly; SHA256 was rechecked:
`a9e6be91cc98a023a19be1107563fd08abfbc0aef27ed71bf545b6052747028b`.
No executable/native function was run.

## Important correction: resource +8 is not muzzle speed

The `.15` representative resource's first fields map directly to the existing
`LaunchState` ballistic fields:

| Resource field | Native width | Existing `LaunchState` meaning |
| --- | --- | --- |
| `+0` | u32 | `drag_mode` |
| `+4` | float32 | `mass` |
| `+8` | float32 | `caliber` |
| `+0xc` | float32 | `drag_multiplier` |

This is not inferred from plausible values. The exact native copy chain is:

1. At `0xe87ba8`, RCX is `C+0x2140` (the trajectory state).
2. At `0xe87bbd`, RAX is `[C+0x2850]`, the selected resource; `0xe87c3f`
   places it in stack argument 6 before `0xe87c52 -> 0x34b93f0`.
3. Initializer `0x34b9404` retrieves that argument. Instructions
   `0x34b942e/0x34b9431/0x34b9435` read resource `+0/+0x10/+0x1c` in overlapping
   16-byte chunks; `0x34b9439/0x34b943d/0x34b9441` copy them to state
   `+0x50/+0x60/+0x6c`, respectively. Together these copy resource bytes
   `[0,0x2c)` to `C+0x2190` onward.
4. The existing `.15` `LaunchReader` reads `LaunchBytes` from `C+0x2158`.
   Thus its `+0x38/+0x3c/+0x40/+0x44` map exactly to resource
   `+0/+4/+8/+0xc`. `decode_launch` names those fields as above.

The native ballistic initializer independently corroborates the semantics:
`0x34e63e4` reads resource `+4`; `0x34e63ff` reads `+8` and squares it;
`0x34e6408` multiplies by the float pi/4 at `0x724094c`;
`0x34e6410` divides by `+4`; `0x34e6414` multiplies by resource `+0xc`.
That is the caliber-area/mass factor used in drag, not a speed squared.
`0x34e642d/0x34e642f` transfers resource u32 `+0` to the drag-model selector.
This confirms the current mass/caliber/drag meanings. No new absolute-unit
claim is needed to read them; code may conservatively retain `caliber` rather
than introducing a newly inferred unit suffix.

Consequently the earlier `Candidate.resource_speed`, member resource-speed
diagnostics and group-helper speed-filter names were semantically misleading.
The existing **bytes and ordering math** remain correct: temporary insertion,
preceding-neighbor 5% suppression and the group helper's one-sided comparison
all really use resource `+8`. They must use that same ordering value; replacing
it with actual muzzle speed would change the native algorithm. The root is
renaming this quantity to `resource_order_value`, without m/s attribution.
The root completed that rename across typed facts, candidates, comparisons,
guards, reporting and directed fixtures. The Release product and connected
pipeline target rebuild successfully. This correction changes names and
diagnostic units only; offsets, float operations and comparisons are
unchanged, so established algorithm checks were not repeated. Earlier
published M4 notes retain an explicit correction banner where historic
wording is preserved.

## Actual muzzle speed: descriptor element, scale and explicit native default

The actual speed supplied to the trajectory state is XMM6 from
`0xe8792d..0xe87a1c`, not resource `+8`:

```text
scale = float32(1.0)                       // constant RVA 0x6bbc55c
gun_owner = u64(gun+8)
local = u64(module+0x804dda8)
if gun_owner != 0 && local != 0
   && (u32(local+0x94)&0x8001)==0x8001 && gun_owner==local:
    settings = u64(module+0x804b368)
    scale = float32(settings+0xd0)

element = first selected descriptor-lane element
speed = float32(300.0)                     // constant RVA 0x72408d0
if element != 0:
    handle = i32(element+4)
    if handle == -1: handle = i32(element+0)
    // Important: these are NOT the 0x802f428/0x802f490 ballistic banks.
    bank = handle<0 ? module+0x8039330 : module+0x80392c8
    n = u32(handle)&0x7fffffff
    chunk = n>>27
    index = u32(handle)&0x07ffffff
    special_present = n<u32(bank+0x60)
                      && index<(0x80u<<chunk)
                      && u64(bank+8*chunk)!=0
                      && u64(u64(bank+8*chunk)+8*index)!=0
    if !special_present:
        speed = round_float32(scale * float32(element+0x20))
```

Exact instructions: scale default `0xe87938`; local/owner/flags condition
`0xe87934..0xe8796c`; settings load and scale `0xe8796e/0xe87975`; descriptor
lane/container/first element `0xe8797d..0xe879a8`; speed default `0xe879ab`;
signed handle fallback and separate banks `0xe879b8..0xe879d2`; checked lookup
`0xe879d6..0xe87a15`; multiplication and speed assignment
`0xe87a17/0xe87a1c`.

At `0xe87c39`, XMM6 is stack argument 7. Initializer `0x34b9555` retrieves
that float; `0x34b9567` stores it to state `+0x48`, i.e. `C+0x2188`, exactly
`LaunchBytes+0x30`, which the existing reader calls `muzzle_speed`.

The 300 branch is an explicit audited native default, not a guessed stand-in.
A new reader must report which branch it observed and guard every branch
dependency. It must not take 300 because a DMA read failed or a pointer was
unreadable. An observed native bound miss or null special-bank entry may select
the ordinary multiplication branch; a failed read remains Unknown. Conversely,
a present special-bank object selects the 300 branch here; its gameplay
classification was not independently named in this audit. Conservative host
chunk bounds may reject unsupported chunks as Unknown, preserving the same
checked-lookup semantics as the existing member reader.

## Environment flags: directly computable from Unit/settings inputs

The two cached environment-enable bytes are not intrinsic resource fields.
They are computed at `0xe87a1f..0xe87b1d`. Define:

- `K=u64(module+0x804dc80)`;
- `S=u64(module+0x804b368)`;
- `F94=u32(Unit+0x94)`, `F90=u32(Unit+0x90)`;
- raw global bytes `A=u8(module+0x8055830)`, `B=u8(module+0x8055831)`.

For the already supported ordinary producer actor, `(F94&0x8001)==0x8001`,
the exact branch simplifies to the following Boolean nonzero results. This
simplification must not be applied to an unsupported owner branch:

```text
density_enabled = false                  // BPL
if A==0 && u8(K+0x2f09)==0 && u8(S+0x64)==0:
    if u8(S+0x35)!=0 || ((~F94)&0x18000)==0 || u8(S+0x38)!=0:
        density_enabled = true
    else if (F90&0x100)!=0:
        density_enabled = u32(Unit+0x32d0)==0
    else:
        aux = u64(Unit+0xf10)
        density_enabled = aux!=0 && (u8(aux+0x1d8)&0x80)==0

gravity_enabled = false                  // R15B
if B==0 && u8(K+0x2f0a)==0 && u8(S+0x65)==0:
    gravity_enabled = ((~F94)&0x18000)==0
                      || u8(S+0x38)!=0 || u8(S+0x35)!=0
```

Raw S bytes are ORed natively for gravity; preserving their raw values in the
source facts and converting nonzero to bool at the sink is sufficient for the
existing `LaunchEnvironment` interface. Missing K/S/aux dependencies are Unknown
when their native branch consumes them. Null aux is a known false branch, not a
read failure. Branches short-circuited by a global byte need not dereference an
otherwise unused pointer.

The flag assignment order matters: `0xe87c34` passes **BPL density** as arg 8;
`0xe87c2f` passes **R15B gravity** as arg 9. In `0x34b956c/0x34b956f` they
become state `+0x4d/+0x4c`, i.e. `LaunchBytes+0x35/+0x34`. The existing
`decode_launch` names these correctly. At `0x34b9c36/0x34b9c3b` they are passed
to ballistic initialization: `0x34e63b3..0x34e63d2` selects zero or -1 times
the live gravity scalar, independently confirming gravity; the density flag
controls the altitude-density polynomial at `0x34e6328..0x34e638b`.

Numerical environment scalars are already directly bound by `BuildLayout`:

| `.15` RVA | width | Existing field |
| --- | --- | --- |
| `0x7ec1ed0` | float32 | `LaunchEnvironment.gravity_magnitude` |
| `0x7ec1edc` | float32 | `reference_density` |
| `0x7ec1ee0` | float32 | `height_threshold` |

Read these live and guard them, as `sample_environment` already does. Disk
initial values (9.81, 1.225, 18300) are not live defaults to substitute after
failure. The existing `.15` 96 Hz mode-0 implementation/step constant
`0x7240950` can be reused as the computation contract. Reading an arbitrary
`drag_mode` does not expand the solver's existing supported-mode gate.

## Inherited world velocity: same physical owner, independent of cache

The direct producer argument source is `physics=u64(Unit+0xc88)` at
`0xe87bc4`; initializer `0x34b940c` retains it in state `+0x10`. The downstream
ordinary trajectory consumer `0x34b9b3f..0x34b9b90` loads that owner, calls its
virtual `+0x80` getter, and narrows the returned float64 XYZ individually with
CVTSD2SS. The already bound `.15` getter at `0x33fe9b0` copies the 24 bytes at
physics `+0x1710/+0x1718/+0x1720`.

The new reader can therefore directly read and guard Unit+0xc88, owner vtable,
vtable+0x80 == module+0x33fe9b0, and float64[3] at owner+0x1710. No virtual call
or cached `C+0x2150` owner is necessary. Preserve the existing finite/bounded
float64-to-float32 policy and distinguish known zero motion from missing reads.
`Entity.velocity` is not a substitute. The current `LaunchVelocityDiagnostics`
and `LaunchState.inherited_velocity[_valid/_sampled_ns]` provide reusable typed
shapes and conversion logic, but the existing sampling path is intentionally
conditioned on `LaunchReport.success()` and its cache-bound tuple. It is not an
independent fallback when cache owner/model is unavailable.

## What is reusable and the smallest next increment

Do not copy mass/caliber/drag/speed from `Frame::launch` merely because its
lease is fresh. That object came from a cached trajectory payload and carries
no representative member/resource token. `LaunchReport.owner` is physics,
whereas producer `owner` is Unit. Matching these object classes incorrectly
would recreate the source gap. Environment numeric globals and physics velocity
can use existing decoding/admission logic, but independent acceptance must
guard the actual current producer Unit/settings/resource roots.

The smallest useful next increment is one bounded **representative projectile
inputs** observation, not another solver or cache-producer execution detector:

1. Consume the sealed all-group member facts and typed schedule on the same
   producer parent. Recompute the existing pure candidate insertion/selection
   and bind the exact representative member/resource; do not accept an
   unverified public Candidate or a replaced valid parent as authority.
2. Read the representative resource's first 16 bytes, descriptor first-element
   `+0x20`, actual speed-scale settings and the separate special-bank lookup
   inputs above. Produce typed mass/caliber/drag mode/multiplier and actual
   muzzle speed with an explicit audited branch tag.
3. Read the consumed Unit/settings enable-flag inputs plus the three numerical
   globals. Compute the two enable flags locally from those raw inputs.
4. Read the same Unit's physics owner/getter and float64[3] velocity directly.
   Keep this acceptance independent of any existing trajectory cache contents.
5. Put all consumed mutable roots/scalars/bank entries into the terminal guard,
   revalidate the original parent/member/schedule proof across the observation,
   and retain the original Frame lease plus distinct field-read times. Fit the
   work inside the existing owner/pipeline deadlines; no new connection or lease.

A small typed result can hold representative/member/resource identity,
`parameters_known`, actual `muzzle_speed` and branch tag, `mass/caliber/drag_*`,
`LaunchEnvironment`, and independently valid inherited velocity/source time.
Use `LaunchState` field types as a mapping, but do not manufacture its origin,
world tag or `valid` launch permission before the separately proven group pose
and owner-world attachment are integrated.

All these are direct reads plus local native-branch evaluation. **A native
cache-producer run or newly changed C+2850 is not a prerequisite.** The host can
evaluate the audited raw inputs while that native cache is empty or reused.
The true remaining acceptance gaps are live values for these branch sources,
their same-window guards, independent immutable anchors and relevant boundary
tests. Special-bank object gameplay names and unsupported owner branches need
not be guessed; the exact observed native branches can remain explicitly tagged.

## Reproducible anchor hashes

The existing initializer entry `0x34b93f0`, 564 bytes, has SHA256
`2aa670cb87828d394b0c1181ce58ac09d86c4c5d63341c66a331814bcac4ce77`.
Useful precise fragments/new constants from this pass:

| RVA | bytes | SHA256 |
| --- | ---: | --- |
| `0x34b9404` | 65 | `d80e1c1d1d274808634272b076285d458e455592d6d8b28bc977148818f41522` |
| `0x34b953d` | 55 | `214bfd2cad8b7883161aca68b0748939bc4c2bfa9eb580d314a9fdb959686aed` |
| `0xe8792d` | 242 | `7fbfd3396635ed2d315b341e6743271d2f4acbb72cab49b75cfea0bb74c85ae9` |
| `0xe87a1f` | 257 | `edc8d08a0b24ad1e08e15a436722e9ae4f887782cb772c125e8bab9899c10aa9` |
| `0x34e6320` | 363 | `88497734e9c479997b0ff3a0e529d4247a57143f4c81c222e239d6c31dcb586b` |
| `0x72408d0` | 4 | `bfdc115a065d54c11547d050bc55134b079bc62fcb88bff853d2fad5f136b711` |
| `0x6bbc55c` | 4 | `e00e5eb9444182f352323374ef4e08ebcb784725fdd4fd612d7730540b3e0c8c` |
| `0x33fe9b0` | 27 | `e257195372310352ca7e0863dd77d4b98a57dc1524da953ef942a52f136d3d5b` |

The full producer hash and existing `.15` launch/drag/pose anchors remain as
previously documented. These are disk hashes for a subsequent bounded live-code
check, not positive live validation or permission to bypass a source guard.

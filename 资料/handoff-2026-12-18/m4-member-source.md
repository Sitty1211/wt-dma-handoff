# M4 .15 ordinary member eligibility and resource source

2026-12-18. This increment adds `launch_member_reader.hpp`,
`launch_member_reader.cpp` and targeted synthetic-memory tests. It does not
connect DMA/KMBox, create a new acquisition owner, execute the supplied PE,
call a native function, alter Frame, publish a firing pose or grant control.
The integrating root owns CMake, Session integration, live validation and the
eventual commit/push. Other agents' work was preserved.

## Independently checked disk evidence

The local Python `pefile`/Capstone pass read
`D:/Lenovo/Downloads/aces (3).exe` directly. SHA256 is
`a9e6be91cc98a023a19be1107563fd08abfbc0aef27ed71bf545b6052747028b`.
It rechecked the complete `P(gun)` at `0x15b06c0` (237 bytes), true-argument
method at `0x153abd0` (364), temporary-list helper `0xe95c30` (843), and
group admission/resource block `0xe9607f` (299). Their compiled anchors
match the hashes in the existing producer audit except the new fragment:

| RVA | bytes | SHA256 |
| --- | ---: | --- |
| `0xe9607f` | 299 | `a587e42161c298168838167eeb36ebd279fc32a0c50bb7bc8294b2876effb7a3` |
| `0x364535` | 85 | `7f40b153d3b6b92ebc245eb81e9ca7003b361bd33397a7db639afe5f1ef10d3e` |

The second row is an independently found checked consumer of the **same**
two banks `0x802f428/0x802f490`, not a guessed capacity layout. Its exact
lookup gates are:

```text
bank = negative(handle) ? negative_bank : positive_bank
n = u32(handle) & 0x7fffffff
chunk = n >> 27
element = u32(handle) & 0x07ffffff
require n < u32(bank+0x60)
require element < (0x80u << chunk)
require u64(bank+8*chunk) != 0
resource = u64(u64(bank+8*chunk)+8*element)
```

`bank+0x60` is treated as the checked consumer's upper bound for `n`, not
called the chunk's element count. Host `chunk<12` is a conservative bounded
policy, not a native maximum inferred from neighboring bank placement.
Higher chunks are **Unknown**. Bank bound, chunk pointer, entry pointer and
order value all join the final guard. Null/missing/unsupported resources are
Unknown, not valid zero values or exclusion evidence.

Each new reader instance checks all five immutable code chunks in separate
polls, reading each twice and checking SHA256 before any dynamic read.
The relocated vtable method pointer is checked dynamically against
`base+0x153abd0`. There is no public Boolean code-proof bypass; only the
test translation unit defines the private friend access. Construct a new
reader for each connection; do not carry its verified state across binds.

## Read and output contract

`LaunchMemberReader::poll(Frame, GunGroupInventoryObservation)` consumes a
fresh guarded inventory of one to four members and binds its original
owner ID/slot, frame sequence, epoch, telemetry generation, build, original
source times, manager, group record/list, slots and member backlinks. It
also rechecks game/local registry roots, current requested/fallback selector
path and control selection mode. No clock or source lease is renewed.

It evaluates the complete observed `P(gun)` dependencies, preserving raw
negative-key byte truth, initialized `body_dm` key, unsigned table bound,
signed packed index, nibble extraction and native out-of-range false
returns. Missing visual/table/state dependencies and an uninitialized key
remain Unknown. The final byte-equality guard proves the same dependencies
for both successive predicate evaluations. A guard failure clears all
derived admissions/candidates. It does not turn a failed read into false.

The descriptor's signed16 override, ordinary selected-lane integer, lane,
inline/indirect first container element, `+4`/`+0` handle fallback, signed
bank choice, resource order value and `+755/+760` bytes are actual reads. The
`D+0xa8` lane count is a conservative host admission gate: count zero,
count above 256 or lane outside count is Unknown, never a native exclusion.
The output separately records:

- ordinary true-argument admission (P / `+755` / P / integer);
- temporary-list admission, additionally requiring finite
  `abs(D+0x4a4)<2^-23` and a guarded finite nonnegative resource order value;
- group admission before the resource-value comparison, which applies `+760` and **does not** apply
  the temporary helper's descriptor float filter.

The third item still requires comparison against the selected
representative's order value and valid transform samples elsewhere. Its name
intentionally excludes those unobserved proofs. Finite-input gates are host
policy; native unordered comparisons are not used to admit NaN values.
The nonnegative resource ordering value requirement is also explicit host policy,
not an exclusion or sign check attributed to the audited native helper.
Each derived `launch_group::Candidate` retains both the actual member
identity and actual resource identity/order value. Resource identity is not a
physical-gun identity, and selected-group membership is not the producer's
complete multi-group filtered list.

All dynamic dependencies used by an observed branch are reread at the end.
The bounded dynamic budget is 3 ms, 16 batches, 384 requests, 8192 requested
bytes. Ordinary and visual branches share this budget; budget failure is
unavailable, without partial admitted output. No retained result is offered
as a later current observation.

## Opaque proof for the downstream pose window

The observation has a private immutable source proof. It seals every typed
source field/time, every member fact and candidate (including float bits),
all captured memory dependencies, the Memory instance and a weak lifetime
token for this reader connection. Publicly fabricated or modified facts
cannot pass `LaunchMemberReader::revalidate`.

Downstream pose collection can revalidate before payload reads and again
at its final guard. Revalidation returns a typed status and actual
batches/requests/bytes, with a 3 ms, one-batch, 192-request, 4096-byte limit.
It compares all original dependency bytes and original lease; it never
renews the source sample or acquires another owner. Reader destruction,
foreign Memory, mutated fields, unreadable or changed dependencies and
expired source each withdraw the proof. Pose collection must still read
and guard its own muzzle headers/transforms and match original inventory
metadata; member eligibility is not a transform proof.

## Validation and remaining boundary

An independent MSVC Release build under
`D:/CodexWork/wt-m4-member-source-test-msvc` links the new reader/tests with
the existing Memory and gun-follow source; **259 targeted checks passed**.
The integrating root also completed the shared MSVC Release reader/test
build and ran the same **259 checks successfully**. Product linking and
actual-connection acceptance are tracked by the root separately.
Targeted synthetic tests cover
one to four members, original lease retention, mismatched owner/epoch/frame/
generation/build, slot backlinks, requested/fallback changes, final-guard
mutations in identity/descriptor/bank/resource/predicate dependencies,
raw and packed predicate branches, cached-key initialization, integer
override paths, indirect container and fallback handle, negative banks,
bank bounds, unsupported chunks, null pointers, nonfinite values, distinct
helper gates and opaque-proof forgery/lifetime/Memory rejection. The root
will record final integrated count/build and real connection evidence.

No actual live positive member/resource observation was made by this
worker. No claim of complete producer coverage, active-member timing,
physical barrel, group pose, world axis or input capability follows.

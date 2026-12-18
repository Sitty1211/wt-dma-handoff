# M4 native group-world pure math

2026-12-18. This increment adds only `native_group_world.hpp`,
`src/ballistics/native_group_world.cpp`, its focused regression source and
this handoff. Acquisition integration, existing reader changes and CMake are
owned by the root agent. No device, DMA connection, running game, native PE
function or shared build was operated by this increment.

## API and numeric boundary

`native_group_world::evaluate(owner_world, group_local)` consumes two
three-column float32 transforms and returns the world transform, translation,
matrix-derived quaternion in **x/y/z/w** order, reconstructed +X direction
before and after normalization, determinant comparison sums, reflection flag,
chosen sign-mask index, best residual and norm values.

The module performs computation only. It receives no Memory, clock,
representative identity, source proof, field lease, weapon family, muzzle
speed or inherited velocity. A successful numeric result is not source
admission, a unique physical muzzle, native producer execution or control
permission.

`assess(result, ReferencePolicy)` is separate host acceptance. Its explicit
caller-provided minimum quaternion norm squared, minimum direction norm
squared and maximum residual are not native limits. Root's planned reader
policy is `{1e-8f,1e-8f,.5f}`; no such source policy is silently baked into the
conversion itself. Invalid policy, nonfinite arithmetic, degenerate
quaternion/direction and excessive residual have separate availability
reasons.

The input/output types are small `std::array<float,...>` values. The API does
not decode a physics pose or replace the existing pose-reader contract.

## Arithmetic implemented

The transcription follows the independent static notes
`m4-world-quaternion-arithmetic.md` and
`m4-world-forward-native-audit.md`, with each arithmetic primitive returning
a separately rounded float result:

- compose the entire body-world and group-local matrix before converting its
  basis to a quaternion;
- preserve the native basis product/add tree and per-coordinate translation
  trees; translation is not rotated as a direction;
- compute the determinant's positive and negative three-product sums
  separately and compare them directly, then XOR the third column's sign
  bits for reflection repair;
- derive component magnitudes from the four diagonal combinations, retaining
  the sqrt-before-nonpositive-mask behavior on the finite path;
- visit x positive/negative, y positive/negative and z/w
  `++,+-,-+,--` in native order, using a FLT_MAX initial error and strict
  improvement so finite ties retain the first candidate;
- retain the three shared w/z products, separately signed x/y products,
  six off-diagonal squared residuals, all four distinct residual addition
  trees and the fourth candidate's reuse of the first candidate's rounded
  R1+R3 sum;
- normalize only the winning quaternion, using
  `(w*w+z*z)+(y*y+x*x)`, float square root and float `1.f/length`;
- reconstruct the audited +X axis from the normalized quaternion, then use
  the native Z/Y/X norm addition order and float reciprocal. The native
  direction epsilon is retained from float bits `0x20ec1e4a`.

A sign change uses bitwise XOR with `0x80000000`, including zero signs.
The result's selected mask is 0..15, or 16 if no candidate improves FLT_MAX.
The unrepaired world matrix is retained in the output; reflection correction
is local to the quaternion conversion.

Direct PE rereading during this increment confirmed that the world basis
instructions at `34b98b4..34b9b07` accumulate
`add(z_product, add(y_product,x_product))`. The Y and Z translation paths
accumulate their x/y pair, then the z product, then owner translation.
The module uses those actual instruction associations; ordinary affine
composition reassociation is not assumed bit-equivalent.

Nonfinite input or nonfinite finite-path arithmetic is rejected numerically
rather than attempting to reproduce native unordered-candidate behavior.
Finite degenerate results are retained. For example a zero basis produces
the native first tied quaternion `(.5,.5,.5,.5)`, residual 3 and a numeric
+Y direction; the explicit residual policy rejects it as an available
reference. It is not replaced with an identity fallback.

## Independent golden provenance

The golden comment in `native_group_world_tests.cpp` reflects an actual
separate execution, not just frozen outputs from this C++ implementation.

The private `.15` PE was read via pefile and independently decoded with
Capstone over `[0x34c0472,0x34c0b77)`. Its SHA256 was checked as
`a9e6be91cc98a023a19be1107563fd08abfbc0aef27ed71bf545b6052747028b`.
An ephemeral Python instruction interpreter then followed the decoded
instruction operands and control flow. It represented XMM lanes and stack
fields as 32-bit patterns, evaluated scalar operations with numpy.float32,
implemented sign/mask/blend operations and UCOMISS/test/jump state, and
executed the real two sign loops/unrolled candidate blocks. The interpreter
did not call this new C++ helper, execute the PE, or use a second copy of the
same high-level residual equations.

Two recorded tool runs emitted the nonorthogonal and differing-mask
quaternion/residual bit patterns now frozen in the tests. Additional
interpreted identity, zero-basis tie, reflection and composed-rotation
results supported the directed expectations. The interpreter was run through
standard input in the audit session; it was not installed as a project
runtime dependency or committed as a reference binary/script.

This is independent instruction-dataflow evidence for these selected finite
vectors. It does not establish live-native or exhaustive compiled bit parity.

## Focused validation

An isolated CMake project under
`D:/Lenovo/Temp/wt-native-group-world-isolated` built this new source and
test source with MSVC **19.44 x64 Release**, C++17 and
`/W4 /permissive- /utf-8 /fp:strict`.
The executable
`D:/Lenovo/Temp/wt-native-group-world-isolated/msvc/Release/native_group_world_tests.exe`
ran successfully: **42 checks passed**. The new code emitted no compiler
warnings; MSBuild emitted its ordinary warning about temporary output
directories.

The small directed set covers identity +X, a noncommuting body/local
rotation with translated origin and mask 7, reflected third-column repair,
nonorthogonal vectors with winning masks 0/1/2 and exact interpreted
quaternion/residual bits, finite tie order, degenerate native output versus
host residual rejection, nonfinite input, finite overflow and explicit
invalid/strict host policies. Tests do not mirror every statement or add
large generated fixtures. `git diff --check` passed.

The root agent subsequently completed the shared Release product link and
the three focused suites: **math 42 / world 29 / pipeline 87**, all 3/3
passed. The independent run above is the validation performed by this agent.

## Limits retained

No live process MXCSR rounding mode, FTZ/DAZ configuration or FP-exception
mask was observed. The interpreter and compiled tests cover their local
host float environment, not every subnormal/NaN/overflow branch or compiler.
No instruction-level comparison of the complete compiled helper, exhaustive
rounding search or native function execution was performed.

A finite scalar transcription and selected independent golden checks do not
close acquisition identity, same-window source pairing, lease/skew,
physics-pose decoding, full muzzle inventory, projectile semantics, actual
launch velocity or screen/control acceptance. Those remain with their
existing reader and production contracts. This module supplies a reusable
numeric implementation without widening any source capability.

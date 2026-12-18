# M4 .15 world-matrix quaternion arithmetic order

2026-12-18. Independent read-only static follow-up to
`m4-world-forward-native-audit.md`. Only this new document is written.
No implementation, existing handoff, test, build, process, DMA connection,
device or input state was changed.

The private PE was read, not executed:
`D:/Lenovo/Downloads/aces (3).exe`, SHA256
`a9e6be91cc98a023a19be1107563fd08abfbc0aef27ed71bf545b6052747028b`.
Local pefile and Capstone decoded the complete range
`[0x34c0472,0x34c0b77)` (1797 bytes). All addresses below are RVAs.

## Scope and notation

The input is the already **world-composed** three-column basis:
`M[0..2]` first column, `M[3..5]` second, `M[6..8]` third.
Translation does not enter this conversion. Native output quaternion order
is x/y/z/w; the current C++ helper's array order is w/x/y/z and must be
mapped explicitly.

Every `add`, `sub`, `mul`, `div`, and `sqrtss` below is one float32
instruction result. In particular `mul(mul(a,b),c)` has two separately
rounded products. `neg(v)` means XOR the float sign bit with
`0x80000000`, preserving the sign choice for zero. It is not multiplication
by -1 or subtraction from zero. Do not contract/reassociate expressions.

The following transcription covers the finite admitted arithmetic path.
Native NaN/Inf comparison and FP-exception side effects are described where
relevant, but are not proposed as usable source admission. Finite inputs can
still overflow an intermediate; a host may reject those explicitly.

## Determinant sign: compare sums, do not subtract a determinant

At `0x34c04a0..0x34c0515` the native path calculates:

```text
P2 = mul(mul(M4, M0), M8)
P1 = mul(mul(M5, M1), M6)
P0 = mul(mul(M3, M2), M7)
positive = add(add(P0, P1), P2)

N1 = mul(mul(M4, M2), M6)
N2 = mul(mul(M3, M1), M8)
N0 = mul(mul(M5, M0), M7)
negative = add(add(N0, N1), N2)

if positive < negative:
    M6 = neg(M6)
    M7 = neg(M7)
    M8 = neg(M8)
```

The comparison uses the two sums directly, not
`positive-negative < 0` and not a factored cofactor formula. The register
instructions at `0x34c0515/528/52e/53c` use the same ordered comparison for
finite values: blend the third column's first component, then conditionally
XOR the other two. Equality, including equal signed-zero sums, leaves the
third column unchanged.

For unordered values the SIMD compare/blend and scalar branch are not
identical to a simple C++ less-than branch; that unsupported path is not
claimed reproduced. Reject nonfinite determinant intermediates rather than
using this finite pseudocode to assert native NaN behavior.

All remaining M6/M7/M8 references below use the repaired values.

## Diagonal magnitudes and the native zero mask

The exact reused subexpressions at `0x34c0555..0x34c062f` are:

```text
a01 = add(M0, 1.0f)
a84 = add(M8, M4)

rx = sub(a01, a84)
ry = sub(add(M4, 1.0f), add(M0, M8))
rz = add(sub(1.0f, add(M0, M4)), M8)
rw = add(a84, a01)

X = magnitude(rx)
Y = magnitude(ry)
Z = magnitude(rz)
W = magnitude(rw)
```

`magnitude` has this instruction ordering:

```text
temp = mul(sqrtss(radicand), 0.5f)
mask = ordered_compare_less_or_equal(radicand, +0.0f)
result_bits = and_not(mask, bits(temp))
```

For finite radicands its returned value is +0 for radicand <= 0, otherwise
the rounded half-square-root. Native sqrt is executed *before* the
nonpositive mask, so `sqrt(max(0,r))` is an output-value convenience only;
it does not reproduce FP exception behavior for a negative radicand.
The negative candidates are precomputed by sign-bit XOR:
`Xn=neg(X), Yn=neg(Y), Zn=neg(Z), Wn=neg(W)`.

The four sign combinations in the current helper are structurally correct;
a generic formula alone does not establish the following residual arithmetic
or the determinant comparison above.

## Shared products and six residuals

Native sign-selection preparation at `0x34c0637..0x34c0674` computes these
three products once:

```text
wzPP = mul(W,  Z)       // stack +110
wzNP = mul(Wn, Z)       // stack +100
wzPN = mul(W,  Zn)      // stack +0f0
```

For each outer x candidate (`X`, then `Xn`), calculate in this order:

```text
xzP = mul(x, Z)         // stack +48
xwP = mul(x, W)         // XMM10 on entering the y loop
xwN = mul(x, Wn)        // stack +44
xzN = mul(x, Zn)        // stack +4c
```

For each inner y candidate (`Y`, then `Yn`), the ordinary products are:

```text
xy  = mul(y, x)
yzP = mul(y, Z)
ywP = mul(y, W)
ywN = mul(y, Wn)        // calculated by the second unrolled candidate
yzN = mul(y, Zn)        // calculated by the third unrolled candidate
```

Use these two residual primitives; the doubled intermediate is calculated
once and reused within each primitive:

```text
plus_residual_sq(a, b, matrix_value):
    t = add(a, b)
    t = add(t, t)
    t = sub(t, matrix_value)
    return mul(t, t)

minus_residual_sq(a, b, matrix_value):
    t = sub(a, b)
    t = add(t, t)
    t = sub(t, matrix_value)
    return mul(t, t)
```

`Rk` below is the squared residual against `M[k]`, not a matrix
reconstruction element. Each row is evaluated in the listed
R3, R6, R1, R7, R2, R5 order; products shared above are retained.

| z/w candidate | R3 | R6 | R1 | R7 | R2 | R5 |
| --- | --- | --- | --- | --- | --- | --- |
| Z / W | minus(xy,wzPP,M3) | plus(ywP,xzP,M6) | plus(xy,wzPP,M1) | minus(yzP,xwP,M7) | minus(xzP,ywP,M2) | plus(yzP,xwP,M5) |
| Z / Wn | minus(xy,wzNP,M3) | plus(ywN,xzP,M6) | plus(xy,wzNP,M1) | minus(yzP,xwN,M7) | minus(xzP,ywN,M2) | plus(yzP,xwN,M5) |
| Zn / W | minus(xy,wzPN,M3) | plus(ywP,xzN,M6) | plus(xy,wzPN,M1) | minus(yzN,xwP,M7) | minus(xzN,ywP,M2) | plus(yzN,xwP,M5) |
| Zn / Wn | reuse first row R3 | plus(ywN,xzN,M6) | reuse first row R1 | minus(yzN,xwN,M7) | minus(xzN,ywN,M2) | plus(yzN,xwN,M5) |

Here `plus` and `minus` in the table mean the squared-residual primitives,
not an unrounded algebraic expression. There are only six off-diagonal
residuals; the diagonal elements choose magnitudes but are not added again
as three more errors.

Importantly, do not replace `wzNP` with `neg(wzPP)` or similar
algebraic sign shortcuts in a claim of instruction-level reproduction.
The native program separately multiplies the signed operands shown above.
The fourth candidate reuses the first candidate's **already rounded
R1+R3 pair**, not a recomputed product for `Wn*Zn`.

## Four distinct residual addition trees

The unrolled error sums are precisely:

```text
// 0x34c0738..0x34c0803: z=Z,  w=W
S13 = add(R1, R3)                  // XMM0, survives all four candidates
S76 = add(R7, R6)
S52 = add(R5, R2)
E0  = add(add(S76, S13), S52)

// 0x34c083c..0x34c0906: z=Z,  w=Wn
S63 = add(R6, R3)
S71 = add(R7, R1)
S52 = add(R5, R2)
E1  = add(S52, add(S71, S63))

// 0x34c0942..0x34c0a04: z=Zn, w=W
S63 = add(R6, R3)
S71 = add(R7, R1)
S52 = add(R5, R2)
E2  = add(S52, add(S71, S63))

// 0x34c0a3f..0x34c0aad: z=Zn, w=Wn
S76 = add(R7, R6)
S52 = add(R5, R2)
E3  = add(add(original_S13, S76), S52)
```

A sequential loop over matrix indices `[1,2,3,5,6,7]` changes these
roundings. Even a balanced six-term tree used identically for all four
candidates is not this program.

The R1/R3 residuals for the first candidate are computed around
`0x34c0744..0x34c079d`; their sum is held in XMM0 until
`0x34c0aa9`. This explains the otherwise surprising reuse in E3.
The second and third candidates instead accumulate their R6+R3 and R7+R1
pairs in another order before adding R5+R2.

## Candidate visit order, replacement and ties

Initial best error at `0x34c0674` is the disk float **FLT_MAX**
(bits `0x7f7fffff`, RVA `0x723bdd0`), not +infinity.
The initial saved best x/y/z/w values are all +0.

Visit:

```text
best_error = FLT_MAX
best = {+0, +0, +0, +0}             // x,y,z,w

for x in [X, Xn]:                   // x positive, then sign-XOR negative
    for y in [Y, Yn]:               // y positive, then sign-XOR negative
        consider(x,y,Z, W,  E0)
        consider(x,y,Z, Wn, E1)
        consider(x,y,Zn,W,  E2)
        consider(x,y,Zn,Wn, E3)

consider(x,y,z,w,error):
    if error < best_error:          // finite admitted path
        best = {x,y,z,w}
        best_error = error
```

This is equivalent to masks 0..15 with bit 3 negating x, bit 2 negating y,
bit 1 negating z and bit 0 negating w. The four finite comparisons at
`0x34c0808/090b/0a09/0ab1` use `UCOMISS; JAE skip`.
A finite tie retains the earlier candidate; an error exactly FLT_MAX
also leaves the initial zero candidate. Do not replace the bound with
infinity or use <= for updates.

Native unordered UCOMISS has different branch behavior from C++ ordered
`error < best`; those exceptional candidates are not usable-source
behavior claimed by this transcription. A host nonfinite/error threshold
is separate admission policy and should be labelled as such.

## Normalize the winning candidate only

The exact dataflow in `0x34c0aea..0x34c0b77` is:

```text
xx = mul(best.x, best.x)
yy = mul(best.y, best.y)
yx_sum = add(yy, xx)

zz = mul(best.z, best.z)
ww = mul(best.w, best.w)
wz_sum = add(ww, zz)
norm2 = add(wz_sum, yx_sum)

if norm2 == +0.0f:
    out_x = out_y = out_z = out_w = +0.0f
else:
    length = sqrtss(norm2)
    inverse = div(1.0f, length)      // float division, not double 1.0/length
    out_w = mul(best.w, inverse)
    out_z = mul(best.z, inverse)
    out_y = mul(best.y, inverse)
    out_x = mul(best.x, inverse)
```

The normalized values are written x/y/z/w. The zero-norm native branch is
not a `norm2<1e-8` policy; finite nonzero values use the division path.
An extra near-zero/nonfinite/error-limit rejection can remain a conservative
host gate, but is not native arithmetic or evidence of native acceptance.

This stage does not normalize each trial candidate before computing errors.
The later +X launch-forward construction and its own normalization are
separate and already covered by the preceding forward audit.

## Direct differences from the current C++ helper

The helper inspected at this audit's start still uses:

- a factored determinant with subtraction rather than the two compared sums;
- six reconstructed errors added sequentially for every sign mask;
- +infinity as initial best instead of FLT_MAX;
- `static_cast<float>(1.0/std::sqrt(best_n))`, which promotes division
  through a double literal, instead of an explicit rounded float division;
- host rejection thresholds on determinant finiteness, norm and residual,
  which are source-admission policy rather than instructions in this kernel.

Its third-column repair target, diagonal combinations, x/y/z/w mask
ordering, strict finite tie policy, world-first composition and +X
reconstruction are structurally aligned. That fact does not establish
bit parity while the arithmetic above differs.

## Evidence ranges and remaining parity work

| Half-open RVA range | Bytes | SHA256 |
| --- | ---: | --- |
| 34c0472..34c0545 | 211 | 1db853231bbeafff2ff179febb2b8f4cb6a86e1795c610558939327670b9412e |
| 34c0545..34c0674 | 303 | 3303213791e11f20dbcffadcab343fd8ef614dd8df440a862ab3cfe21a9f9808 |
| 34c0674..34c0aea | 1142 | 9bd37952e5c742d00c9b346a33dfa84a419373e851ba0c848599f59e5178e989 |
| 34c0aea..34c0b77 | 141 | 0ebcfcd0e614d08ea3964b3103289d5c126e2623268571c4af50aaaaeef36ef3 |
| 34c0472..34c0b77 | 1797 | bb093dea72a5a4c8b70138fa70a1a5e0f9d3e426752c60d49911e74bc9a12dee |

Constants were independently read as 1.0f at `0x6bbc55c`, 0.5f at
`0x6bbc504`, four sign masks at `0x6bbc510`, and FLT_MAX at
`0x723bdd0`. No raw PE bytes or live identities are added here.

The finite scalar expression order and tie order are recovered above.
What is **not** established is an implemented/compiled parity result:
there is no new C++ port, instruction emulator/native-reference vector
comparison, cross-compiler disassembly verification or exhaustive rounding
test in this task. The live process MXCSR rounding/FTZ/DAZ settings and
floating exception behavior were not observed. World composition and the
physics quaternion decoder have their own arithmetic contracts; closing
this local conversion cannot by itself establish parity of the complete
world reference or prove a physical launch/control source.

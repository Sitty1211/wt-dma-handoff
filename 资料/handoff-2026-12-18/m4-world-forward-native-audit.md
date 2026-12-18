# M4 .15 exact world quaternion and launch-forward audit

This is a read-only follow-up to the world-source implementation review. The root owns the four world-source implementation files exclusively during this pass. Only this audit was added; no shared world code, device, DMA owner, build or commit was changed by this pass.

The supplied PE was read with local pefile/Capstone without execution: `D:/Lenovo/Downloads/aces (3).exe`, SHA256 `a9e6be91cc98a023a19be1107563fd08abfbc0aef27ed71bf545b6052747028b`. All addresses below are `.15` RVAs. Arithmetic notation `add/mul/sub/div` denotes an individually rounded float instruction; reassociating an expression is not asserted equivalent. Constants are disk evidence, not live state.

## Definite result

The native launch direction is the **+X first basis axis reconstructed from the normalized quaternion of the full world-composed group matrix**. Identity world matrix produces quaternion `(x,y,z,w)=(0,0,0,1)` and forward `(1,0,0)`, not `(0,0,1)`.

The implementation reviewed before this audit used a local-quaternion/world-vector path and a +Z-style formula. Neither is the decoded native path. The parent must first form `worldTM=ownerWorld*groupLocal`, then run the native determinant/sign-residual quaternion conversion on that full world basis, then reconstruct and normalize the +X axis. Nonlinear reflection repair, branch selection, float operation order and residual ties mean that converting local first and rotating afterward cannot be labelled native equivalent.

## Full world matrix precedes quaternion conversion

`0x34b93f0` receives the group local matrix in R9; `0x34b9410..0x34b9426` copies all 48 bytes into state `+0x18..+0x47`, while `0x34b940c` retains the physics owner in state `+0x10`. The producer supplies that physics owner from `Unit+0xc88` at `0xe87bc4`.

The later consumer `0x34b9630` loads `[state+0x10]` at `0x34b96a7`, loads its vtable, and calls virtual `+0x58` at `0x34b96b6` with output at stack `+0xc0`. The `.15` bound implementation `0x33fe970` adds `0x2d70` and calls `0x5763d0`, which constructs a 48-byte body-world matrix from double XYZ and float XYZW quaternion. This independently establishes physics pose, rather than Unit display position.

`0x34b98a0..0x34b9b36` combines that body-world matrix with the state group-local matrix and writes the full 48-byte result to stack `+0x100`. For each local basis column `p` and owner rows stored as consecutive column triples `O`, the result basis component is:

```text
world_axis[row] = add(mul(p.z, O[6+row]),
                      add(mul(p.y, O[3+row]), mul(p.x, O[row])))
```

The component additions are emitted as `(p.x*O0 + p.y*O1) + p.z*O2`; the expression above uses the shared direction helper's commuted scalar additions. Signed-zero bit parity of those commutations is not newly claimed here.

Translation is written to stack `+0x124/+0x128/+0x12c`:

```text
Tx = add(add(mul(O[6], localT.z), mul(O[3], localT.y)),
         add(mul(O[0], localT.x), O[9]))
Ty = add(add(mul(O[7], localT.z),
             add(mul(O[4], localT.y), mul(O[1], localT.x))), O[10])
Tz = add(add(mul(O[8], localT.z),
             add(mul(O[5], localT.y), mul(O[2], localT.x))), O[11])
```

The call setup at `0x34b9bb4..0x34b9bd7` passes:

```text
RCX = physics owner
RDX = output state at stack+0x140
R8  = full worldTM at stack+0x100
R9  = inherited float3 at stack+0xb4
stack arg5 = float bits 0 (explicitly written as dword zero)
stack arg6 = actual muzzle speed copied from state+0x48
```

`0x34c0404` retains R8 in RBX. Therefore every matrix load at `0x34c0472..0x34c049b` belongs to the world-composed matrix, not the local input.

An independent constructor/consumer supplies the same ordering: `0x34bbf2a..0x34bbf40` stores the local matrix; `0x34bc21c..0x34bc222` resolves the physics object and `0x34bc22a` calls virtual `+0x58`; `0x34bc22d..0x34bc49c` builds the world matrix; `0x34bc520` passes it to the same `0x34c0390` function.

## Quaternion register and storage mapping

The normalized quaternion just before `0x34c0b77` is:

| Register | Component | Native output |
| --- | --- | --- |
| XMM4 | x | `[out+0x10]` |
| XMM1 | y | `[out+0x14]` |
| XMM2 | z | `[out+0x18]` |
| XMM3 | w | `[out+0x1c]` |

The sign-selector stores its winning unnormalized values at stack `+0x34=x`, `+0x28=y`, `+0x2c=z`, `+0x30=w`. `0x34c0aea..0x34c0b2c` computes quaternion norm squared as:

```text
nq2 = add(add(mul(w,w), mul(z,z)), add(mul(y,y), mul(x,x)))
```

At `0x34c0b33..0x34c0b42`, zero norm keeps all four output components zero. Otherwise `0x34c0b47..0x34c0b65` uses `1.0f / sqrtss(nq2)` and multiplies w, z, y, x individually, then maps them to the registers above. Nonfinite input admission is a host policy; native unordered floating comparisons are not evidence that NaNs form a usable launch reference.

## Every forward-construction instruction

Let x/y/z/w below denote the normalized quaternion in the table above. This is the exact dataflow from `0x34c0b77` through `0x34c0bc1`:

| RVA | Instruction effect |
| --- | --- |
| `34c0b77` | store x to output `+0x10` |
| `34c0b7c` | store y to output `+0x14` |
| `34c0b81` | store z to output `+0x18` |
| `34c0b86` | store w to output `+0x1c` |
| `34c0b8b` | XMM5 = w |
| `34c0b8e` | XMM5 = mul(w,z) |
| `34c0b92` | XMM2 = mul(z,x) |
| `34c0b96` | XMM6 = w |
| `34c0b99` | XMM6 = mul(w,y) |
| `34c0b9d` | XMM2 = sub(mul(z,x), mul(w,y)) |
| `34c0ba1` | XMM2 = add(XMM2,XMM2) = forward Z |
| `34c0ba5` | XMM1 = mul(y,x) |
| `34c0ba9` | XMM1 = add(mul(y,x),mul(w,z)) |
| `34c0bad` | XMM1 = add(XMM1,XMM1) = forward Y |
| `34c0bb1` | XMM4 = mul(x,x) |
| `34c0bb5` | XMM3 = mul(w,w) |
| `34c0bb9` | XMM3 = add(mul(w,w),mul(x,x)) |
| `34c0bbd` | XMM3 = add(XMM3,XMM3) |
| `34c0bc1` | XMM3 = add(XMM3,-1.0f) = forward X |

Thus the reconstructed direction is:

```text
X = add(add(mul(w,w),mul(x,x)), add(mul(w,w),mul(x,x))) - 1.0f
Y = twice(add(mul(y,x),mul(w,z)))
Z = twice(sub(mul(z,x),mul(w,y)))
```

The X line denotes a single saved inner value doubled, not two separately evaluated inner expressions.

`0x34c0bc9..0x34c0be9` squares the three reconstructed components and computes:

```text
length = sqrtss(add(add(mul(Z,Z),mul(Y,Y)),mul(X,X)))
```

`0x34c0bed` compares length to float `module+0x722d930`, disk bits `4a1eec20`, approximately `4e-19`. `XMM0` was zeroed at `0x34c0b30` and remains zero unless `length > epsilon`. For a finite greater value, `0x34c0bf6/0x34c0bfe` assigns `XMM0=1.0f/length`; otherwise the native reciprocal remains zero.

The remaining dataflow is:

| RVA | Instruction effect |
| --- | --- |
| `34c0c02` | factor = mul(reciprocal_length, float speed at stack `+0x218`) |
| `34c0c0b` | XMM2 = mul(Z,factor) |
| `34c0c0f` | XMM1 = mul(Y,factor) |
| `34c0c13` | XMM0 = mul(factor,X) |
| `34c0c17` | XMM2 = add(mul(Z,factor), inherited.z) |
| `34c0c1c` | XMM1 = add(mul(Y,factor), inherited.y) |
| `34c0c21` | XMM0 = add(mul(factor,X), inherited.x) |
| `34c0c25` | store final world launch velocity X to output `+0x20` |
| `34c0c2a` | store final world launch velocity Y to output `+0x24` |
| `34c0c2f` | store final world launch velocity Z to output `+0x28` |

A world source can expose the normalized `(X,Y,Z)` reference before actual-speed scaling and inherited-velocity addition; a launch velocity must consume the independently bound actual speed and inherited velocity. The raw resource `+8` ordering/caliber value is not this speed.

## Origin is separate from forward

`0x34c041b` invokes the physics virtual `+0x80` getter. The next instructions convert the float stack arg5 (time offset) to double and multiply each returned double velocity component by it before narrowing to float:

```text
origin.x = add(float(velocity64.x * double(time_offset)), worldTM[9])
origin.y = add(float(velocity64.y * double(time_offset)), worldTM[10])
origin.z = add(float(velocity64.z * double(time_offset)), worldTM[11])
```

`0x34c0454/459/45e` perform those additions; `0x34c0463/468/46d` write output `+4/+8/+0xc`. The audited calls explicitly pass zero time offset, so finite velocity inputs give the already composed group world translation. These origin writes are unrelated to the forward/launch-velocity writes at `+0x20/+0x24/+0x28`; treating them as one field would mix origin and momentum.

## Conversion constants and ordering facts

The determinant correction/sign-residual conversion itself begins at `0x34c0472`. It computes the positive and negative three-term determinant sums separately, compares them at `0x34c0515`, and flips all three components of the **third matrix column** when the determinant is negative. This conversion must see worldTM. It then obtains absolute quaternion components from four diagonal combinations (before candidate normalization):

```text
x_abs = 0.5f * sqrtss(max(0, sub(add(M0,1), add(M8,M4))))
y_abs = 0.5f * sqrtss(max(0, sub(add(M4,1), add(M0,M8))))
z_abs = 0.5f * sqrtss(max(0, add(sub(1,add(M0,M4)),M8)))
w_abs = 0.5f * sqrtss(max(0, add(add(M8,M4),add(M0,1))))
```

The instructions use `cmpless/andnps` after sqrt to force a nonpositive radicand's magnitude to zero. The sign candidate loops visit x positive then negative and y positive then negative; for each pair, z/w combinations are tested in order `(+,+),(+,-),(-,+),(-,-)`. Every replacement is a strict residual improvement; a tie retains the earlier candidate. The error consists of the six off-diagonal terms, not all nine matrix elements. Each of the four inner candidates has its own unrolled addition association in the native instructions, so a generic sequential float sum is not by itself a bit-parity implementation. The winning candidate is normalized only **after** sign selection at `0x34c0aea..0x34c0b77`.

| Constant RVA | Disk value / role |
| --- | --- |
| `6bbc510` | four sign masks `0x80000000`, used by XOR |
| `6bbc55c` | float `1.0`, reciprocal and diagonal combinations |
| `6bbc504` | float `0.5`, quaternion magnitudes |
| `6bbc564` | float `-1.0`, reconstructed forward X |
| `723bdd0` | float `FLT_MAX`, initial residual bound |
| `722d930` | float bits `4a1eec20`, forward-length epsilon |

## Reproducible bounded hashes

| RVA / size | SHA256 |
| --- | --- |
| `34c0b77`, 189 | `98c153c7ac6f5909b44c5d564f2b66417c60db2ac89670928b22952c994532b6` |
| `34c0aea`, 354 | `af4d1445b75502b4ec4300e9939019371e7acf0987c487835850f9d37080e33f` |
| `34b96a7`, 18 | `6fecada05af5ab309d76a0e9355b9a46ca69b2732d43e90bd184e148e2e0060f` |
| `34b98a0`, 671 | `fa443b086527898112bc4004b9b1323f4ffb241598b84acc01c6ea52f441216d` |
| `34b9b99`, 67 | `071442a0ce27d817fd5e01a75b4d87f73d7c6ce86d9f9580a519af3f06daf37d` |
| `34c0472`, 1981 | `d0007357f07883c28d8b91671a9cde826da5232fc65a05406ab2af72c027dde6` |

These hashes describe disk ranges and do not replace production live immutable verification or evidence for a usable source. No raw bytes were added to the repository.

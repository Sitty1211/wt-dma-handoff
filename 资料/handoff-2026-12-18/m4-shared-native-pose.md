# Shared native physics pose math

The existing LaunchReader pose decode, zero-quaternion special branch and
float-associated origin/direction conversion now live in pure
`wt/native_pose.hpp` and `src/ballistics/native_pose.cpp`, linked through
`wt_aim_math`. The cached path consumes the same helpers as the new independent
world source. This prevents duplicate conversion implementations without
changing any DMA read, identity gate, numerical operation or lease.

The helper retains explicit float operation boundaries, the existing 0.01
quaternion-norm tolerance and bounded double translation conversion. Native
direction conversion ignores translation; origin conversion includes it.
No source, freshness, aircraft-axis convention or control capability is
granted by pure numeric conversion.

Shared MSVC Release and the existing 44-check launch-observation regression
passed after the move (0.02 seconds). Separate world-source integration
checks also exercise identity/zero-quaternion and transformed axes. No
unrelated tests or unchanged inactive game samples were repeated.

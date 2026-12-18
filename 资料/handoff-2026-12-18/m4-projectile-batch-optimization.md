# Selected projectile same-Capture batch optimization

The selected projectile reader retains its atomic proof contract. This
increment only combines two reads that are independent after their branch
predicates are known:

1. non-native-300 speed element `+0x20` with the environment flag bytes;
2. gravity settings `+0x38` with environment globals and the physics pointer.

Both groups remain in the same `Capture::fields`; the final dependency guard,
context parent revalidation, child 3 ms deadline, collector 8 ms deadline and
original 100 ms lease are unchanged. Lookup chains and conditional pointers are
not reordered or guessed. No dynamic values are retained between Frames and no
partial proof is exposed to world, AimContext or control.

## Validation

Root built the affected MSVC targets and ran both regressions: selected
projectile **1426 synthetic checks** and selected source **211 checks** passed
(CTest 2/2, 0.06 seconds). The selected source peak remains 44 batches / 532
requests / 9660 bytes in its existing address-remapped fixture. The first
source test failure was a fixture assertion corrupting the projectile anchor
instead of the world anchor; after correcting that test-only address, both
suites passed. No DMA, KMBox or product process was used for this increment.

This optimization does not establish the BTR dynamic projectile source. The
latest real read still ended with the independent projectile budget expiry and
withdrew body/launch publication.

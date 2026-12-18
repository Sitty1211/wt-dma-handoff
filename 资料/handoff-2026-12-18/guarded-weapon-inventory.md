# Guarded weapon inventory before active-member binding

The current .9/.15 selected-gun reader still rejects `multi_gun_cache_source_unbound` and `multiple_muzzles_unsupported`. This increment uses those failure branches to publish bounded, separately guarded diagnostic metadata on the existing acquisition owner.

For a multi-gun group, at most four unique member identities and muzzle headers are read, then the original roots, selectors, group, member list and each member header are reread before publication. For a single gun with multiple muzzle transforms, at most four rigid local transforms are read and similarly guarded. Both paths stay inside the existing eight-batch, 80-request, 4096-byte and 3 ms cooperative budget.

The result does not choose an active member, bind the cache producer's time-selected weapon, publish world-space axes, prove common firing-group control or populate typed selected feedback. Over-budget, changing, invalid, duplicate or late observations are withdrawn. No second DMA connection or runtime restart was used.

Validation: `.63 selected gun` has 120 synthetic-memory checks over .9 and .15, including duplicate/foreign owner, group/muzzle-header changes, malformed transforms and budget limits. `gun_selection263_regression` passes in the shared Release build. These checks establish the adapter contract; no new cross-vehicle live acceptance is claimed.

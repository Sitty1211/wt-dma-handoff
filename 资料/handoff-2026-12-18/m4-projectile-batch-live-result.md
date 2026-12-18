# Projectile batch optimization live result

The latest Observe/Group read-only window used the optimized selected projectile
reader in the existing unique owner. It ran **20.043 seconds**, recording
1944 valid / 4 invalid frames, zero input, reconnects or render errors.

- Selected context: guarded, state1 ordinary fallback group19, 8 batches / 62
  requests / 734 bytes; original-local body remained current and within its
  original lease.
- World immutable code: 26/26 prepared.
- Selected projectile: code 13/13 prepared, but dynamic work still ended as
  `selected_projectile_budget_expired` after 20 batches / 91 requests / 747
  bytes. No partial parameters were published.
- Parent source remained within its 8 ms aggregate deadline and returned no
  admitted bundle; the world stage reported `selected_sources_not_current`
  because the projectile proof was absent.

The batch merge preserved all source gates and improved the scheduling state
(body/current context and world preparation remain available), but did not
close the projectile dynamic source. No control, KMBox, hit or all-vehicle
acceptance follows from this read.

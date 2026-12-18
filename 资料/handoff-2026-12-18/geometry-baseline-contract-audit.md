# Geometry baseline read-window contract

Date: 2026-12-18. This audit changes synthetic test scheduling only; the production geometry reader and its freshness/identity gates are unchanged.

The `warm three-batch cache` failure was an outdated read-window expectation. A warm current reader performs four independent batches:

1. Identity/visual/resource/tree/Data-header discovery (no world sample).
2. Local mutable tree or resource-generation refresh immediately before the payload.
3. Pose payload and world sample (or separate world sample with `late_world_sample`).
4. Full identity/visual/resource/Data/world/tree or owned-pose guard.

The original tests injected races at `calls+3`, which now targets the payload/world batch rather than the final guard. A world mutation there was consequently sampled consistently by both world reads and did not exercise a race. Temporary trace instrumentation confirmed the actual warm fixture order and was removed before the final build.

The fixture now identifies a full guard by its independent identity, world and Data-header read targets. Race and unreadable injections count these guard phases, so optional discovery/cold/local-refresh batches cannot move the injection to an unrelated read. Warm-cache checks assert the explicit local refresh and payload/world targets as well as the final full guard. World-only retry still requires a new world sample followed by a full guard; tree/world observations remain independently executed, with no same-batch repeated address pretending to be two observations.

All existing outcomes remain asserted: changing tree/world/owned-generation/matrix data is rejected or recovered only within the configured retry budget; changed identity and unreadable guards withdraw parts; world-only retries do not reread payloads; full retries refresh changed poses; late-world separation changes timing without reducing bytes or comparison strength. Seven additional per-field final-guard failures (identity, visual root, visual fields, resource, Data header, world and tree) each withdraw previously accepted warm geometry.

Validation on `D:\CodexWork\wt-replay-missile-warning-msvc` Release:

- `wt_geometry_tests`: 78 checks passed.
- `geometry` and `geometry_build263` CTest: 2/2 passed.
- `git diff --check`: passed.

No raw DMA, captured game identity, device access, runtime binaries or intermediate files are part of this change.

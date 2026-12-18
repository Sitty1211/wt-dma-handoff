# M4 .15 first-entry predicate source

Date: 2026-12-18. This increment is a static-source and guarded diagnostic
change only. It does not execute the game PE, connect DMA, send KMBox input,
or enable a launch/controller capability.

The supplied `.15` PE is `D:/Lenovo/Downloads/aces (3).exe`, SHA256
`a9e6be91cc98a023a19be1107563fd08abfbc0aef27ed71bf545b6052747028b`.
The first-entry predicate at RVA `0xe83850` is 158 bytes and hashes to
`14c32e8c95c6a4e577f44f73015397123c3ee844ed9cf40c73cc8477c795c325`.
Its mode jump table is RVA `0x725dc1c`, 120 bytes, SHA256
`a89c093cd22b6d66daec93ebece8cb471b11b3f9b3f29b927dbb8ad6286407fe`.

The exact predicate is retained with native widths and ordering:

* global game `+0xf3` bit 0 must be set;
* candidate root `+0xf08` is a `u16` and value 4 returns false;
* mode is a `u32` at control `+0x488`;
* table modes 2, 5 and 31 return true; mode 14 enters the remote branch;
  modes 12 and 13 return true; all other modes return the raw fallback byte
  at control `+0x98`;
* mode 14 reads remote `+0x2de`; when it is 1, the `u32` index/count and
  list pointer at control `+0x484/+0x2f0/+0x2e0` are checked, followed by
  member `+0x44 == 4`. Missing or invalid dependencies remain unknown.

`LaunchScheduleReader` now performs these reads only after the existing build,
owner, registry, frame and launch guards. Every gate dependency is reread in
the final same-poll tuple guard. The diagnostic JSON reports
`first_entry_gate_evaluated`, `first_entry_gate_value`,
`first_entry_gate_reason`, `selected_policy`, `selected_policy_known`, and
`time_selection_required`. These fields never set `input_eligible`,
`active_member_bound`, `selection_ordinal_available`, or producer freshness.
The existing `<=3 ms` poll budget, `<=4 KiB` code-verification and `<=2 KiB`
data byte limits are retained. The data batch ceiling is eight to accommodate
the complete mode-14 dependency chain (58 requests on the complete path,
under the unchanged 64-request limit). Mode 14 reads/guards the fallback byte
alongside its index/count/list fields even if the member later proves type 4;
this is a conservative host prerequisite, not an extra native branch.

Synthetic schedule tests cover native scalar widths, direct/masked/fallback
modes, complete mode-14 success and fallback branches, invalid dependent
pointers, each gate field changing in the final guard, clock bounds,
non-finite interval, incomplete reads, independent table hash rejection and
existing cooldown behavior. The source tuple keeps the timestamp from before
its first dynamic root read, rather than relabelling all gate fields with the
later clock-read time.

The integrating root completed the MSVC Release product build and two related
CTest suites: schedule 170 and group math 64 synthetic checks, 2/2 passing in
0.07 seconds. Unchanged unrelated suites were not repeated. An independent
static review directly decoded the predicate, table and producer interval
branches; no remaining mismatch was found.

A separate 18.08-second actual `.15` Observe window passed all four live code
chunks, including the mode table, with no code rejection. The game identity
and anchors matched, 1643 valid/4 invalid frames were produced, game identity
revalidation had zero failures, rendering had no errors, and the process
stopped normally. The retained T-55AM-1 entity was not an active owner:
`LaunchReport` was `OwnerUnavailable` and selection was `owner_not_active`.
Consequently this window attempted zero dynamic schedule observations and
kept gate value/policy unknown. It proves live immutable binding and correct
unavailable withdrawal, not a positive dynamic gate or complete member
selection. Device connection, master, moves and input reports were all zero.
Raw session/status data remain local and ignored. No nearby-target or response
acceptance follows from these facts.

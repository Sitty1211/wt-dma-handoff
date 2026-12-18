# M7 cleanup audit: stale R-series labels

Date: 2026-12-18. Audited source `6ca3dad30c96417ebfd66a33280ea3318bbec2db`.
M0–M7 remains incomplete; this handoff records a documentation-only cleanup
candidate and does not claim the M7 release gate.

## Candidate and replacement

`wt-dma/README.md` had four English labels that called R16.1/R16/R15.3 the
“Current source preview” and R11/R10.1/R9.1 the current or previous release.
The maintained product entry is now the unified `wt-dma/Start.ps1` (with
`Start.cmd` and the explicit `Start-263` forwarding alias); current build,
launch and capability information is maintained in `docs/LAUNCH.md`,
`docs/STATUS.md` and `docs/SUPPORT.md`. The R documents and version-specific
`Start-R8`/`Start-R13`/`Start-71` launchers remain available as historical
compatibility material and were not removed or renamed.

The README was minimally changed to make the R files a historical index,
point readers to the current documentation, and mark the R8/71 launchers as
version-specific compatibility entries. No CMake rule, script, WE module,
device path or production source was changed.

## Call and replacement checks

- `rg` over the repository shows the R launchers are still explicitly
  installed under `WTLegacy` and referenced by their historical README and
  handoff files; therefore they are not dead code and remain in place.
- `rg` shows `Start.ps1`/`Start.cmd`/`Start-263` and the three current docs are
  the maintained entry points. `docs/LAUNCH.md` confirms the current `.15`
  profile, Observe default and CheckOnly/Live gates.
- `git diff --check -- wt-dma/README.md` passes.

This was a read-only documentation boundary check; no build, CTest, package,
runtime process, DMA owner or KMBox session was started. The README wording
change cannot establish live support, source validity, or M7 release
reproducibility. The remaining install/component and full M0–M7 acceptance
work stays open.

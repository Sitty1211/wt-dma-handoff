# M1 historical evidence audit and read-only source-window preparation

Date: 2026-12-18. Audited source baseline: `8df22a7`. This audit reads existing local evidence and source only. It did not start or stop a program, open DMA/KMBox, change a device/profile/menu, rebuild, or send input. The following bounded summaries contain no player identity, entity address, device address or credentials. Preparation commands below have not been executed by this audit.

## Evidence location and current owner

- Latest local run pointer: `D:\CodexWork\wt-replay-missile-warning-msvc\latest-launch263-run.txt`.
- Its target is `we-263015-full-20261217-233317` under that build directory. Its private `status.json` and final `session.json` were last written at 00:27 on December 18. Private `menu.json`, device INI and saved pixel model remain in that run directory.
- The last run used the explicit game profile `D:\CodexWork\wt-replay-missile-warning\wt-dma\config\aces-2.63.0.15.json`. The recorded core binding passed exact anchors, identity match, stable header and readable recheck. This is historical evidence; it does not establish the game build currently running on the host.
- No `WT-DMA.exe`, matching WT/capture/PureDMA process, or Python process was returned by the local process-name audit. Absence of these names is not a cross-machine device lock. Recheck immediately before starting the single owner; do not run a standalone probe alongside it.
- Known potential local acquisition entry points include `WT-DMA.exe`, `wt_capture.exe`, `wt_inspect.exe`, `puredma_capture.exe`, `puredma_capture_v2.exe`, renamed WT-DMA packages and Python DMA probes. The existing launcher guards only WT-DMA and the two PureDMA names, so that guard alone is incomplete for renamed/research tools.

All 22 existing direct child `*/status.json` files inspected under the active build directory lacked both `aim_v2.diagnostic_counter` and `aim_v2.diagnostics`. No newer M1 live-counter run was found there. The three current M1 handoffs also label live baseline acceptance as pending. The tracked tree at the audited baseline has those handoffs but no separate M1 runbook.

## What the latest run proves

The final session reports 916 move attempts and 916 correlated header ACKs. Its trace metadata reports 917 events, 853 evictions, a 64-event capacity, zero calibration commands and 916 tracking commands. The retained final 64 events are all tracking moves with successful preflight, dispatch and correlated ACK. Delivery uncertainty is false in the final WE status. These observations establish a working transport path, not a hit, response quality, uninterrupted availability or whole-session throughput.

The retained events cover **2.6846482 seconds only**, with one source context and one target context:

| Retained-tail measure | Bounded result |
| --- | --- |
| Maximum absolute axis component, counts | 1: 19 events; 2: 14; 3: 12; 4: 3; 5: 6; 6: 10 |
| Euclidean movement magnitude | median 2.1180 counts; mean 2.9090; p95 6.0; maximum 6.0828 |
| Consecutive dispatch-start interval | minimum 19.2373 ms; median 28.6889; p95 101.8624; maximum 174.0168; mean 42.6135 |
| Transport-call duration | median 8.9255 ms; p95 9.0026; maximum 9.0439 |

Percentiles use the nearest-rank method. Dispatch intervals use the 63 successive pairs in this tail. They must not be presented as whole-session send rate or as the cause of the longer gaps. The final saved settings have WE speed 100, smoothness 65, maximum step 8 and automatic setup disabled. Settings may have changed earlier in the run; this audit does not bind each retained command to a contemporaneous settings sample. The legacy `max_counts_s=220` setting does not measure WE output rate.

The earlier `we-acceptance-20261217-151230` final tail is a different 64-event window spanning 2.2591369 seconds. It has 13 events at maximum component 6, median dispatch interval 24.713 ms and maximum 234.4 ms. Its saved settings are speed 80, smoothness 65, maximum step 6 and automatic setup enabled. Neither retained tail reproduces the task book's earlier one-of-64 saturation observation; the time windows differ. No tail justifies a whole-run saturation percentage.

## Why this does not yet explain slow barrel movement

| Layer | Available evidence | Remaining attribution gap |
| --- | --- | --- |
| Source and target availability | The older 74-row prediction-hold JSONL has explicit missing-target, no-frame and selected-gun pauses. A later 10-row loaded summary also contains source and profile interruptions. | These are approximately two-second status samples. They are not acquisition-frame or unique-observation availability denominators. No full-window source-age distribution is retained. |
| Plan age and validity | Final run status has no current valid plan after the carrier disappeared. | There is no per-command paired plan/source-age series. Final absence cannot date the earlier successful moves. |
| Profile/view matching | The 10-row loaded summary has three current-view-profile-required observations, one selected-weapon-unavailable observation and six physical-release observations. It reports both calibrated and uncalibrated states. | This establishes that mismatch occurred, not how much active hold time it consumed or which dimension caused it. |
| Controller magnitude and cadence | The bounded tail above shows small moves mixed with larger moves and gaps. | No simultaneous error/age/profile/hold series identifies whether small output or a gap was appropriate. |
| Native mechanical response | Transport ACKs are present. Legacy native-response count is zero and is not a WE mechanical-response measurement. | No synchronized actual/desired-axis and pixel-error trajectory gives t50/t90, overshoot, steady error or mechanical lag. |

For reference, the earlier 74-row JSONL spans 170.3891 seconds; median row interval is 2.0055 seconds. It contains 33 ready prediction observations, 30 target-point-unavailable, seven no-frame and four selected-gun-unavailable observations. These are **row counts only**. The 33 available pixel-error magnitudes range from 0.3847 to 216.0996 pixels, but the record mixes holds, releases and source states, so it is not a controlled convergence experiment.

The current `diagnostic_counter` will correctly separate ticks, acquisition frames, unique observations, stale/missing source fields, current profile states and command outcomes. Its command `cadence` is measured at **proposal creation**, not actual dispatch. Its axis fields contain a count/mean/maximum, not an axis-response time series. It currently does not provide source/plan-age percentiles or t50/t90. Those limits must remain explicit when interpreting the next source-only window.

## Reviewed read-only launch preparation

Verified paths:

- New executable: `D:\CodexWork\wt-replay-missile-warning-msvc\src\app\Release\WT-DMA.exe`.
- Adjacent required application DLLs: `liblzma.dll`, `zstd.dll` in the same Release directory.
- Existing runtime: `D:\CodexWork\wt-dma\runtime`; `vmm.dll`, `leechcore.dll` and `FTD3XX.dll` exist there.
- Current game profile: `D:\CodexWork\wt-replay-missile-warning\wt-dma\config\aces-2.63.0.15.json` (declares package/file version `2.63.0.15`).
- Required menu font: `D:\CodexWork\wt-replay-missile-warning-msvc\assets\fonts\LXGWWenKai-Regular.ttf`; the source tree has the same named asset. The menu searches the executable's directory and up to five parent levels, not the working directory.
- The latest run's private menu and saved pixel model exist. The saved model was usable historically in matching contexts; it is not evidence that a new view/build/device matches now. A source-only run does not need to copy a device INI or saved pixel model.

The existing `D:\CodexWork\wt-263-20261216\启动 WT-DMA.cmd` provides evidence for the runtime path above, but its `Start-263.ps1` selects the old `.9` profile and old installed executable. The repository `Start.ps1`/`Start.cmd` also delegates to the older R8 launcher. Do not use those unchanged launchers for this M1 `.15` window.

The owner thread may prepare an isolated run directory below the existing build root, copy the new executable and its two adjacent DLLs there, and copy the private menu to that new run. Preserve pixel mode and comparison settings, set the copy's `aim_v2.we_auto_setup=false`, and omit unnecessary projectile/collision acquisition for this source baseline. Keep the original private files unchanged. An isolated run below the build root can find the existing build `assets` parent; another location must include its own `assets/fonts/LXGWWenKai-Regular.ttf`.

Once those files exist and the owner recheck passes, this is the reviewed command shape (not executed here):

```powershell
$m1Run = 'D:\CodexWork\wt-replay-missile-warning-msvc\m1-source-baseline-20261218'
& "$m1Run\WT-DMA.exe" `
  --runtime 'D:\CodexWork\wt-dma\runtime' `
  --profile 'D:\CodexWork\wt-replay-missile-warning\wt-dma\config\aces-2.63.0.15.json' `
  --device fpga --windowed --black --width 1280 --height 720 --screen 0 `
  --menu-config "$m1Run\menu.json" `
  --kmbox-config "$m1Run\unused-kmbox.ini" `
  --observe-only --aim-telemetry --no-names --duration 34 `
  --status-output "$m1Run\status.json" --output "$m1Run\session.json"
```

`unused-kmbox.ini` is intentionally absent. No `--headless` option is used because live AIM acquisition explicitly excludes headless mode. No host-Home/F6 resolver is required for this read-only window. The parser already enables the existing type-prefilter, camera-render-eye and geometry consistency policies by default.

The output boundary is enforced by `--observe-only`: it disables automatic setup in the configured Service settings, does not forward menu AIM actions, does not forward F6 master toggles, and disables host AIM key acquisition and calibration priority. `--aim-telemetry` alone is insufficient when a saved menu has `we_auto_setup=true`, because that preference can connect and start calibration during live telemetry processing. There is no separate CLI auto-calibration-disable switch in this baseline.

This run can validate current build/source availability and same-owner diagnostics without device output. Its profile/physical-hold/proposal channels must remain marked not exercised: no device connection means no valid device-bound profile restoration or actual follow/response experiment. Also, observe-only deliberately selects the preview mailbox and display-camera center; it is not a complete reproduction of the armed input path.

The planned 34 seconds are one bounded source window, not the task book's three 30-second live-follow scenes. Afterward, inspect the final authoritative `diagnostic_counter`, verify tracking and calibration transport counts are zero, and report acquisition/unique-observation denominators separately. Native mechanical attribution still requires a later authorized fixed-view follow scene with contemporaneous source, error, actual/desired axes and send outcomes.

Source references: `wt-dma/src/app/main.cpp` (parse, apply-settings, action forwarding, two-second status writer), `wt-dma/src/menu/imgui_menu.cpp` (`bundled_font`), `wt-dma/src/assist/service.cpp` (same-frame diagnostics and send boundary), `wt-dma/src/assist/diagnostics.cpp` (proposal cadence and bounded schema), `wt-dma/Start-R8.ps1` (historical owner-name guard), and the three M1 handoffs in this directory.

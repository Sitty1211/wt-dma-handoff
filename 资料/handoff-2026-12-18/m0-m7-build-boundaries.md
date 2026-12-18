# M0/M7: explicit product and WE reference build boundaries

Date: 2026-12-18. Source baseline: `0a8c46a`. This increment changes CMake target membership and build documentation only. It does not change runtime/source/control behavior, connect to a device, or send input.

## Implemented boundary

- `wt_product` depends on the existing `wt_live` product target. Its dependency closure contains no regression executable or WE reference CLI. `Package-Product.ps1` continues to build `wt_live` directly and is unchanged.
- `wt_reference` explicitly builds the existing ten WE CLI targets when AIM is enabled: `wt_we_missile_cli`, `wt_we_source`, `wt_we_hold`, `wt_we_context`, `wt_we_projectile`, `wt_we_dispatch`, `wt_we_general`, `wt_we_history`, `wt_we_naval`, and `wt_we_replay_cli`. With AIM disabled, only the existing Missile CLI is available in this group.
- Those CLIs use `EXCLUDE_FROM_ALL`; original target names, executable names, paths, include/link settings and explicit builds are retained. Product-used WE libraries remain normal dependencies. Offline-only `wt_we_replay` is excluded from `ALL` unless an enabled regression target or explicit reference build requires it.
- `BUILD_TESTING=ON` retains the existing regression targets in `ALL`, with unchanged CTest names and commands. No tests are run by either new aggregate target.

## Dependency and compatibility audit

No existing CTest invokes a WE CLI implicitly; source/replay regressions link the appropriate libraries and keep their original executables. The GPU validation test still requires the existing `wt_render_validate` target, which remains in the default build. The native transport fixture dependency is unchanged.

`tools/package_we_source.py` and its mode flags copy their respective `src/assist/Release/WT-WE-*.exe`; `package_we_missile.py` copies `Release/WT-WE-Missile.exe`. These packagers do not build a CLI themselves. Callers must now explicitly build its original target or `wt_reference` first. Their generated standalone source-package CMake text is unchanged and does not inherit this repository's exclusions. The existing offline verification scripts retain their original executable paths.

No WE reference CLI is part of the legacy install rules. `wt_menu_preview` and `wt_replay_inspect` are legacy install inputs, so their existing default membership is retained. Capture, Inspect, MapBuild and visual/drawing/speed preview utilities also retain their prior behavior; this increment does not silently reclassify them or remove existing entry points.

## Validation performed

All configurations/builds used separate directories; the active product build directory was not reconfigured or built by this increment. Compiler: MSVC 19.44.35230.0, Visual Studio 17 2022 generator, x64, Release graph.

| Configuration | Graph checks |
| --- | --- |
| AIM ON / tests ON | `wt_reference` reaches all 10 CLIs; product closure contains neither CLIs nor tests; `ALL_BUILD` contains no WE CLI; existing source/replay regression targets are still default members and do not require a CLI; 60 CTests registered |
| AIM ON / tests OFF | All 10 CLI targets remain available explicitly; no CLI, regression target or offline-only replay library appears in `ALL_BUILD` |
| AIM OFF / tests OFF | `wt_reference` reaches only Missile; product closure has no CLI/tests; default graph contains no regression target |

Graph evidence came from CMake file-api codemodel v2 plus generated `ALL_BUILD.vcxproj` project references. Legacy product/menu/ReplayInspect default membership was also checked. Build directories are local intermediates, not committed evidence artifacts.

The following explicit build succeeded in the independent AIM/tests directory:

```powershell
cmake --build D:/CodexWork/wt-build-boundary-msvc --config Release --target wt_reference wt_we_source_tests wt_we_replay_tests --parallel 2
ctest --test-dir D:/CodexWork/wt-build-boundary-msvc -C Release -R '^(we_source_regression|we_replay_regression)$' --output-on-failure
```

Both existing CTests passed. Each of the 10 CLIs additionally accepted one existing synthetic fixture request over stdin at its unchanged output path, returned JSON, and reported `hardware_connected=false`. The initial local smoke harness assumed Hold used a `vectors` fixture key; it was corrected to its existing `coefficient_vectors` key before completing that CLI smoke. No implementation or fixture change was needed for that harness issue.

This is targeted build-boundary validation: no full algorithm regression rerun, product live acceptance, legacy install execution or research-package rebuild was performed.

## Remaining install/release work

`cmake --install` remains the historical broad install: recursive `config/assets`, old documents and menu/ReplayInspect binaries. A product-only target build does not prepare every legacy install binary. Installation still needs a deliberate component/file whitelist redesign; changing its contents or treating it as the product release path is outside this increment. Current product distribution continues through the existing explicit whitelist packager, with live acceptance still recorded separately.

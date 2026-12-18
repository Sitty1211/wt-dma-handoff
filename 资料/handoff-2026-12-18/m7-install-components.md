# M7 install component audit

Date: 2026-12-18. Source tree: `wt-replay-missile-warning`, independent
validation build: `D:/CodexWork/wt-m7-install-msvc`.

This increment separates the historical CMake install from two opt-in
components without deleting or renaming an existing target:

| Component | Contents | Default install |
| --- | --- | --- |
| `WTLegacy` | Existing recursive `config/assets`, old launchers/docs, `WT-DMA.exe`, `WT-DMA.Menu.exe` and `WT-DMA.ReplayInspect.exe` | Yes, via bare `cmake --install` |
| `WTProduct` | The current Package-Product source allowlist, current launchers/config/examples/docs/licenses and `bin/WT-DMA.exe` | No; select `--component WTProduct` |
| `WTReference` | WE offline CLI executables under `reference/bin` and `docs/WT-REFERENCE.md` | No; select `--component WTReference` |

The product and reference rules use `EXCLUDE_FROM_ALL`. This keeps an
unqualified install equivalent to the historical payload while making the
component choice visible in generated `cmake_install.cmake`. The product
component contains 23 files in the current AIM-enabled validation build. It
does not fabricate the generated `release-manifest.json` or select private
scene codec DLLs; those remain deliberately handled by
`tools/Package-Product.ps1`, which records their hashes and licenses.

The read-only staging checker is
`wt-dma/tools/Verify-InstallComponents.ps1`. It refuses existing output
directories, runs only the requested CMake install components, rejects
reparse points, and compares every installed file against the explicit
allowlist. With `-ReferenceOutput`, it also checks the AIM-dependent set of
eleven reference files.

Validation, all in `D:/CodexWork/wt-m7-install-msvc` and without DMA/KMBox:

```powershell
cmake -S wt-dma -B D:/CodexWork/wt-m7-install-msvc -G "Visual Studio 17 2022" -A x64 `
  -DWT_ENABLE_AIM=ON -DBUILD_TESTING=OFF `
  -DWT_ZSTD_INCLUDE=D:/Anaconda/Library/include `
  -DWT_ZSTD_LIBRARY=D:/Anaconda/Library/lib/zstd.lib `
  -DWT_LZMA_INCLUDE=D:/Anaconda/Library/include `
  -DWT_LZMA_LIBRARY=D:/Anaconda/Library/lib/lzma.lib
cmake --build D:/CodexWork/wt-m7-install-msvc --config Release --target wt_live -- /m:1
cmake --build D:/CodexWork/wt-m7-install-msvc --config Release --target wt_reference -- /m:1
cmake --build D:/CodexWork/wt-m7-install-msvc --config Release --target wt_menu_preview wt_replay_inspect -- /m:1
powershell -File wt-dma/tools/Verify-InstallComponents.ps1 `
  -Build D:/CodexWork/wt-m7-install-msvc `
  -Output D:/CodexWork/wt-m7-product-stage-3 `
  -ReferenceOutput D:/CodexWork/wt-m7-reference-stage-2
cmake --install D:/CodexWork/wt-m7-install-msvc --config Release --prefix D:/CodexWork/wt-m7-legacy-stage
```

The checker passed with `WTProduct install verified: 23 files` and
`WTReference install verified: 11 files`. The bare legacy install completed
and listed only the historical payload, with no `reference/` directory or
product-only `docs/`/`third_party/licenses/` files. The first reference build
attempt hit transient MSVC object-file permission errors; rerunning the two
affected targets with `/m:1` completed successfully. No runtime process,
device, raw DMA session, private configuration or credential entered the
repository.

This is an install/release-boundary increment. It does not claim final M0–M7
live acceptance, scene-codec bundling through CMake, or universal vehicle and
weapon coverage.

## Current product package

After the component audit, commit `d051427df6b2eabcf92486397417b1d20df82e86`
was rebuilt with the guarded weapon-family dispatch and typed group inventory.
The resulting `D:/CodexWork/releases/wt-product-20261218-d051427.zip` contains 26 files,
reports the matching clean x64 AIM-enabled identity, and passes:

```powershell
powershell -File Start-263.ps1 -Runtime D:/CodexWork/wt-dma/runtime -CheckOnly
```

The archive SHA256 is
`930b35db1b98455613f5bf04918dc34034e4d3dbf4bb77b10192331665d6e891`.
This package remains Observe by default and does not claim new live vehicle or
weapon coverage.

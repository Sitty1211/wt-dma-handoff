# M4 weapon-family dispatch contract

Date: 2026-12-18. This increment adds a report-only dispatch boundary; it does
not add a new live source, solver, device permission or vehicle acceptance.

Historical implementation record: the initial readiness booleans below were
superseded by [coherent dispatch admission](m4-dispatch-coherence.md). Special
family facts now establish `contract_ready` only, with no implemented special
solver/control claim; all routes require scoped identity and original leases.

`assist::dispatch_weapon` is the single pure route from an already admitted
`WeaponSnapshot`/`WeaponFamilySnapshot` to one of the existing source
contracts. Ballistic projectiles go through `platform::evaluate`. Rockets,
guided missiles, bombs and torpedoes go through `special_weapon::evaluate`.
The route requires a current weapon binding, selected muzzle, explicit payload
and control classifications, and matching special-family facts where needed.

The dispatch result separates `classified`, `solver_ready`, `control_ready`
and `live_validated`. It carries the underlying platform/special capability
reports and bounded missing-reason strings. An absent or mismatched family,
stale lease, missing special facts or incomplete platform source stays
`SolverKind::None`; no Unit kind, timer role, slot number or WE model class is
used as an implicit mapping. The result is diagnostic and cannot authorize
KMBox output.

## Validation

The MSVC Release target `weapon_dispatch_regression` passes 14 synthetic
checks, together with the existing `weapon_capability`, `platform_capability`,
`special_weapon_contract` and `aim_context` suites (4/4). Coverage includes
ordinary projectile solver/control staging, each four special family routes,
unknown payload, missing special facts and family mismatch. The new target is
compiled into `wt_assist`; no DMA or device I/O occurs in these checks.

This closes the missing pure dispatch seam only. Current `.15` runtime source
still exposes selected single-muzzle ordinary-shell data only when its live
owner/weapon guards pass. Full producer membership, complete muzzle groups,
air/heli/naval sources and special weapon control remain separate M4–M6 work.

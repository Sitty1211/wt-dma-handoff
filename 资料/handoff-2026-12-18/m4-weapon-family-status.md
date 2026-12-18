# M4 weapon family status integration

Service now publishes the pure `weapon_family_capability` result under `Status::weapon_family`. This is a diagnostic source report only. It shows whether the current selected weapon identity and selected muzzle are current, whether payload/control families have independently admitted mappings, whether ballistic fields are present, and whether a complete muzzle group has been proven.

The report explicitly carries `solver_enabled=false` and `input_enabled=false`. It cannot enable WE multiple, a new control adapter or KMBox output. Unknown family mappings remain unavailable, and the warning missile reader is not used as an AIM launch source.

`wt_assist_service_tests` passed 182 synthetic checks, including the family status boundary.

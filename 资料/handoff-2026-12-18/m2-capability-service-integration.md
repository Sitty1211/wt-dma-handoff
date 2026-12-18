# M2 capability report Service integration

The Service now composes its capability status through `make_capability_report` using the shadow `AimContext` and explicit current facts for connection, profile match, prediction solution, input switch and live validation. It no longer derives the four capability stages from unrelated counters alone.

`validated` remains false until a live acceptance fact is supplied. `follow` requires a current typed feedback source, connection and matching profile. `predicted` requires the predictive source contract and an explicit solved-plan fact. `input_enabled` remains the user master switch. None of these fields authorize sending; existing final gates remain unchanged.

`wt_assist_service_tests` passed 181 synthetic checks, including the capability and diagnostics status schemas.

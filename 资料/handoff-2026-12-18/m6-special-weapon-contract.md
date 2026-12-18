# M6 special weapon contract

This pure contract separates unguided rockets, guided missiles, bombs and torpedoes from ordinary ballistic projectiles. Each family has distinct required facts: rocket launch model and motion; missile guidance state and guidance axis; bombs release geometry; torpedoes release geometry plus water constraints. Control feedback and live validation remain separate stages.

The contract does not read DMA, select a target, raise a local missile warning, send input or enable AIM. Existing `.15` rocket/guidance observations remain partial and are not promoted by this type. A family is unavailable when its source lease is stale, its selected identity is missing, or any family-specific fact is absent.

The 8-check synthetic suite covers family separation, lease expiry, guidance, release and water constraints. Real per-family source and control acceptance remains required.

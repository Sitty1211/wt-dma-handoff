# M4 typed bounded group inventory

Date: 2026-12-18. This increment promotes the existing guarded `.15` group
membership observation from JSON-only diagnostics to a typed Frame field.

`GunGroupInventoryObservation` is published as `Frame::gun_inventory` only
after the bounded group pointer list, unique member identities, per-member
gun vtable/group/slot identity, slot backlink and final snapshot guard pass.
Each member retains its native identity token, motor slot and declared muzzle
count. The original sampled time is retained. Failed or late guards clear the
typed value; they never retain a previous vehicle's group.

The type deliberately reports `complete_firing_group_verified=false`. It does
not contain active-member producer selection, resource identity/order value,
per-member muzzle poses, mechanism/stored-transform provenance, common control
or a selected world axis. The existing `multi_gun_cache_source_unbound`
rejection remains authoritative, so this evidence cannot enter prediction,
control or KMBox output. It is the source boundary for the next producer
binding increment.

Validation: the MSVC Release product target builds, and the selected-gun,
family dispatch, weapon capability, platform capability, special-weapon and
AimContext suites pass (6/6 targeted suites). The selected-gun fixture now
checks typed membership for 3- and 4-member groups; the complete suite reports
210 synthetic checks. No DMA or device I/O occurred.

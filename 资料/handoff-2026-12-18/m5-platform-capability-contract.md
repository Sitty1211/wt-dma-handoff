# M5 platform capability contract

This increment adds a pure platform/mount capability contract. It does not read DMA, classify a runtime entity by kind, select a weapon, solve a trajectory, control a vehicle or authorize KMBox input.

Ground selected turrets, aircraft fixed mounts/body, helicopter fixed mounts/turrets and naval gun groups have separate source requirements. Every stage remains independent: enumeration, prediction, follow and live validation. All source facts use an original producer lease capped at 100 ms; stale, future or overlong leases withdraw enumeration. A runtime entity kind cannot create an airframe axis, helicopter mount semantics, naval member clock or common control proof.

The contract is a preparation boundary for later M5 integration. Current production has no admitted aircraft body axis, helicopter mount classification or naval active group, so this change does not expand the support matrix or enable AIM.

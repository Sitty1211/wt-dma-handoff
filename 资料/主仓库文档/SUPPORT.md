# AIM support matrix

This matrix distinguishes data enumeration, prediction, follow control and actual validation. A check mark in one column does not imply the columns to its right.

| Platform / weapon family | Enumerated source | Prediction | Follow control | Live validation |
| --- | --- | --- | --- | --- |
| Ground vehicle selected gun, `.15` | Yes for the verified build binding | Yes on the T-55AM-1 path when model point and projectile fields are fresh | Yes through WE pixels + KMBox for the observed context | T-55AM-1 source and transport observed; direction, view changes and hit accuracy still need user acceptance |
| Other ground vehicles | Build/source machinery can reject or accept fields independently | Not inferred from the T-55 result | Not claimed | Per vehicle and weapon context |
| Tank main gun / machine gun / AA gun | Selection source exists for the verified binding; weapon semantics are not universal | Main projectile path is the current reference | Same pixel backend when a matching source/profile exists | Must test weapon switching, ammo change and profile context |
| Multi-gun / multi-muzzle groups | Ordinary producer and independent selected-getter context/projectile/world sources have private common-window bundles | Actual trajectory and ActualBarrel WE compensation connected through explicit Observe/Group, with effective-key retention | Group control remains unavailable without real selected desired feedback | Genuine bundle-to-prediction checks pass; dynamic source, screen/response and per-family acceptance pending |
| Aircraft fixed guns | WE arithmetic exists; airframe and selected weapon source is incomplete | Prepared-only branches exist | Not enabled as a universal live capability | Not validated |
| Helicopter turrets and fixed weapons | Not complete | Not complete | Not complete | Not validated |
| Ship gun groups | WE naval/dispatch arithmetic exists | Prepared-only | Multi-group source and control are incomplete | Not validated |
| Unguided rockets | The common `.15` Native Rocket reader is bound; its observed R-77-1 sample does not establish an unguided-rocket source/model | Requires a verified launch model and class mapping | Not universal | No unguided-rocket AIM acceptance |
| Guided missiles | `.15` guidance anchors passed and tracking field was guarded, but no unique local target was published | Guidance-specific behavior is not a normal shell solve | Not enabled as universal AIM | Partial read-only sample; local-target warning not validated |
| Bombs / guided bombs / torpedoes | No universal current source contract | Separate solvers required | Separate release/control semantics required | Not validated |

The menu’s aircraft/tanks/ships switches describe candidate categories, not a promise that driving every category supports AIM. The capability report must expose `enumerated`, `predicted`, `follow`, and `validated` separately.

The new platform/mount contract is preparation only. It does not mark aircraft, helicopter or naval rows as enumerated/predicted/follow-enabled until their current-build source, axis, weapon identity, group/sector and control feedback are read and accepted.

Observe/Group can retain an independently sealed original-local native body
pose from the selected context even when projectile/world data is unavailable.
Its body-axis and mount/control conventions are unverified; this observation
does not change any aircraft, helicopter or ship capability in the table.

The special-weapon contract is also preparation only. It does not promote the partial R-77-1 read into universal rocket/missile AIM, and it does not claim bomb or torpedo sources.

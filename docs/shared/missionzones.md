# missionzones.lua

`shared/missionzones.lua` defines the drift zones in `Config.MissionZones`.

## General

| Option | Default | Description |
| --- | --- | --- |
| `enabled` | `true` | Turns mission zones on or off. |
| `setupCommand` | `'driftzone'` | Command that shows your current position. |
| `setupAce` | `'group.admin'` | Ace permission needed for that command. Leave empty to allow everyone. |

## meet

| Option | Default | Description |
| --- | --- | --- |
| `enabled` | `true` | Turns the meet bonus zone on or off. |
| `label` | `'Drift Meet Zone'` | Zone name. |
| `center` | `nil` | Zone center. `nil` uses the race organizer's position. |
| `radius` | `120.0` | Zone radius. |
| `scoreMultiplier` | `1.10` | Score multiplier inside the zone. |
| `payoutMultiplier` | `1.05` | Payout multiplier inside the zone. |
| `blip` | disabled | Optional map blip. |

## rivals

| Option | Default | Description |
| --- | --- | --- |
| `enabled` | `true` | Turns rival zones on or off. |
| `requireInsideZone` | `true` | Rival takedown chains must be scored inside a rival zone. |

Two zones are included: `home_meet` at the luky3d meet and `dock_showdown` at the docks. Each zone has `id`, `label`, `description`, `coords`, `radius` and `blip`.

## crewRaids

Crew raid zones are shown on the map and in the Missions tab. The raid gameplay itself is planned for a future update.

Two zones are included: `eastside_crew` and `vinewood_crew`. They use the same fields as rival zones plus `crewName`, `targetScore`, `xpReward` and `moneyReward`.

## Blips

Each `blip` has `enabled`, `sprite`, `color`, `scale`, `shortRange` and `label`.

## Getting coordinates

Stand where the zone center should be and run `/driftzone`. Copy the `vector4` it shows into the zone's `coords`.

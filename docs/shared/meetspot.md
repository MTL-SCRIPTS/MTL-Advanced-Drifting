# meetspot.lua

`shared/meetspot.lua` sets up the drift meet in `Config.MeetSpot`.

## General

| Option | Default | Description |
| --- | --- | --- |
| `enabled` | `true` | Turns the meet spot on or off. |
| `targetLabel` | `'Talk to Race Organizer'` | Target text. |
| `targetIcon` | `'fas fa-flag-checkered'` | Target icon. |
| `targetDistance` | `2.5` | Target distance. |
| `ped.label` | `'Race Organizer'` | Organizer name in the menu. |

## Presets

Enable only one preset. Turn them all off to use `custom`.

| Toggle | Default | Layout | Map |
| --- | --- | --- | --- |
| `useLuky3dCarMeetMLO` | `true` | `luky3d_carmeet` | [Car Meet MLO](https://forum.cfx.re/t/car-meet-mlo/5376265) in Harmony |
| `useK4MB1CarMeetMLO` | `false` | `k4mb1` | K4MB1 underground car meet |
| `useCarMeetParkingLotInteriorMLO` | `false` | `carMeetParkingLotInterior` | [Parking lot interior MLO](https://www.gta5-mods.com/maps/car-meet-parking-lot-interior-mlo-fivem-sp) |
| `useKushParkDriftIsland` | `false` | `kushParkDriftIsland` | [Kush Park Drift Island](https://forum.cfx.re/t/release-map-free-kush-park-drift-island/4910369) |

## Layout fields

| Field | Description |
| --- | --- |
| `coords` | Organizer position. `custom` starts at `0, 0, 0` and must be set. |
| `pedModel` | Organizer model. Default `'ig_hao'`. |
| `scenario` | Organizer idle scenario. |
| `ambientPeds` | Extra peds with `coords`, `model` and `scenario`. |
| `displayVehicles` | Parked cars with `coords` and `model`. Optional `color1`, `color2`, `livery` and `spawnPedBeside`. |
| `organizerVehicle` | Optional car for the organizer with a `model`. |

The luky3d layout includes 21 display cars, many of them addon models.

## blip

| Option | Default | Description |
| --- | --- | --- |
| `enabled` | `true` | Shows the meet blip. |
| `sprite` | `595` | Blip icon. |
| `color` | `48` | Blip color. |
| `scale` | `0.85` | Blip size. |
| `shortRange` | `true` | Only shows the blip nearby. |
| `label` | `'Drift Meet'` | Blip name. |

## proximity

| Option | Default | Description |
| --- | --- | --- |
| `spawnDistance` | `80.0` | Distance at which the meet scene spawns. |
| `despawnDistance` | `95.0` | Distance at which it is removed. |
| `checkInterval` | `2000` | ms between distance checks. |

## challengeIds

The challenges offered at the meet. All six default challenges are listed.

## pedBesideVehicle

| Option | Default | Description |
| --- | --- | --- |
| `lateral` | `1.85` | Sideways offset of peds standing by cars. |
| `forward` | `0.35` | Forward offset. |
| `perVehicle` | `2` | Peds per car. |

# peds.lua

`shared/peds.lua` controls the meet crowd and extra meet cars.

| Option | Default | Description |
| --- | --- | --- |
| `Config.meetpedModels` | 9 female and 10 male models | Ped models used for the crowd. |
| `Config.pedScenarios` | Large list | Idle scenarios picked at random for the crowd. |
| `Config.MeetPedScenarios` | 10 scenarios | Fallback list used when `Config.pedScenarios` is empty. |
| `Config.meetvehicles` | 15 models | Cars placed at `Config.meetlocations`. |
| `Config.meetlocations` | 13 spots | Extra car spots in the K4MB1 underground meet. Each car gets crowd peds beside it. |
| `Config.meetPedsPerVehicle` | `2` | Fallback ped count when `pedBesideVehicle.perVehicle` in [meetspot.lua](meetspot.md) is not set. |

`Config.meetlocations` is used with every preset. Clear or move these spots if you use a different meet.

## Config.MeetVehicleMods

Upgrades applied to meet cars.

| Option | Default | Description |
| --- | --- | --- |
| `maxPerformance` | `true` | Maxes performance upgrades. |
| `maxVisual` | `true` | Maxes visual upgrades. |
| `turbo` | `true` | Adds turbo. |
| `randomColors` | `true` | Picks random colors. |
| `windowTint` | `1` | Window tint. |
| `tyreSmoke` | `true` | Adds tyre smoke. |

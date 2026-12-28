# Requirements

## Required

| Resource | Purpose |
| --- | --- |
| [ox_lib](https://github.com/overextended/ox_lib) | Shared library |
| [oxmysql](https://github.com/overextended/oxmysql) | Database access |
| [PolyZone](https://github.com/mkafrin/PolyZone) | Required by MTL-Bridge |
| MTL-Bridge | Connects drifting to your framework and other scripts |
| A target system | Talking to the race organizer |

## Framework

QBCore, Qbox or ESX, configured in `MTL-Bridge/shared/config.lua`.

## Recommended

| Resource | Purpose |
| --- | --- |
| MTL-Advanced-Tablet | Drift app for the leaderboard, rival challenges, live duels and claim zones |

## Meet spot map

The default meet spot uses the [luky3d Car Meet MLO](https://forum.cfx.re/t/car-meet-mlo/5376265), which needs game build 2372 or newer. You can pick another preset or use your own location in `shared/meetspot.lua`.

Many of the default display cars at that meet are addon models. Replace any you do not have installed.

# MTL-Advanced-Drifting

## Overview

MTL-Advanced-Drifting is a drift scoring and progression system for QBCore, Qbox and ESX. Players register their cars, chain drifts for points and money, level up and compete with other drivers through challenges, duels and claimed turf.

Everything talks through **MTL-Bridge** (framework, money, vehicles and target) and pairs with **MTL-Advanced-Tablet** through the Drift app.

**Version:** 1.0.0 (see `fxmanifest.lua`)
**Depends on:** `MTL-Bridge`

## Key Features

| Area | What it does |
| --- | --- |
| Drift scoring | Detects slides and builds a score chain with multipliers. |
| Payouts | Pays players when a chain ends. |
| Drift garage | Register cars for bonus score and payout, with an extra bonus for fully upgraded builds. |
| Progression | 30 levels and 150 milestones that raise score and payout. |
| Drift meet | A race organizer and a car meet scene with presets for popular maps. |
| Challenges | Solo score challenges and rival takedowns against leaderboard drivers. |
| Live duels | Timed head-to-head duels where the winner takes the pot. |
| Claim zones | Members claim turf and collect a cut from others drifting there. |
| HUD | A drift score display that players can move and resize. |

## Start order

```cfg
ensure ox_lib
ensure oxmysql
ensure PolyZone
ensure MTL-Bridge
ensure MTL-Advanced-Tablet
ensure MTL-Advanced-Drifing
```

## Documentation

- [Requirements](docs/requirements.md)
- [Installation](docs/installation.md)
- [shared](docs/shared/README.md)
- [commands](docs/commands.md)
- [Integrations](docs/integrations.md)

## Support

Need help? Join the [MTL Scripts Discord](https://discord.gg/BDFhe54dpg).

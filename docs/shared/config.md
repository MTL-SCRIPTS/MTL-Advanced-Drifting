# config.lua

`shared/config.lua` holds the main drifting settings.

## Config.Detection

| Option | Default | Description |
| --- | --- | --- |
| `tickRate` | `100` | ms between checks while driving. |
| `activeTickRate` | `33` | ms between checks while drifting. |
| `idleTickRate` | `250` | ms between checks while barely moving. |
| `pedTickRate` | `1000` | ms between checks on foot. |
| `multiplierRefreshMs` | `2500` | How often score multipliers are recalculated. |
| `minSpeedKmh` | `25.0` | Minimum speed for a drift. |
| `minSlipAngle` | `10.0` | Minimum slip angle for a drift. |
| `angleMultiplier` | `0.5` | Scales the measured slip angle. |
| `minDriftDuration` | `0` | ms a slide must last before it counts. |
| `serverUpdateInterval` | `500` | ms between updates sent to the server. |
| `requireDriver` | `true` | Only the driver earns points. |
| `maxHeightAboveGround` | `1.5` | Maximum height above ground for a drift. |
| `blockNeutralGear` | `true` | Ignores slides in neutral gear. |

## Config.Scoring

| Option | Default | Description |
| --- | --- | --- |
| `enabled` | `true` | Turns scoring on or off. |
| `multiplier` | `1.0` | Overall score multiplier. |
| `addStaticPerTick` | `true` | Adds a steady amount of points while drifting. |
| `staticPointsPerTick` | `1.0` | Size of that steady amount. |
| `useVehicleMultiplier` | `true` | Applies vehicle multipliers to score. |
| `useLevelMultiplier` | `true` | Applies the level multiplier to score. |

## Config.Vehicles

`mode` decides which vehicles can drift:

| Mode | Behavior |
| --- | --- |
| `'classes'` | Default. Only enabled entries in `Classes`. |
| `'whitelist'` | Only models in `Whitelist`. |
| `'all'` | Any vehicle outside `BlockedClasses`, all treated as C-Class. |

### Tiers

| Tier | Score multiplier | Payout multiplier |
| --- | --- | --- |
| S | `1.85` | `1.60` |
| A | `1.55` | `1.35` |
| B | `1.30` | `1.18` |
| C | `1.05` | `1.00` |
| D | `0.85` | `0.88` |

Each tier also has a `label` and `color`.

### Classes

| Class | Name | Tier | Enabled |
| --- | --- | --- | --- |
| `0` | Compacts | C | Yes |
| `1` | Sedans | D | No |
| `2` | SUVs | D | No |
| `3` | Coupes | B | Yes |
| `4` | Muscle | B | Yes |
| `5` | Sports Classics | A | Yes |
| `6` | Sports | A | Yes |
| `7` | Super | S | Yes |
| `9` | Off-Road | C | No |
| `12` | Vans | D | No |
| `18` | Emergency | D | No |
| `19` | Military | D | No |

`BlockedClasses` lists classes that can never drift, such as motorcycles, boats and aircraft.

`Whitelist` maps a model name to a label and tier:

```lua
futo = { label = 'Futo', tier = 'A' },
```

## Config.VehicleRegistration

| Option | Default | Description |
| --- | --- | --- |
| `enabled` | `true` | Turns vehicle registration on or off. |
| `maxRegistered` | `6` | Maximum registered cars per player. |
| `requireRegistered` | `true` | Only registered cars earn drift points. |
| `requireOwned` | `false` | Only allows cars the player owns. |
| `allowBorrowed` | `true` | Allows registering cars the player does not own. |
| `registeredScoreMultiplier` | `2.25` | Score multiplier for registered owned cars. |
| `registeredPayoutMultiplier` | `2.00` | Payout multiplier for registered owned cars. |
| `borrowedScoreMultiplier` | `0.50` | Score multiplier for registered borrowed cars. |
| `borrowedPayoutMultiplier` | `0.45` | Payout multiplier for registered borrowed cars. |
| `unregisteredScoreMultiplier` | `0.30` | Score multiplier for unregistered cars when `requireRegistered` is off. |
| `unregisteredPayoutMultiplier` | `0.35` | Payout multiplier for unregistered cars. |
| `perVehicleLevel` | `true` | Each registered car has its own XP and level. |
| `awardCareerXp` | `true` | Also adds vehicle XP to the player's career XP. |

### buildBonus

A bonus for registered cars with maxed engine, transmission and suspension.

| Option | Default | Description |
| --- | --- | --- |
| `enabled` | `true` | Turns the bonus on or off. |
| `requireTurbo` | `true` | Also requires turbo when the car supports it. |
| `scoreMultiplier` | `1.35` | Score multiplier. |
| `payoutMultiplier` | `1.25` | Payout multiplier. |

## Config.UI

| Option | Default | Description |
| --- | --- | --- |
| `enabled` | `true` | Shows the drift HUD. |
| `position` | `'bottom'` | HUD position. |
| `hudUpdateInterval` | `50` | ms between HUD updates. |
| `showAngle`, `showMultiplier`, `showVehicleTier`, `showRegistration`, `showPlayerLevel`, `showMilestone` | `true` | Show or hide parts of the HUD. |
| `maxAngle` | `50` | Top of the angle display. |
| `chainTime` | `5000` | ms allowed between drifts before a chain ends. |
| `theme` | table | `accent`, `gold`, `cyan` and `panel` colors. |

### chainDrain

Shortens the chain timer as the score grows.

| Option | Default | Description |
| --- | --- | --- |
| `enabled` | `true` | Turns chain drain on or off. |
| `baseMultiplier` | `1.0` | Starting drain speed. |
| `perThousandScore` | `0.35` | Extra drain speed per 1000 points. |
| `maxMultiplier` | `5.0` | Maximum drain speed. |
| `minChainTime` | `1200` | Shortest chain timer in ms. |

### hudEdit

| Option | Default | Description |
| --- | --- | --- |
| `enabled` | `true` | Lets players edit the HUD layout. |
| `command` | `'drifthud'` | Command that opens the editor. |
| `defaultLayout` | `x = 50.0`, `y = 85.0`, `scale = 1.0` | Default position and size. |
| `minScale` | `0.65` | Smallest HUD size. |
| `maxScale` | `1.45` | Largest HUD size. |

### garage

`maxPhotoLength` limits the stored size of a custom garage photo. The default is `750000`.

## Config.Payment

| Option | Default | Description |
| --- | --- | --- |
| `enabled` | `true` | Pays players when a chain ends. |
| `account` | `'cash'` | Account that receives payouts. |
| `baseMoney` | `25` | Flat amount added to each payout. |
| `moneyPerLevel` | `8` | Extra amount per level. |
| `pointsPerDollar` | `50` | Points needed for each dollar. |
| `minPayoutScore` | `25` | Minimum chain score for a payout. |
| `minPayout` | `1` | Lowest payout. |
| `maxPayout` | `5000` | Highest payout. |
| `useVehicleMultiplier` | `true` | Applies vehicle multipliers to payouts. |
| `useLevelMultiplier` | `true` | Applies level and milestone bonuses to payouts. |

## Config.Tablet

`leaderboardLimit` sets how many drivers appear on the leaderboard. The default is `15`.

## Config.ClaimZones

| Option | Default | Description |
| --- | --- | --- |
| `enabled` | `true` | Turns claim zones on or off. |
| `maxZonesPerMember` | `1` | Claim zones each member can own. |
| `minRadius` | `40.0` | Smallest zone radius. |
| `maxRadius` | `220.0` | Largest zone radius. |
| `defaultRadius` | `90.0` | Default zone radius. |
| `overlapPadding` | `8.0` | Extra metres required between zones. |
| `turfTaxPercent` | `0.15` | Share of another driver's payout given to the zone owner while the owner is online. |
| `notifyCooldownMs` | `45000` | ms between intruder notifications. |
| `blips` | table | Map blip sprites, colors and scale for owned and other zones. |

### membership

| Option | Default | Description |
| --- | --- | --- |
| `enabled` | `true` | Allows buying a membership. |
| `price` | `15000` | Membership price. |
| `account` | `'cash'` | `'cash'` or `'bank'`. |
| `tier` | `'circuit'` | Membership tier name saved in the database. |
| `label` | `'Circuit Membership'` | Display name. |

## Config.Duels

Both players pay the wager when a duel is accepted. The winner takes the pot, and a tie refunds both.

| Option | Default | Description |
| --- | --- | --- |
| `enabled` | `true` | Turns live duels on or off. |
| `account` | `'cash'` | Account used for wagers. |
| `durations` | `60`, `120`, `180`, `300` | Available duel lengths in seconds. |
| `defaultDuration` | `120` | Default length. |
| `minWager` | `500` | Lowest wager. |
| `maxWager` | `50000` | Highest wager. |
| `defaultWager` | `2500` | Default wager. |
| `inviteExpireMs` | `60000` | ms before an invite expires. |
| `syncMs` | `250` | ms between score updates from the server. |
| `clientReportMs` | `200` | ms between score reports from each player. |

## Config.Locale

All notification text. Keep the `%s` placeholders when editing messages.

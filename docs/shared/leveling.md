# leveling.lua

`shared/leveling.lua` controls drift levels in `Config.Leveling`.

| Option | Default | Description |
| --- | --- | --- |
| `enabled` | `true` | Turns XP gain on or off. |
| `xpPerScorePoint` | `0.25` | XP earned for each drift point. |

## Levels

```lua
{ level = 10, xp = 8800, label = 'Pro Drifter', payoutBonus = 18, scoreMultiplier = 1.18 },
```

| Field | Description |
| --- | --- |
| `level` | Level number. |
| `xp` | Total XP needed. |
| `label` | Rank name. |
| `payoutBonus` | Payout bonus in percent. |
| `scoreMultiplier` | Score multiplier. |

## Default progression

| Level | Rank | XP | Payout bonus | Score multiplier |
| --- | --- | --- | --- | --- |
| 1 | Rookie | 0 | 0% | 1.00 |
| 5 | Street | 2,300 | 8% | 1.08 |
| 10 | Pro Drifter | 8,800 | 18% | 1.18 |
| 15 | S-Class | 21,800 | 28% | 1.28 |
| 20 | Legend | 43,800 | 38% | 1.38 |
| 25 | Drift Boss | 77,400 | 48% | 1.48 |
| 30 | Drift King | 126,500 | 60% | 1.60 |

When `perVehicleLevel` is on in [config.lua](config.md), each registered car uses this same level table.

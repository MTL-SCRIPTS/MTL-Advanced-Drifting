# milestones.lua

`shared/milestones.lua` controls score milestones in `Config.Milestones`. A milestone is reached when a single chain passes its threshold. The highest milestone is saved, and its bonuses stack with level and vehicle bonuses.

| Option | Default | Description |
| --- | --- | --- |
| `enabled` | `true` | Turns milestones on or off. |
| `scoreMultiplierPerMilestone` | `0.03` | Score multiplier added per milestone. |
| `payoutBonusPerMilestone` | `2` | Payout bonus in percent per milestone. |
| `instantCashPerMilestone` | `50` | Money paid when a new milestone is reached. |
| `maxScoreMultiplierBonus` | `3.0` | Highest total score multiplier from milestones. |
| `maxPayoutBonusPercent` | `75` | Highest payout bonus from milestones. |
| `notifyOnHit` | `true` | Notifies the player when a milestone is reached. |

## Thresholds

150 milestones are included, one every 3,000 points from 3,000 up to 450,000.

```lua
[1] = 3000,
[2] = 6000,
```

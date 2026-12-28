# challenges.lua

`shared/challenges.lua` controls drift challenges in `Config.Challenges`.

| Option | Default | Description |
| --- | --- | --- |
| `enabled` | `true` | Turns challenges on or off. |
| `maxActive` | `3` | Maximum active solo challenges. |
| `rivalEnabled` | `true` | Allows rival challenges against leaderboard drivers. |

## MissionTypes

The mission types listed in the Missions tab. Each has an `id`, `label`, `description` and `status`.

| Type | Status |
| --- | --- |
| Chain Run | `live` |
| Meet Zone Bonus | `live` |
| Rival Takedown | `live` |
| Spot King | `soon` |
| Crew Raid | `soon` |

## Difficulties

Labels and colors for `easy`, `medium`, `hard` and `expert`.

## List

Solo challenges ask for a target score in one chain.

| ID | Challenge | Target | Min level | XP | Money | Difficulty |
| --- | --- | --- | --- | --- | --- | --- |
| `warmup` | Warm-Up Lap | 250 | 1 | 40 | 75 | easy |
| `street_rookie` | Street Rookie | 500 | 1 | 75 | 150 | easy |
| `corner_hunter` | Corner Hunter | 1,000 | 3 | 120 | 250 | medium |
| `slide_master` | Slide Master | 2,500 | 5 | 200 | 500 | medium |
| `midnight_run` | Midnight Run | 5,000 | 8 | 350 | 900 | hard |
| `drift_king` | Drift King | 10,000 | 12 | 600 | 2,000 | expert |

Each entry uses `id`, `label`, `description`, `targetScore`, `minLevel`, `xpReward`, `moneyReward` and `difficulty`. To offer a new challenge at the meet, add its `id` to `challengeIds` in [meetspot.lua](meetspot.md).

# Integrations

## MTL-Bridge

All framework and third-party connections go through MTL-Bridge. Set these in `MTL-Bridge/shared/config.lua`:

| Bridge option | Used by drifting for |
| --- | --- |
| `Config.Framework` | Players, payouts, wagers and owned vehicles |
| `Config.Target` | Talking to the race organizer |
| `Config.Notifications` | Notifications |

## MTL-Advanced-Tablet

The Drift app shows the player's profile, garage and the leaderboard. Players use it to register cars, start challenges, send and accept live duels and manage claim zones.

## Useful exports

### Server

```lua
exports['MTL-Advanced-Drifing']:IsPlayerDrifting(source)
exports['MTL-Advanced-Drifing']:GetPlayerDriftScore(source)
exports['MTL-Advanced-Drifing']:GetPlayerDriftLevel(source, function(level) end)
exports['MTL-Advanced-Drifing']:AddPlayerDriftXp(source, amount, function(result) end)
exports['MTL-Advanced-Drifing']:GetVehicleDriftLevel(source, plate, function(level) end)
exports['MTL-Advanced-Drifing']:HasDriftMembership(source, function(active) end)
```

### Client

```lua
exports['MTL-Advanced-Drifing']:IsPlayerDrifting()
exports['MTL-Advanced-Drifing']:GetDriftScore()
exports['MTL-Advanced-Drifing']:GetChainScore()
exports['MTL-Advanced-Drifing']:IsInActiveDuel()
exports['MTL-Advanced-Drifing']:OpenMeetSpotMenu()
exports['MTL-Advanced-Drifing']:StartHudEdit('both')
```

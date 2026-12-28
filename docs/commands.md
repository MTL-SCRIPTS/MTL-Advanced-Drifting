# commands

## Player commands

| Command | Description |
| --- | --- |
| `/drifthud` | Opens the HUD editor for moving and resizing. |
| `/drifthud drag` | Only moves the HUD. |
| `/drifthud scale` | Only resizes the HUD. |
| `/drifthud both` | Moves and resizes the HUD. |

In the editor, drag to move, scroll to scale, press **Enter** to save or **Backspace** to cancel. The command name is set by `Config.UI.hudEdit.command`.

## Staff commands

| Command | Description |
| --- | --- |
| `/driftzone` | Shows your current position as a `vector4` for use in `shared/missionzones.lua`. |

The command name is set by `Config.MissionZones.setupCommand`.

## Staff access

`/driftzone` requires the ace permission in `Config.MissionZones.setupAce`, which is `group.admin` by default.

```cfg
add_ace group.admin group.admin allow
```

No key mappings are registered.

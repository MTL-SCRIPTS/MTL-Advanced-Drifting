# Installation

## 1. Add the resource

Place the `MTL-Advanced-Drifing` folder in your server's `resources` folder. Keep the folder name unchanged.

## 2. Database

The resource creates its tables automatically on startup. You can also import them yourself with `install/main.sql`, or with the matching file for your framework:

- `sql/qbcore/main.sql`
- `sql/qbox/main.sql`
- `sql/esx/main.sql`

Each framework folder also has a `refresh.sql` that deletes the main drift tables. Only use it when you want to reset drift progress. It leaves the membership and claim zone tables in place.

No inventory items are needed.

### Upgrading an older install

If you are updating from an older version, run the matching `sql/migrate_*.sql` files:

| File | Adds |
| --- | --- |
| `migrate_claim_zones.sql` | Membership and claim zone tables |
| `migrate_highest_milestone.sql` | Saved milestones |
| `migrate_hud_layout.sql` | Saved HUD layout |
| `migrate_is_owned.sql` | Owned or borrowed vehicle flag |
| `migrate_levels_into_stats.sql` | Moves XP from the old `mtl_drift_levels` table |
| `migrate_registered_vehicles.sql` | Registered vehicles table |
| `migrate_registered_vehicles_upgrade.sql` | Newer registered vehicle columns |
| `migrate_vehicle_photo.sql` | Garage photos |

Use `migrate_registered_vehicles_upgrade.sql` in place of `migrate_build_bonus.sql` and `migrate_vehicle_level.sql`.

## 3. Start the resources

```cfg
ensure ox_lib
ensure oxmysql
ensure PolyZone
ensure MTL-Bridge
ensure MTL-Advanced-Tablet
ensure MTL-Advanced-Drifing
```

Start your meet spot map before this resource.

## 4. Give staff access

```cfg
add_ace group.admin group.admin allow
```

This allows `/driftzone`. See [commands](commands.md).

## 5. Configure

1. Choose your meet spot in `shared/meetspot.lua`.
2. Update the rival and crew zones in `shared/missionzones.lua` to match your map.
3. Check the allowed vehicle classes and payouts in `shared/config.lua`.
4. Review the extra meet cars in `Config.meetlocations` in `shared/peds.lua`. They are placed in the K4MB1 underground meet.

## 6. Test in-game

Visit the race organizer, register a car in the drift garage and start drifting. By default, only registered cars earn points.

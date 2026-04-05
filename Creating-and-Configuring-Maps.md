## Overview

Map metadata is stored in MongoDB:

```text
collection: maps
document _id (Murder Mystery): murdermystery
```

The map config is scoped under:

```json
{
  "gameTypes": {
    "murdermystery": {
      "activeMap": "...",
      "rotation": ["..."],
      "maps": [ ... ],
      "serverTypes": { ... }
    }
  }
}
```

World templates on disk:

```text
docker/production/maps/<gameKey>/<worldDirectory>/
```

Build exports can also write to:

```text
docker/development/maps/<gameKey>/<worldDirectory>/
```

For Murder Mystery:

```text
docker/production/maps/murdermystery/<worldDirectory>/
docker/development/maps/murdermystery/<worldDirectory>/
```

## Naming Rules

- If a map name contains `hub` (case-insensitive), it is treated as a hub map.
- Otherwise, it is treated as a game map.
- `worldDirectory` is the canonical folder/map key.
- `name` is display text derived from `worldDirectory`.
  - Example: `archives_top_floor` -> `Archives Top Floor`

## Build Server Workflow

1. Join the build server (staff only).
2. Teleport into the target world.
3. Run:

   ```bash
   /edit <gameType>
   ```

Use explicit game types:

- `MURDER_MYSTERY_HUB`
- `MURDER_MYSTERY_GAME`

Notes:

- `/edit` is blocked in world named `world`.
- Hub/game edit mode must match world naming rule.
  - `hub` in world name => use hub mode
  - no `hub` in world name => use game mode

## Edit Menu Actions

### Game Type

- `Player Spawn` (left-click): appends to `maps[].spawns[]`
- `Player Spawn` (right-click): sets `maps[].pregameSpawn` (single value)
- `Drop Item`: appends to `maps[].dropItem[]`
- `Locations`: list/teleport/delete saved entries
- `Save Map`: exports world template to map roots

### Hub Type

- `Hub Spawn`: toggles `maps[].hubSpawn`
  - When set, this map is promoted to `activeMap`.
- `Hub NPC Menu`: manages Click-to-Play and Profile NPC entries
- `Parkour`:
  - Click flow creates start/end route (with checkpoints via right-click)
  - If already configured, it resets parkour route data
- `Leaderboards`:
  - Click adds/resets selected metric leaderboard hologram entry
  - Right-click cycles leaderboard metric
- `Information`: adds/resets hub image display entry
- `Locations`: list/teleport/delete saved entries
- `Save Map`: exports world template to map roots

## Saving a Map

When you click **Save Map**, the build plugin:

1. Verifies no other players are in that world.
2. Teleports you to a transit world.
3. Saves and unloads the source world.
4. Copies source world folder to configured map roots:

   ```text
   /production/maps/<gameKey>/<sourceWorldName>
   /development/maps/<gameKey>/<sourceWorldName> (if MAP_ROOT_DEVELOPMENT is set)
   ```

5. Updates Mongo map config for that `gameKey`:
   - creates/updates `worldDirectory`
   - normalizes `name` from `worldDirectory`
   - applies rotation/active defaults
6. Reloads the world and teleports you back.

## Rotation and Active Map Behavior

On build edits/exports:

- Map is ensured in `gameTypes.<gameKey>.rotation`.
- If `activeMap` is empty, it is set to the edited `worldDirectory`.
- If `activeMap` is an alias (`hub`, `default`, `world`, `world_nether`, `world_the_end`), it is migrated to the concrete `worldDirectory`.
- Setting **Hub Spawn** sets `activeMap` to that map.

## Runtime (Paper Entrypoint)

Runtime uses:

- `GAME_TYPE`
- `MAP_NAME` (optional)
- `WORLD_NAME` (defaults to `world`)
- `MAP_APPLY_MODE` (`copy` or `link`)
- `MAP_ROOT` (default `/maps`)

When `MAP_NAME` is empty on non-build servers, bootstrap resolves map from Mongo first, then data-world marker/fallback directory logic.

Template source base:

```text
/maps/${GAME_TYPE}/${MAP_NAME}
```

Apply modes:

- `copy`:
  - copies resolved template into `/data/${WORLD_NAME}`
  - writes `.hypixel-map-source` marker
- `link`:
  - creates `/data/${MAP_NAME}` symlink to template
  - sets `level-name=${MAP_NAME}`

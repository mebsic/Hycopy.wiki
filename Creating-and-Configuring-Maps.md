## Creating and Configuring Maps

### Overview

Map metadata is stored in MongoDB:

```text
collection: maps
document _id (Murder Mystery): murdermystery
```

The map config is structured under:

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

World templates are stored on disk at:

```text
docker/maps/<gameKey>/<worldDirectory>/
```

For Murder Mystery:

```text
docker/maps/murdermystery/<worldDirectory>/
```

### Naming Rules

- If a map name contains `hub` (case-insensitive), it is treated as a hub map.
- Otherwise, it is treated as a game map.
- `worldDirectory` is the canonical folder/map key.
- `name` is display text derived from `worldDirectory` (for example `archives_top_floor` -> `Archives Top Floor`).

### Build Server Workflow

1. Join the build server (staff only).
2. Teleport into the target map world.
3. Run:

```bash
/edit <gameType>
```

Use explicit game types:
- `MURDER_MYSTERY_HUB`
- `MURDER_MYSTERY_GAME`

Notes:
- `/edit` is blocked in world named `world`.
- Hub/game edit mode must match world naming rule (`hub` in name => hub mode).

### Edit Menu Actions

### Game Mode (`*_GAME`)

- `Player Spawn` (left-click): appends to `maps[].spawns[]`
- `Player Spawn` (right-click): sets `maps[].pregameSpawn` (single value)
- `Drop Item`: appends to `maps[].dropItem[]`
- `Locations`: list/teleport/delete saved entries
- `Save Map`: exports world template to `/maps/<gameKey>/<worldDirectory>`

### Hub Mode (`*_HUB`)

- `Hub Spawn`: sets both `maps[].hubSpawn` and `maps[].lobbySpawn`
- `Hub NPC Menu`: adds Click-to-Play/Profile NPC entries
- `Parkour`: creates or resets parkour route data
- `Leaderboards`: adds leaderboard hologram entry
- `Locations`: list/teleport/delete saved entries
- `Save Map`: exports world template to `/maps/<gameKey>/<worldDirectory>`

### What “Save Map” Does

When you click **Save Map**, the build plugin:

1. Verifies no other players are in that world.
2. Teleports you to a transit world.
3. Saves and unloads the source world.
4. Copies source world folder to:

```text
/maps/<gameKey>/<sourceWorldName>
```

5. Updates Mongo map config (creates/updates `worldDirectory`, `name`, and rotation defaults).
6. Reloads the world and teleports you back.

### Rotation and Active Map Behavior

On build edits/exports:

- Map is ensured in `gameTypes.<gameKey>.rotation`.
- If `activeMap` is empty (or an alias like `hub`, `default`, or `world`), it is migrated to the concrete `worldDirectory`.
- Setting **Hub Spawn** promotes that map to `activeMap`.

### Runtime Server Bootstrap (Paper Entrypoint)

Runtime reads:

- `GAME_TYPE`
- `MAP_NAME` (optional; resolved from Mongo when empty on non-build servers)
- `WORLD_NAME` (defaults to `world`)
- `MAP_APPLY_MODE` (`copy` or `link`)
- `MAP_ROOT` (default `/maps`)

Template source:

```text
/maps/${GAME_TYPE}/${MAP_NAME}
```

Apply modes:

- `copy`: template copied into `/data/${WORLD_NAME}` (default behavior)
- `link`: `/data/${MAP_NAME}` becomes symlink to template, and `level-name=${MAP_NAME}`

### Manual Fallback Export

If needed, copy directly from build container:

```bash
mkdir -p docker/maps/<gameKey>
docker compose cp build:/data/<worldDirectory> docker/maps/<gameKey>/
```

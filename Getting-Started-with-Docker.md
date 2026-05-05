## Quick Start

1. Build plugin jars:

   ```bash
   ./gradlew shadowAll
   ```

   This builds shaded jars and copies runtime plugin jars into `docker/development/plugins/`:
   - `Hycopy.jar`
   - `MurderMystery.jar`
   - `HycopyBuild.jar`
   - `HycopyProxy.jar`

2. Set secrets in `.env` (single source of truth for credentials).

3. Edit shared non-secret runtime settings in:

   ```text
   docker/production/config.json
   ```

4. Start the stack:

   ```bash
   docker compose up --build
   ```

5. Connect to:

   ```text
   localhost:25565
   ```

## Services and Ports

- `velocity` publishes `25565` to the host.
- `mongo` publishes `27017` to `${MONGO_BIND_IP:-127.0.0.1}` by default.
- `redis` is internal-only (no host port mapping in Compose).
- `control-panel` is internal-only (no host port mapping).
- `murder-mystery-hub`, `murder-mystery-game`, and `build` are backend services discovered by proxy from Mongo `server_registry` heartbeats.
- `build` uses `SERVER_ID=build`, so it registers in Mongo with `_id=build`.

## Start Order

- `control-panel` waits for healthy `mongo` and `redis`.
- Before `control-panel` API starts, its entrypoint copies required jars from `docker/development/plugins/` to `docker/production/plugins/` and verifies all required jars exist.
- `murder-mystery-hub`, `murder-mystery-game`, and `build` wait for healthy `mongo`, `redis`, and `control-panel`.
- `velocity` waits for healthy `murder-mystery-hub` and `murder-mystery-game`.
- `control-panel` `/readyz` validates Docker daemon ping, Compose project detection, and Mongo ping.

## Runtime Defaults

- Paper image build default:
  - `PAPER_VERSION=1.8.8`
- If that version cannot be resolved from the Paper API, bootstrap falls back to the latest available **1.8.x** version.
- Hub defaults:
  - `SERVER_MAX_PLAYERS=100`
- Build defaults:
  - `SERVER_MAX_PLAYERS=10`
- Game default in Compose:
  - `SERVER_MAX_PLAYERS=16`

## Rollout and `/update`

- Proxy `/update` sends a webhook request to:
  - `ROLLOUT_WEBHOOK_URL` (default `http://control-panel:8080/restart`)
- Optional webhook auth header:
  - `X-Rollout-Token` from `ROLLOUT_WEBHOOK_TOKEN`

### Rollout target selection defaults

- If `ROLLOUT_INCLUDE_SERVICES` and `ROLLOUT_INCLUDE_PREFIXES` are unset, restart targets default to all non-excluded Compose services (`murder-mystery-hub`, `murder-mystery-game`, `build`, `velocity`).
- Service order default:
  - `ROLLOUT_RESTART_SERVICE_ORDER=murder-mystery-hub,murder-mystery-game,build,velocity`

### Rollout mode defaults

- `ROLLOUT_RESTART_MODE=rebuild` (Compose default in this repo)
- Valid values: `restart`, `recreate`, `rebuild`

### Rollout safety defaults

- `ROLLOUT_MIN_HUB_REPLICAS=2`
- `ROLLOUT_MIN_GAME_REPLICAS=4`
- `ROLLOUT_RESTART_HEALTH_WAIT_SECONDS=180`
- `ROLLOUT_RESTART_TIMEOUT_SECONDS=10`

### Plugin sync + validation

- control-panel syncs plugin jars from `docker/development/plugins/` into `docker/production/plugins/` and validates required plugin jars in `docker/production/plugins/` right before rollout.
- `velocity` restart is skipped unless at least one healthy hub container and one healthy game container exist.

### `/update` behavior

- Before restart/recreate/rebuild, control-panel auto-syncs fresh jars from `docker/development/plugins/` into `docker/production/plugins/`.
- `restart`: restart each target container in-place.
- `recreate`: `docker compose up -d --no-deps --force-recreate` per target service.
- `rebuild`: same as `recreate` plus `--build`.
- Service order follows `ROLLOUT_RESTART_SERVICE_ORDER`.
- Each restarted target is waited for running/healthy state before continuing.

## Autoscale Defaults

- `AUTOSCALE_ENABLED=true`
- `AUTOSCALE_INTERVAL_SECONDS=60`
- `AUTOSCALE_STARTUP_GRACE_SECONDS=10`
- `AUTOSCALE_STARTUP_WAIT_FOR_READY_SERVICES=true`
- `AUTOSCALE_STARTUP_WAIT_TIMEOUT_SECONDS=300`
- `AUTOSCALE_DEFAULT_GAME_TYPE=murdermystery`
- `AUTOSCALE_REGISTRY_COLLECTION=server_registry`
- `AUTOSCALE_COLLECTION=autoscale`
- `AUTOSCALE_STALE_HEARTBEAT_MILLIS=120000`
- `AUTOSCALE_PLAYERS_TTL_SECONDS=180`
- `AUTOSCALE_DRAIN_TIMEOUT_SECONDS=240`
- `AUTOSCALE_SCALE_UP_COOLDOWN_SECONDS=90`
- `AUTOSCALE_SCALE_DOWN_COOLDOWN_SECONDS=300`
- `AUTOSCALE_HYSTERESIS_PLAYERS=0`
- `AUTOSCALE_POLICY_DEFAULT_PLAYERS_PER_STEP=5`
- `AUTOSCALE_POLICY_DEFAULT_HUB_PER_STEP=0`
- `AUTOSCALE_POLICY_DEFAULT_GAME_PER_STEP=1`
- `AUTOSCALE_POLICY_DEFAULT_BASE_HUB=2`
- `AUTOSCALE_POLICY_DEFAULT_BASE_GAME=4`
- `AUTOSCALE_POLICY_DEFAULT_MIN_HUB=2`
- `AUTOSCALE_POLICY_DEFAULT_MIN_GAME=4`
- `AUTOSCALE_POLICY_DEFAULT_MAX_HUB=10`
- `AUTOSCALE_POLICY_DEFAULT_MAX_GAME=50`

## Autoscale Behavior

- control-panel autoscale loop starts after `AUTOSCALE_STARTUP_GRACE_SECONDS`, then runs every `AUTOSCALE_INTERVAL_SECONDS`.
- Container gating can delay the first tick until at least one healthy hub-kind and one healthy game-kind service are available, or until `AUTOSCALE_STARTUP_WAIT_TIMEOUT_SECONDS` is reached.
- Policy/state/metrics/players/drain/event docs are stored in one collection (`autoscale`) with `docType`.
- control-panel ensures a policy exists for the default game type and any game types found from registry/player data.
- Player totals normally come from fresh `server_registry` heartbeats.
- Fresh `docType=players` docs can override the registry player total for a game type until `AUTOSCALE_PLAYERS_TTL_SECONDS` expires.
- Desired server counts are computed from total online players:
  - `step` increases every `playersPerStep` players, with optional `hysteresisPlayers`
  - desired hubs = `baseHub + step * hubPerStep`
  - desired games = `baseGame + step * gamePerStep`
  - desired counts are clamped between min/max policy values
- With defaults, hubs stay at 2, games start at 4, and games add 1 replica per 5 online players up to 50.
- Scale-up uses `docker compose up -d --scale <service>=<count> --no-recreate` and respects `AUTOSCALE_SCALE_UP_COOLDOWN_SECONDS`.
- Scale-down is drain-first:
  - selected servers are marked with active `docType=drain`
  - proxy marks draining servers as `DRAINING` and excludes them from normal routing
  - containers are removed when empty or when `AUTOSCALE_DRAIN_TIMEOUT_SECONDS` is reached
  - scale-down removals respect `AUTOSCALE_SCALE_DOWN_COOLDOWN_SECONDS`
- Manual control-panel endpoints are available for autoscale state, ticks, and external player updates:
  - `GET /autoscale/state`
  - `POST /autoscale/tick`
  - `POST /autoscale/players`

## Secure MongoDB Compass Access (VPS)

Recommended: keep Mongo private and use SSH tunneling.

1. Keep:

   ```text
   MONGO_BIND_IP=127.0.0.1
   ```

2. Open tunnel from your machine:

   ```bash
   ssh -L 27017:127.0.0.1:27017 <user>@<vps-host>
   ```

3. In MongoDB Compass:
   - Host: `127.0.0.1`
   - Port: `27017`
   - Username/password: `MONGO_APP_USERNAME` / `MONGO_APP_PASSWORD` from `.env`
   - Authentication Database: `MONGO_APP_DATABASE`

Note: Mongo credentials are embedded in a URI for container connections; use URL-safe password characters or percent-encode special characters.

## Maps and World Templates

- Map metadata is in Mongo:
  - collection: `maps`
  - default document for Murder Mystery: `_id: murdermystery`
- Map templates are read from:

  ```text
  docker/production/maps/<gameKey>/<worldDirectory>/
  ```

- Build exports can write to both host paths (when configured in Compose):

  ```text
  docker/production/maps/<gameKey>/<worldDirectory>/
  docker/development/maps/<gameKey>/<worldDirectory>/
  ```

- Map name rules:
  - names containing `hub` (case-insensitive) are treated as hub maps
  - all other names are treated as game maps
- Runtime map resolution for hub/game when `MAP_NAME` is unset:
  - first try Mongo map config
  - then try map marker/level-name from existing data world
  - finally fall back to local map directories under `docker/production/maps/<gameKey>/` with server-kind-aware selection
- Map apply modes:
  - `MAP_APPLY_MODE=copy`: copy template into `/data/${WORLD_NAME}` and write `.hycopy-map-source`
  - `MAP_APPLY_MODE=link`: symlink `/data/${MAP_NAME}` to `/maps/${GAME_TYPE}/${MAP_NAME}` and run with `level-name=${MAP_NAME}`

## Build World Archive and Plugin Bootstrap

- Build container supports archive import at boot.
- Set these `.env` keys:
  - `BUILD_WORLD_ARCHIVE_URL`
  - `BUILD_WORLD_ARCHIVE_FORCE_EXTRACT` (`true`/`false`)
- Build world data persists in the named volume `build-data` (`/data`).
- Hub and game servers auto-download `Citizens.jar` by default for hub/game NPC workflows.
- Citizens source default:
  - Citizens 2.0.30 build `b2924`
- Override with:
  - `CITIZENS_URL`
- Build servers (`SERVER_TYPE=BUILD`) auto-download:
  - `Multiverse-Core.jar`
  - `WorldEdit.jar`
  - `VoxelSniper.jar`
  - `VoidGenerator.jar`

## Restart Behavior

Paper bootstrap enforces:

```text
spigot.yml: settings.restart-script: /usr/local/bin/paper-restart.sh
spigot.yml: settings.bungeecord: true
server.properties: online-mode=false
server.properties: allow-nether=false
bukkit.yml: settings.allow-end=false
```

`paper-restart.sh` terminates PID 1 so Docker restarts that container instance.

## Runtime Config

Configuration is split between:

- `.env` for secrets and runtime environment values.
- `docker/production/config.json` for shared non-secret defaults.

When it starts:

- Paper copies config to `/data/plugins/Hycopy/config.json`.
- Velocity copies config to `/server/plugins/hycopyproxy/config.json`.
- Entry points override Mongo/Redis connection fields in copied config from `.env`.

Do not keep real credentials in `docker/production/config.json`.

## Common Config Fields in `docker/production/config.json`

- Menus refresh cadence:
  - `menus.registryDataRefreshTicks`
  - `menus.gameMenuRefreshTicks`
  - `menus.lobbySelectorRefreshTicks`
  - `menus.lobbySelectorDataRefreshTicks`
- MOTD source:
  - `motd.collection`
  - `motd.documentId`
  - `motd.field`
  - `motd.cacheTtlSeconds`
- Proxy registry settings:
  - `proxy.registryCollection`
  - `proxy.registryGroup`
  - `proxy.registryRefreshSeconds`
  - `proxy.registryStaleSeconds`

## Mongo Collections Created on Start

- Core plugin ensures:
  - `profiles`
  - `punishments`
  - `murdermystery_knife_skins`
  - `murdermystery_role_chances`
  - `murdermystery_knife_menu_state`
  - `murdermystery_information`
  - `server_registry`
  - `boss_bar_messages`
  - `rank_gift_history`
  - `chat_messages`
  - `maps`
  - `proxy_settings`

- Proxy plugin ensures:
  - configured MOTD collection (default `proxy_settings`)
  - configured friends collection (default `friends`)
  - configured registry collection (default `server_registry`)
  - `profiles`
  - `maps`
  - `autoscale`
  - `chat_messages`

- Proxy seeds the MOTD document on first run using configured `motd.documentId` (default `motd`).

### Quick Start

1. Build plugin jars:
   ```bash
   ./gradlew shadowAll
   ```
   This builds all shaded jars and copies runtime plugin jars into `docker/plugins/`:
   - `Hypixel.jar`
   - `MurderMystery.jar`
   - `HypixelBuild.jar`
   - `HypixelProxy.jar`
2. Set secrets in `.env` (single source of truth for credentials).
3. Edit shared non-secret runtime settings in:
   ```text
   docker/config.json
   ```
4. Start the stack:
   ```bash
   docker compose up --build
   ```
5. Connect to:
   ```text
   localhost:25565
   ```

### Services and Ports

- `velocity` publishes `25565` to the host.
- `mongo` publishes `27017` to `${MONGO_BIND_IP:-127.0.0.1}` by default.
- `redis` is internal-only (no host port mapping in Compose).
- `control-panel` is internal-only (no host port mapping).
- `murder-mystery-hub`, `murder-mystery-game`, and `build` are backend services discovered by proxy from Mongo `server_registry` heartbeats.
- `build` uses `SERVER_ID=build`, so it registers in Mongo with `_id=build`.

### Start Order

- `plugin-init` runs first, copies required jars from `docker/plugins/` into `docker/production/`, and verifies required jars in `docker/production/`.
- `control-panel` waits for healthy `mongo` and `redis`.
- `murder-mystery-hub`, `murder-mystery-game`, and `build` wait for healthy `mongo`, `redis`, `control-panel`, and successful `plugin-init`.
- `velocity` waits for healthy `murder-mystery-hub`, healthy `murder-mystery-game`, and successful `plugin-init`.
- `control-panel` `/readyz` validates Docker daemon ping, Compose project detection, and Mongo ping.

### Runtime Defaults

- Paper image build default is:
  - `PAPER_VERSION=1.8.8`
- If that version cannot be resolved from Paper API, bootstrap falls back to the latest available version.
- Hub defaults:
  - `SERVER_MAX_PLAYERS=100`
- Build defaults:
  - `SERVER_MAX_PLAYERS=10`
- Game default in Compose:
  - `SERVER_MAX_PLAYERS=16`

### Rollout and `/update`

- Proxy `/update` sends a webhook request to:
  - `ROLLOUT_WEBHOOK_URL` (default `http://control-panel:8080/restart`)
- Optional webhook auth header:
  - `X-Rollout-Token` from `ROLLOUT_WEBHOOK_TOKEN`
- Rollout target selection defaults:
  - `ROLLOUT_INCLUDE_SERVICES=velocity,build`
  - `ROLLOUT_INCLUDE_PREFIXES=murder-mystery-hub,murder-mystery-game`
  - `ROLLOUT_RESTART_SERVICE_ORDER=murder-mystery-hub,murder-mystery-game,build,velocity`
- Rollout mode defaults:
  - `ROLLOUT_RESTART_MODE=rebuild` (Compose default in this repo)
  - valid values: `restart`, `recreate`, `rebuild`
- Rollout safety defaults:
  - `ROLLOUT_MIN_HUB_REPLICAS=2`
  - `ROLLOUT_MIN_GAME_REPLICAS=2`
  - `ROLLOUT_RESTART_HEALTH_WAIT_SECONDS=180`
  - `ROLLOUT_RESTART_TIMEOUT_SECONDS=10`
- Plugin sync + validation:
  - control-panel syncs plugin jars from `docker/plugins/` into `docker/production/` and validates required plugin jars in `docker/production/` right before rollout.
- `velocity` restart is skipped unless at least one healthy hub container and one healthy game container exist.

### `/update` Behavior

- Before restart/recreate/rebuild, control-panel auto-syncs fresh jars from `docker/plugins/` into `docker/production/`.
- `restart`: restart each target container in-place.
- `recreate`: `docker compose up -d --no-deps --force-recreate` per target service.
- `rebuild`: same as `recreate` plus `--build`.
- Service order follows `ROLLOUT_RESTART_SERVICE_ORDER`.
- Each restarted target is waited for running/healthy state before continuing.

### Autoscale Defaults

- `AUTOSCALE_ENABLED=true`
- `AUTOSCALE_INTERVAL_SECONDS=60`
- `AUTOSCALE_STARTUP_GRACE_SECONDS=60`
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
- `AUTOSCALE_HYSTERESIS_PLAYERS=20`
- `AUTOSCALE_POLICY_DEFAULT_PLAYERS_PER_STEP=75`
- `AUTOSCALE_POLICY_DEFAULT_HUB_PER_STEP=1`
- `AUTOSCALE_POLICY_DEFAULT_GAME_PER_STEP=1`
- `AUTOSCALE_POLICY_DEFAULT_BASE_HUB=2`
- `AUTOSCALE_POLICY_DEFAULT_BASE_GAME=2`
- `AUTOSCALE_POLICY_DEFAULT_MIN_HUB=2`
- `AUTOSCALE_POLICY_DEFAULT_MIN_GAME=2`
- `AUTOSCALE_POLICY_DEFAULT_MAX_HUB=12`
- `AUTOSCALE_POLICY_DEFAULT_MAX_GAME=24`

### Autoscale Behavior

- control-panel autoscale loop runs every `AUTOSCALE_INTERVAL_SECONDS`.
- Container gating can delay first tick until at least one healthy hub-kind and game-kind service is available.
- Policy/state/metrics/players/drain/event docs are stored in a single collection (`autoscale`) with `docType`.
- Scale-down is drain-first:
  - selected servers are marked with active `docType=drain`
  - proxy excludes draining servers from routing
  - containers are removed when empty or when drain timeout is reached

### Manual Autoscale APIs (Internal)

External players override:

```bash
docker compose exec -T control-panel wget -qO- \
  --header='Content-Type: application/json' \
  --header='X-Rollout-Token: '"${ROLLOUT_WEBHOOK_TOKEN}" \
  --post-data='{"gameType":"murdermystery","onlinePlayers":120,"source":"web"}' \
  http://127.0.0.1:8080/autoscale/players
```

Manual autoscale tick:

```bash
docker compose exec -T control-panel wget -qO- \
  --header='X-Rollout-Token: '"${ROLLOUT_WEBHOOK_TOKEN}" \
  --post-data='{}' \
  http://127.0.0.1:8080/autoscale/tick
```

Manual scaling is still available:

```bash
docker compose up --build --scale murder-mystery-hub=2 --scale murder-mystery-game=3
```

### Secure MongoDB Compass Access (VPS)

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

### Maps and World Templates

- Map metadata is in Mongo:
  - collection: `maps`
  - document for Murder Mystery: `_id: murdermystery`
- Map templates are stored on disk at:
  ```text
  docker/maps/<gameType>/<mapName>/
  ```
- Current repo template example:
  ```text
  docker/maps/murdermystery/hub/
  ```
- Map name rules:
  - names containing `hub` (case-insensitive) are treated as hub maps
  - all other names are treated as game maps
- Runtime map resolution for hub/game when `MAP_NAME` is unset:
  - first try Mongo map config
  - if unavailable/empty, fall back to local map directories under `docker/maps/<gameType>/` with server-kind-aware selection
- Map apply modes:
  - `MAP_APPLY_MODE=copy`: copy template into `/data/${WORLD_NAME}`
  - `MAP_APPLY_MODE=link`: symlink `/data/${MAP_NAME}` to `/maps/${GAME_TYPE}/${MAP_NAME}` and run with `level-name=${MAP_NAME}`
- Build server map export writes edited worlds to:
  ```text
  /maps/<gameType>/<worldDirectory>
  ```
  and updates Mongo map metadata for that exported world.

### Build World Archive and Plugin Bootstrap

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

### Restart Behavior

Paper enforces:

```text
settings.restart-script: /usr/local/bin/paper-restart.sh
settings.bungeecord: true
server.properties: online-mode=false
server.properties: allow-nether=false
bukkit.yml: settings.allow-end=false
```

`paper-restart.sh` terminates PID 1 so Docker can restart that container instance.

### Runtime Config

Configuration is split between:

- `.env` for secrets and runtime environment values.
- `docker/config.json` for shared non-secret defaults.

When it starts:

- Paper copies config to `/data/plugins/Hypixel/config.json`.
- Velocity copies config to `/server/plugins/hypixelproxy/config.json`.
- Entry points override Mongo/Redis connection fields in copied config from `.env`

Do not keep real credentials in `docker/config.json`.

### Common Config Fields in `docker/config.json`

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

### Mongo Collections Created on Start

- Core plugin ensures:
  - `profiles`
  - `leaderboards`
  - `punishments`
  - `murdermystery_role_chances`
  - `knife_skins`
  - `server_registry`
  - `boss_bar_messages`
  - `core_migrations`
  - `rank_gift_history`
  - `maps`
- Proxy plugin ensures:
  - configured MOTD collection (default `proxy_settings`)
  - configured friends collection (default `friends`)
  - configured registry collection (default `server_registry`)
  - `profiles`
  - `maps`
  - `autoscale`
- Proxy seeds MOTD document on first run using configured `motd.documentId` (default `motd`).

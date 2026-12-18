# DiskSteward Official Apps (`disksteward-apps`)

Official Docker Compose application catalog for **DiskSteward** cold-data home servers.

## Design Principles

1. **One folder per app, plain Docker Compose:** Every app lives under `apps/<app-id>/docker-compose.yml` (+ `icon.svg`) with declarative metadata in the top-level `x-disksteward:` extension block (or optional `app.yaml` sidecar). No hand-edited monolithic `index.json` or manual SHA-256 hashes in Git.
2. **Cold-data safety first:**
   - **`kind: data` bindings** hold the app's payload — the documents, downloads, uploads, or working folders that belong on an attached drive.
   - **`kind: library` bindings** point at media, photo, document, or archive Named Dirs that may live on detachable cold-storage drives.
   - **App-internal state** (configuration, databases, indexes, caches) uses a Compose **named volume**, keeping it on the system disk instead of occupying a cold-storage drive. DiskSteward lists volumes under Docker → Volumes and backs them up with a container-consistent snapshot.
   - DiskSteward renders every binding to `${DS_NAMED_DIR_<NAME>:?named dir <name> is not available}` with `bind.create_host_path: false` so a detached drive never causes Docker to silently write to `/`.
3. **Zero scripts, strict Compose contract:** Catalog entries are declarative only. No `build:`, `env_file:`, `extends:`, `include:`, `secrets:`, `configs:`, or fixed `container_name:`. Privileged capabilities (`privileged`, `host_network`, `pid_host`, `ipc_host`, `devices`, `gpu`, `docker_socket`) must be explicitly declared in `requires.capabilities`.
4. **Works both pre-built (CDN / GitHub Pages) and unbuilt (Git / ZIP / local folder):**
   - CI runs `ds-appstore build` to compile `dist/index.json` (with verified `compose_sha256` digests and stripped `x-disksteward` blocks) and `dist/apps/<id>/...` for single-request `ETag`-cached syncs.
   - Users forking this repository for their own custom store can point DiskSteward directly at their GitHub/Gitea repo URL, a `.zip` archive URL, or a local directory — DiskSteward compiles unbuilt `apps/<id>/` trees in memory on sync.

## Repository Layout

```text
disksteward-apps/
├── store.yaml                        # Store identity & display metadata
├── renovate.json                     # Automated image tag update PRs
├── .github/workflows/publish.yml     # Validates apps & publishes dist/ to GitHub Pages
└── apps/
    ├── syncthing/
    │   ├── docker-compose.yml        # Compose spec + x-disksteward metadata
    │   └── icon.svg                  # Square SVG/PNG app icon
    ├── jellyfin/
    ├── immich/
    ├── paperless-ngx/
    ├── navidrome/
    ├── qbittorrent/
    ├── sftpgo/
    ├── kiwix/
    └── vaultwarden/
```

## Bundled apps

| App | Category | Data folders |
|---|---|---|
| Syncthing | Sync & backup | Synced folder (config in Docker volume) |
| Jellyfin | Media | Read-only media library (config & cache in Docker volumes) |
| Immich | Photos & documents | Media store + optional read-only library (state in Docker volumes) |
| Paperless-ngx | Photos & documents | Document archive, optional scan inbox (index in Docker volume) |
| Navidrome | Media | Read-only music library (database & cache in Docker volumes) |
| qBittorrent | Downloads | Downloads folder (client config in Docker volume) |
| SFTPGo | Files & sharing | Optional storage folder (service database in Docker volume) |
| Kiwix | Utilities | Read-only ZIM archive folder (stateless) |
| Vaultwarden | Security | Encrypted vault database (in a Docker volume) |

## Validating & Building Locally

From `disksteward-core` (once `cmd/ds-appstore` is built):

```bash
# Validate all app definitions, capabilities, bindings, and Compose syntax
go -C ../disksteward-core run ./cmd/ds-appstore validate .

# Compile static dist/index.json and normalized dist/apps/*
go -C ../disksteward-core run ./cmd/ds-appstore build --src . --out ./dist
```

## Adding or Updating an App

1. Create `apps/<app-id>/docker-compose.yml` (`<app-id>` matches `^[a-z0-9][a-z0-9._-]*$`).
2. Add `apps/<app-id>/icon.svg` (or `icon.png`).
3. Declare payload mounts under `x-disksteward.bindings` (`kind: data` or `kind: library`) with clear `label` and `description` strings. Keep app-internal state (configuration, databases, indexes, caches) in a Compose named volume instead of a binding.
4. Declare user-configurable environment variables under `x-disksteward.env` (`text`, `password`, `email`, `number`, `fqdn`, `ip`, `url`, `random`, `boolean`). Secrets use `type: random` with a `length` or `type: password`.
5. Pin explicit upstream version tags (avoid `:latest` where upstream publishes versioned tags) so upgrades are deterministic and diffable.
6. Run `ds-appstore validate .` before opening a PR.

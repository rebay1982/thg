# InfluxDB Docker Compose Notes

## Production Storage

Combine `docker-compose.yml` with `docker-compose.prod.yml` to reuse the existing production InfluxDB storage:

- Image: `influxdb:2.7.0`, matching the current server version.
- Data: the existing host directory specified by `THG_INFLUXDB_DATA_PATH`, mounted at `/var/lib/influxdb2`.
- Config: the existing Docker volume named by `THG_INFLUXDB_CONFIG_VOLUME`, mounted at `/etc/influxdb2`.

Store both values in the server's ignored `.env.prod` file alongside the production sink and MQTT settings. The local ignored copy contains the previously confirmed production storage values. Neither storage setting has a default; missing or empty values fail configuration validation. Keep `.env.prod` private and provision it separately from a repository clone.

The data bind mount has `create_host_path: false`, so a missing directory fails instead of creating an empty one. The config volume is declared `external: true`, so Compose requires the existing volume rather than creating a replacement.

The production overlay is specific to the production host, not a fresh-stack baseline. For the existing local development storage, use `docker-compose.dev.yml` instead. Always select an overlay: the base file alone does not configure persistent storage.

Production Mosquitto and Grafana mounts still need inspection before deploying the stack. Their existing configuration, credentials, dashboards, and data must be preserved too. The prod overlay requires their storage variables as well; see the production storage table in the root `README.md`. The current `.env.prod` intentionally remains incomplete until those values are known.

## Before Switching To Compose

1. Stop the existing `influxdb` container.
2. Back up both the data directory identified by `THG_INFLUXDB_DATA_PATH` and the config volume while InfluxDB is stopped.
3. Keep the old container and its volumes for rollback. Do not remove it with `docker rm -v`.
4. Validate the Compose configuration, then start the replacement.

Do not run the old and new InfluxDB containers simultaneously: both publish port `8086`, and they must never access the same data directory concurrently.

Compose retains `restart: unless-stopped` and its healthcheck; production currently has no automatic restart policy.

## InfluxDB Init Variables

Do not add `DOCKER_INFLUXDB_INIT_*` variables when attaching to this existing deployment. It is already initialized.

The `thgsink` service still needs a valid token, organization, and bucket:

```text
THG_INFLUXDB_WRITE_TOKEN
THG_INFLUXDB_ORGANIZATION
THG_INFLUXDB_BUCKET
```

## Validation Before Starting

With the storage, sink, and MQTT settings in `.env.prod`, validate the configuration without starting containers:

```sh
docker compose -f docker-compose.yml -f docker-compose.prod.yml \
  --env-file ./.env.prod config --quiet
```

Once all production mounts are confirmed, backups are complete, and the old containers are stopped, start the stack:

```sh
docker compose -f docker-compose.yml -f docker-compose.prod.yml \
  --env-file ./.env.prod up -d --build
```

## Session Resume

OpenCode session ID:

```text
ses_1cd84b5a8ffeBRBXWB6tEAtpYq
```

Resume this conversation from the repo root with:

```sh
opencode --session ses_1cd84b5a8ffeBRBXWB6tEAtpYq
```

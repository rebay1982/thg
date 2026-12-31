# InfluxDB Docker Compose Notes

## Production Storage

Combine `docker-compose.yml` with `docker-compose.prod.yml` for production InfluxDB storage:

- Image: `influxdb:2.7.0`, matching the current server version.
- Data: `THG_INFLUXDB_DATA_PATH`, defaulting to `./data`, mounted at `/var/lib/influxdb2`.
- Config: `THG_INFLUXDB_CONFIG_VOLUME`, defaulting to a project-prefixed `influxdb-config` volume, mounted at `/etc/influxdb2`.

Missing storage is created and reused on later starts. For an existing server, set both overrides in its ignored `.env.prod` to the actual data directory and config volume name; otherwise defaults can select empty storage. The local ignored copy retains the confirmed production values. Keep `.env.prod` private and provision it separately from a repository clone. Do not use `down -v`: Compose now manages named volumes and can delete them, including explicitly named ones.

The production overlay uses the server-specific overrides in `.env.prod` when supplied. For development, use `docker-compose.dev.yml` instead. Always select an overlay: the base file alone does not configure persistent storage.

Production Mosquitto and Grafana mounts still need inspection before migrating the existing stack. Preserve their existing configuration, credentials, dashboards, and data by setting their storage overrides; see the root `README.md`. Configuration validation cannot detect whether defaults point to the intended existing data.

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

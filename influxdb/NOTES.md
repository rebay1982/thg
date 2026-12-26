# InfluxDB Docker Compose Notes

## Production Storage

The root `docker-compose.yml` reuses the existing production InfluxDB storage:

- Image: `influxdb:2.7.0`, matching the current server version.
- Data: host directory `/opt/influxdb2-data`, mounted at `/var/lib/influxdb2`.
- Config: existing Docker volume `0ff466610c47ff4d8c6beea70b24ffa9d329b7253a7c52f730d31ad13d0a3a34`, mounted at `/etc/influxdb2`.

The data bind mount has `create_host_path: false`, so a missing directory fails instead of creating an empty one. The config volume is declared `external: true`, so Compose requires the existing volume rather than creating a replacement.

This configuration is specific to the production host, not a fresh-stack baseline. On another host, restore both storage locations or explicitly configure different storage before starting InfluxDB.

## Before Switching To Compose

1. Stop the existing `influxdb` container.
2. Back up both `/opt/influxdb2-data` and the config volume while InfluxDB is stopped.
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

With the required sink and MQTT environment variables set, validate the configuration without starting containers:

```sh
docker compose config --quiet
```

Once the backups are complete and the old InfluxDB container is stopped, start the stack:

```sh
docker compose up -d --build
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

# thg
Temperature and Hygrometer IoT project.


# Setup, installation, and configuration
The initial intention was to use docker for both the MQTT broker and InfluxDB but the only Raspberry Pi that was laying
around was an original B+. Resources were quite limited. On top of having limited resources, the majority of the
services needed for the project have long moved on from the old `armhf` 32bit architecture.

This made everything an uphill battle so after some thought, the decision to replace the Raspberry Pi with something
else was made. The rational is that the project isn't about cross platform compilation and making things work on an
obsolete architecture. The Raspberry Pi B+ was replaced with a Trigkey S5 5500U mini PC sporting a widely supported
`x86_64` architecture along with a hefty upgrade in resources and potential at a relatively low price.


## OS Installation
The original idea was running the Rapsberry Pi as a headless server. This hasn't changed after moving on to the new 
mini PC. Archlinux was chosen as the prime candidate for a barebones console-only installation.

1. Install Archlinux by following the Arch Wiki documentation.
2. Install SSH, configure it to only work public key authentication, and
[harden](https://www.ssh-audit.com/hardening_guides.html) it.
3. Install Avahi with the `nss-mdns` plugin to make the server discoverable on the local network.
4. Install Docker engine and docker-compose (might come in handy later).

This is a living section of the document. As more services are installed, steps will be added to it. A good candidate
for addition would be Kubernetes if the need for an orchestrator comes up (or simply to play around it with it). These
steps aren't specific to thet project, but lay down the foundations for the infrastructure on which the project with 
run.


## Mosquitto
See the README.md file under `./mosquitto`.

## InfluxDB
See the README.md file under `./influxdb`.

## Grafana
See the README.md file under `./grafana`.

## ESP8266 / Temperature and Humidity probe
See the README.md file under `./arduino`.

## Sink service (Go)
See the README.md file under `./thgsink`

## Docker Compose Environments

- `docker-compose.yml`: common services, images, ports, networking, and application settings.
- `docker-compose.dev.yml`: existing local Mosquitto and InfluxDB storage, plus a default Grafana volume.
- `docker-compose.prod.yml`: required production storage mappings, supplied through the server's environment file.

Always combine the base file with one environment overlay. Do not start the base file alone: it does not configure persistent storage.

### Development

The dev overlay reuses the inspected local Mosquitto data/log volumes, InfluxDB config volume, and `./data` InfluxDB data directory. Mosquitto's configuration and password file remain bind-mounted from `./mosquitto`. Volume names come from the ignored .env.dev file.

The local volumes must already exist; they are external so Compose will not create empty replacements. The InfluxDB data directory must also exist. Images remain as defined in the base file, including InfluxDB `2.7.0`; confirm the existing local server version before switching, and do not use this to downgrade a newer database.

From the repository root, validate without starting containers:

```sh
docker compose -f docker-compose.yml -f docker-compose.dev.yml \
  --env-file ./.env.dev --env-file ./thgsink/config/sink.env config --quiet
```

Before switching, stop the existing `mosquitto` and `influxdb` containers and any standalone sink, then back up their storage. Keep the old containers for rollback and do not remove them with `docker rm -v`. Never run two brokers or InfluxDB instances against the same storage concurrently.

Start the sink and its broker/database dependencies:

```sh
docker compose -f docker-compose.yml -f docker-compose.dev.yml \
  --env-file ./.env.dev --env-file ./thgsink/config/sink.env up -d --build thgsink
```

Use both `-f` options for subsequent Compose commands too. These commands do not start Grafana or migrate its storage.

### Production

Commit the Compose files, but keep server-specific values and credentials in an ignored `.env.prod` file on the server. All storage settings are required, without machine-specific defaults:

| Variable | Existing production storage |
|---|---|
| `THG_INFLUXDB_DATA_PATH` | Absolute host path to the InfluxDB data directory |
| `THG_INFLUXDB_CONFIG_VOLUME` | Docker volume name mounted at `/etc/influxdb2` |
| `THG_MOSQUITTO_CONFIG_PATH` | Absolute host path to the broker's `mosquitto.conf` |
| `THG_MOSQUITTO_PASSWORD_PATH` | Absolute host path to the broker's password file |
| `THG_MOSQUITTO_DATA_VOLUME` | Docker volume name mounted at `/mosquitto/data` |
| `THG_MOSQUITTO_LOG_VOLUME` | Docker volume name mounted at `/mosquitto/log` |
| `THG_GRAFANA_DATA_VOLUME` | Docker volume name mounted at `/var/lib/grafana` |

Named volumes are external: Compose requires them to exist rather than creating empty replacements. Bind mounts do not create missing host paths. The Mosquitto configuration and password file are mounted read-only.

The local ignored `.env.prod` contains only the previously confirmed production InfluxDB storage values. Add the inspected production Mosquitto/Grafana storage values and production sink/MQTT credentials before deployment. Until then, production validation intentionally fails. Do not substitute local development volumes or credentials. See `influxdb/NOTES.md` for migration precautions.

Validate without starting containers:

```sh
docker compose -f docker-compose.yml -f docker-compose.prod.yml \
  --env-file ./.env.prod config --quiet
```

Restrict environment-file permissions with `chmod 600 .env.prod`. Do not commit environment files, the Mosquitto password file, or volume contents. When copying or cloning the repository, provision these ignored files separately.

Before deploying, inspect the production Mosquitto and Grafana mounts:

```sh
docker inspect mosquitto grafana --format '{{.Name}} {{json .Mounts}}'
```

Use the `Name` field for named volumes, not Docker's internal `Source` directory. For bind mounts, use the host `Source` path. The current prod overlay models Mosquitto configuration/password files as binds and its data/logs plus Grafana data as named volumes; confirm those mount types too. If inspection shows a different layout or additional configuration/provisioning mounts, preserve that layout in the prod overlay rather than substituting unrelated storage.

Grafana's existing users, credentials, dashboards, and data sources live in its data storage; preserve that storage instead of resetting initial admin credentials.

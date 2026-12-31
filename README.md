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
- `docker-compose.dev.yml`: development storage, with optional existing volume names.
- `docker-compose.prod.yml`: production storage, with optional server-specific paths and volume names.

Always combine the base file with one environment overlay. Do not start the base file alone: it does not configure persistent storage.

### Development

Compose creates missing volumes and `./data`, then reuses them. Set volume names in the ignored `.env.dev` only when selecting specific volumes; otherwise names are project-prefixed. Mosquitto's configuration and password file remain bind-mounted from `./mosquitto`.

For a fresh installation, follow the [Mosquitto authentication setup](mosquitto/README.md#authenticated-access-to-the-broker) and [InfluxDB onboarding](influxdb/README.md#installing-and-configuration), then set the sink credentials in `thgsink/config/sink.env`. InfluxDB remains pinned to `2.7.0`; do not downgrade a newer database.

From the repository root, validate without starting containers:

```sh
touch .env.dev
docker compose -f docker-compose.yml -f docker-compose.dev.yml \
  --env-file ./.env.dev --env-file ./thgsink/config/sink.env config --quiet
```

Before switching, stop the existing `mosquitto` and `influxdb` containers and any standalone sink, then back up their storage. Keep the old containers for rollback and do not remove them with `docker rm -v`. Never run two brokers or InfluxDB instances against the same storage concurrently.

Start the sink, Grafana, and their broker/database dependencies:

```sh
docker compose -f docker-compose.yml -f docker-compose.dev.yml \
  --env-file ./.env.dev --env-file ./thgsink/config/sink.env up -d --build thgsink grafana
```

Grafana is available at http://localhost:3000. Its named volume preserves users, dashboards, and data sources. Keep the same Compose project name and do not use `down -v`: it deletes managed volumes, including explicitly named ones.

Use both `-f` options for subsequent Compose commands too.

### Production

Commit the Compose files, but keep server-specific values and credentials in an ignored `.env.prod` file on the server. Storage overrides are optional:

| Variable | Default when unset or empty |
|---|---|
| `THG_INFLUXDB_DATA_PATH` | `./data` |
| `THG_INFLUXDB_CONFIG_VOLUME` | Project-prefixed `influxdb-config` volume |
| `THG_MOSQUITTO_CONFIG_PATH` | `./mosquitto/mosquitto.conf` |
| `THG_MOSQUITTO_PASSWORD_PATH` | `./mosquitto/passwd` |
| `THG_MOSQUITTO_DATA_VOLUME` | Project-prefixed `mosquitto-data` volume |
| `THG_MOSQUITTO_LOG_VOLUME` | Project-prefixed `mosquitto-log` volume |
| `THG_GRAFANA_DATA_VOLUME` | Project-prefixed `grafana-data` volume |

Compose creates missing volumes and the InfluxDB data directory, then reuses them. Broker configuration/password files must be prepared first and are mounted read-only. Keep the same project name and do not use `down -v`, which deletes managed volumes, including explicitly named ones.

The local ignored `.env.prod` contains the confirmed production InfluxDB storage values. Before migrating an existing server, supply its actual Mosquitto/Grafana mounts too: leaving overrides unset can select new, empty storage. Supply production sink/MQTT credentials separately from development values. See `influxdb/NOTES.md` for migration precautions.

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

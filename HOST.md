# Monitor

A live dashboard for Linux and macOS: host resources, databases, caches, web servers, queues, and endpoint checks in one page, with Docker containers, systemd services, and drive health on Linux. A Go binary serves the embedded interface and streams updates to your browser.

## Features

- CPU usage per core, load, temperature, memory, swap, and pressure stall information.
- Disk throughput, latency, queue depth, filesystem capacity, inodes, and filesystem errors.
- Network traffic, busiest processes, and Docker container health and resource usage.
- A page for every service and check, with 24 hours of history and live detail: running queries and lock waits, process lists, current operations, slow logs and clients, queues, check events, and every systemd unit.
- A page for every container: live CPU, memory, disk, and network charts, logs, processes, health-check history, limits, security settings, networks, ports, mounts, environment variable names, labels, and Compose siblings.
- Optional statistics for PostgreSQL, MySQL, MariaDB, MongoDB, Redis, Memcached, RabbitMQ, and the web servers and proxies Nginx, Caddy, Traefik, HAProxy, and Apache, any number of instances each.
- Optional HTTP, HTTPS, and TCP checks for anything else, with certificate expiry.
- Optional systemd unit health, covering services installed directly on the host.
- Optional SMART drive health.
- A health summary explaining resource pressure, failed services, drive problems, and pending upkeep; select a finding to jump to its card.
- A 24-hour health strip that stays in view: hover it to see what was wrong at any minute, or select a moment to chart it.
- Charts from 5 minutes to 24 hours that share one time cursor: hover or use the arrow keys to read every chart at the same moment, and click to pin it.
- Alerts by Telegram and email when a problem lasts, with resolution notices, muting, maintenance pauses, and an outbound heartbeat so you also hear when the server itself goes silent.
- Search everything with `/` or ⌘K: containers, their logs, services, checks, systemd units, findings, disks, and sections.
- A section index that stays in view and marks sections with problems; filters for containers by state, Compose project, or text, and for services with problems.
- The browser tab's title and icon show the current health, and the page marks itself stale when updates stop.
- Light and dark themes that follow the system or a saved choice.
- Host metrics update every second; container and service metrics every 5 to 15 seconds.

Host, container, and service metrics are saved in SQLite at `/data/monitor.db` on the persistent `data` volume. Full-resolution samples are retained for 30 minutes and minute summaries for 24 hours; every chart range survives a monitor restart. Writes are batched into a transaction every 5 seconds, and a normal shutdown flushes pending samples. An abrupt termination can lose the latest uncommitted batch; failed writes are logged and retried with a bounded backlog. Old samples are deleted automatically and database pages are reused. Container, service, and SMART detail views remain live only. Alerts use separate JSON files in the same volume and retain up to 30 days of history (500 resolved incidents).

## Quick start

For native monitoring on macOS or Linux, install Go 1.27.2 or newer and run from the repository root:

```sh
go run ./cmd/host
```

Open [http://127.0.0.1:9100](http://127.0.0.1:9100). The app selects the native collector automatically and binds to loopback. No Docker or root access is needed. Stop it with Ctrl+C. To build a standalone binary, run `go build -trimpath -o monitor ./cmd/host`, then `./monitor`.

Metrics and alert history persist under `~/Library/Application Support/monitor` on macOS or `$XDG_CONFIG_HOME/monitor` (default `~/.config/monitor`) on Linux. Set `MONITOR_DATA_DIR` to store them elsewhere, `ADDR` to change the listening address, and `MONITOR_PASSWORD` to enable authentication. Individual file-path settings still take precedence.

macOS reports native CPU usage per core, load, RAM and swap, disk throughput and operation latency, filesystem capacity, network traffic, uptime, and accessible processes. It monitors the writable APFS data volume rather than treating the sealed system volume as a read-only disk failure. Linux pressure metrics, CPU temperature, disk busy time and queue depth, systemd, and package-update status are unavailable on macOS; process visibility follows your account's permissions. Service and endpoint collectors work on both platforms. Native macOS monitoring leaves Docker container collection disabled; use the Linux Docker stack for container resource metrics.

For a Linux server deployed with Docker:

Use a Linux host with Docker Engine and Docker Compose v2. Published images support `linux/amd64` and `linux/arm64`. Container resource metrics use cgroups v2. Host paths and the Docker socket are configurable.

```sh
git clone https://github.com/thekiharani/monitor.git
cd monitor/deploy
cp .env.example .env
chmod 600 .env
```

Set a long, unique `MONITOR_PASSWORD` in `.env`. Optional collectors are disabled in the example configuration; enable only what the server runs:

```dotenv
MONITOR_PASSWORD=replace-with-a-long-unique-password
MYSQL_URL=
REDIS_URL=
CHECKS=
MONITOR_SMART_ENABLED=false
```

Start the stack; Compose creates its own networks and volumes:

```sh
docker compose up -d
docker compose ps
```

Open [http://127.0.0.1:9100](http://127.0.0.1:9100). HTTP Basic authentication accepts any username and the configured password. For a remote server, run this on your computer and open the same URL:

```sh
ssh -N -L 9100:127.0.0.1:9100 user@server
```

## Configuration

Compose reads settings from `deploy/.env`. Native runs read environment variables directly:

| Variable | Purpose |
| --- | --- |
| `MONITOR_PASSWORD` | Dashboard and API password. Empty disables authentication. |
| `MONITOR_DATA_DIR` | Native metrics and alert-history directory; defaults to the user configuration directory's `monitor` subdirectory. In Docker, defaults to `/data`. |
| `MONITOR_BIND` | Published host address; defaults to `127.0.0.1`. |
| `MONITOR_PORT` | Published host port; defaults to `9100`. |
| `COMPOSE_PROJECT_NAME` | Namespaces containers, networks, and volumes; defaults to `monitor`. |
| `COMPOSE_FILE` | Optional Compose file list; see network and other overrides below. |
| `APP_NETWORK` | Existing network name, used only with `compose.network.yaml`. |
| `IMAGE_TAG` | Host image tag; defaults to `latest`. |
| `MONITOR_IMAGE` | Full override for the monitor and Docker proxy image. |
| `POSTGRES_URL` | PostgreSQL connection URLs; empty disables collection. |
| `MYSQL_URL` | MySQL or MariaDB connection URLs; empty disables collection. |
| `MONGODB_URL` | MongoDB connection URLs; empty disables collection. |
| `REDIS_URL` | Redis connection URLs; empty disables collection. |
| `MEMCACHED_URL` | Memcached addresses; empty disables collection. |
| `NGINX_URL` | Nginx `stub_status` URLs; empty disables collection. |
| `CADDY_URL` | Caddy admin API URLs; empty disables collection. |
| `TRAEFIK_URL` | Traefik API URLs; empty disables collection. |
| `HAPROXY_URL` | HAProxy stats page URLs; empty disables collection. |
| `APACHE_URL` | Apache `mod_status` URLs; empty disables collection. |
| `RABBITMQ_URL` | RabbitMQ management API URLs; empty disables collection. |
| `CHECKS` | HTTP, HTTPS, or TCP endpoints to check; empty disables checks. |
| `SYSTEMD_UNITS` | Units that must stay active, used with `compose.systemd.yaml`. |
| `HOST_DBUS_SOCKET_PATH` | Host system D-Bus socket for `compose.systemd.yaml` and `compose.upkeep.yaml`; defaults to `/run/dbus/system_bus_socket`. |
| `MONITOR_REBOOT_ENABLED` | Allow confirmed host reboots; defaults to `false`. Requires Linux with systemd-logind. Set by `compose.upkeep.yaml` for Docker. |
| `MONITOR_REBOOT_URL` | Internal reboot service endpoint, set by `compose.upkeep.yaml`. Native installs use the system D-Bus socket directly. |
| `MONITOR_UPDATES_ENABLED` | Allow installing package updates from the dashboard; defaults to `false`. Requires a Debian or Ubuntu host with systemd. Set by `compose.upkeep.yaml` for Docker. |
| `MONITOR_UPDATES_URL` | Internal update service endpoint, set by `compose.upkeep.yaml`. Native installs use the system D-Bus socket directly. |
| `MONITOR_SMART_ENABLED` | Run SMART collection inside the monitor process; defaults to `false`. |
| `MONITOR_SMART_INTERVAL` | Positive drive scan interval; defaults to `15m`. |
| `HOST_PROC_PATH`, `HOST_SYS_PATH`, `HOST_ROOT_PATH`, `HOST_DEV_PATH` | Host mount sources; default `/proc`, `/sys`, `/`, `/dev`. |
| `DOCKER_SOCKET_PATH` | Host socket path; defaults to `/var/run/docker.sock`. |
| `DOCKER_PROXY_USER` | Proxy UID:GID; defaults to `0:0`. Match socket permissions for rootless Docker. |
| `MONITOR_DATA_PATH` | Optional absolute host directory instead of the managed data volume. |
| `MONITOR_DOCKER_HOST` | Collector endpoint; defaults to the bundled proxy. Empty disables container metrics. |
| `MONITOR_CONTAINER_LOGS` | Set to `false` to stop the proxy serving container logs; defaults to `true`. |
| `MONITOR_QUERY_TEXT` | Set to `false` to hide running query and command text on service pages; defaults to `true`. |
| `MONITOR_PUBLIC_URL` | Address you open the dashboard at, used for links in alerts, for example `http://100.72.89.56`. |
| `TELEGRAM_BOT_TOKEN`, `TELEGRAM_CHAT_ID` | Telegram bot token and chat ID; both set turns Telegram alerts on. |
| `TELEGRAM_LEVEL` | `warning` (default) or `critical`: the lowest level sent to Telegram. |
| `TELEGRAM_TOPIC_ID` | Topic to post in, for a group with topics. |
| `TELEGRAM_QUIET_HOURS` | Warnings arrive silently in this window, such as `22:00-07:00`; critical alerts always make a sound. |
| `TZ` | Time zone for times in messages and quiet hours, such as `Africa/Nairobi`; defaults to UTC. |
| `EMAIL_FROM`, `EMAIL_TO` | Sender and comma-separated recipients; email alerts also need at least one provider below. |
| `SES_REGION` | Amazon SES region, such as `eu-west-1`; turns SES on. Falls back to `AWS_REGION`. Credentials come from `AWS_ACCESS_KEY_ID` and `AWS_SECRET_ACCESS_KEY`, an ECS or EKS container role, or an EC2 instance role. |
| `SES_CONFIGURATION_SET` | Optional SES configuration set, for event publishing or a dedicated IP pool. |
| `RESEND_API_KEY` | Resend API key. |
| `POSTMARK_SERVER_TOKEN` | Postmark server token. |
| `MAILGUN_API_KEY`, `MAILGUN_DOMAIN`, `MAILGUN_REGION` | Mailgun API key, sending domain, and `us` (default) or `eu`. |
| `SENDGRID_API_KEY` | SendGrid API key. |
| `SMTP_URL` | `smtp://user:password@host:587` (STARTTLS) or `smtps://user:password@host:465`; the last resort. |
| `EMAIL_LEVEL` | `critical` (default) or `warning`: the lowest level sent by email. |
| `ALERT_DELAY_CRITICAL`, `ALERT_DELAY_WARNING` | How long a problem must last before alerting; default `1m` and `5m`. |
| `ALERT_RESOLVE_AFTER` | How long a problem must stay clear before it counts as resolved; default `2m`. |
| `ALERT_REPEAT` | Reminder interval for critical problems still open; default `4h`, `0` disables. |
| `ALERT_GROUP_WINDOW` | Problems that start within this window share one message; default `30s`. |
| `ALERT_STARTUP_GRACE` | No alerts this soon after the monitor starts; default `2m`. |
| `HEARTBEAT_URL`, `HEARTBEAT_INTERVAL` | URL the monitor requests every interval (default `1m`) so an outside service notices if it stops. |

To join containers on an existing network, add these settings to `.env`:

```dotenv
COMPOSE_FILE=compose.yaml:compose.network.yaml
APP_NETWORK=your-existing-network
```

Then run `docker compose up -d`. The optional override joins only the monitor to that network; the Docker proxy stays isolated. Database hostnames must resolve from the monitor container. For multiple instances, choose a distinct `COMPOSE_PROJECT_NAME` and `MONITOR_PORT` for each.

Use a standard `compose.override.yml` for other changes, including additional networks, bind mounts, devices, capabilities, or container ports. If `COMPOSE_FILE` is set, include that override explicitly in its file list. Bind-mounted data directories must be writable by the image's user (UID/GID `65532:65532`); keep `METRICS_DB` under `/data` and `SMART_FILE` under `/data` to use the supplied mounts. The metrics database directory must be writable for SQLite's WAL and shared-memory files as well as the database itself.

The application also accepts these settings for custom deployments. Defaults below describe Docker runs; native runs use `/proc`, `/sys`, and `/` on Linux, listen at `127.0.0.1:9100`, and keep metrics, legacy history, and alerts under `MONITOR_DATA_DIR`:

| Variable | Default | Purpose |
| --- | --- | --- |
| `ADDR` | `:8080` for the server; `:2375` for the proxy | HTTP listening address. |
| `HOST_PROC` | `/host/proc` | Host procfs mount. |
| `HOST_SYS` | `/host/sys` | Host sysfs mount. |
| `HOST_ROOT` | `/host/root` | Host root filesystem mount. |
| `METRICS_DB` | `/data/monitor.db` | SQLite metrics database; its parent directory must exist and be writable. |
| `HISTORY_FILE` | `/data/history.json` | Legacy host history, imported once into SQLite and left untouched for rollback. |
| `SMART_FILE` | `/data/smart.json` when enabled | Integrated SMART report; native runs use `MONITOR_DATA_DIR`. An explicitly supplied report can also be read with scanning disabled. |
| `DOCKER_HOST` | Unset | Docker HTTP endpoint; Compose sets `http://docker-proxy:2375`. |
| `DOCKER_SOCKET` | `/var/run/docker.sock` | Socket used by the proxy command. |
| `CONTAINER_LOGS` | `true` | Whether the proxy serves container logs. |
| `SYSTEMD_SOCKET` | `/run/dbus/system_bus_socket` | System D-Bus socket for proxy unit reads and explicitly enabled reboot control. |
| `SYSTEMD_URL` | Unset | Unit list endpoint; `compose.systemd.yaml` sets `http://docker-proxy:2375/systemd/units`. |

`DOCKER_HOST` accepts HTTP or `tcp://` endpoints; direct Unix socket URLs are unsupported by the collector. In Compose, set `MONITOR_DOCKER_HOST` to configure the collector without changing the Docker CLI's own `DOCKER_HOST`. `HOST_*_PATH` variables select mount sources; `HOST_PROC`, `HOST_SYS`, and `HOST_ROOT` select the matching container mount locations.

## Optional collectors

Every service variable takes one or more space-separated URLs, and each becomes its own card. Cards are labelled with the host and port; prefix a URL with `name=` to choose the label:

```dotenv
MYSQL_URL="main=mysql://monitor:PASSWORD@db:3306 replica=mysql://monitor:PASSWORD@db-replica:3306"
```

URL-encode special characters in credentials. A service that stops answering turns its card red and adds a critical finding to the summary.

### Services on the host

Services in other containers are reached by container name once the monitor shares their network (see [Configuration](#configuration)). Services installed directly on the host are reached through `host.docker.internal`, which Compose maps to the host:

```dotenv
MYSQL_URL=mysql://monitor:PASSWORD@host.docker.internal:3306
```

The service must listen on an address containers can reach, not only `127.0.0.1`: for example `bind-address = 0.0.0.0` with a firewall that blocks outside access, or the Docker bridge address (usually `172.17.0.1`). Host firewalls such as UFW may also need to allow traffic from Docker's subnets.

### PostgreSQL

Create a dedicated monitoring login using a database administrator connection:

```sql
CREATE ROLE monitor LOGIN PASSWORD 'replace-with-a-unique-password';
GRANT CONNECT ON DATABASE postgres TO monitor;
GRANT pg_monitor TO monitor;
```

The PostgreSQL [`pg_monitor` role](https://www.postgresql.org/docs/current/predefined-roles.html) provides access to monitoring statistics. Set `POSTGRES_URL` with that login, for example `postgres://monitor:PASSWORD@postgres:5432/postgres?sslmode=disable`. Configure TLS for connections outside a trusted private network.

The card shows availability, connections, active queries, longest query duration, transactions per second, cache hit ratio, and the five largest databases.

### MySQL and MariaDB

Create a monitoring login:

```sql
CREATE USER 'monitor'@'%' IDENTIFIED BY 'replace-with-a-unique-password';
GRANT PROCESS, REPLICATION CLIENT ON *.* TO 'monitor'@'%';
```

`PROCESS` shows other sessions' queries and `REPLICATION CLIENT` shows replica status. Database sizes cover only schemas the login can see; grant `SHOW VIEW` or `SELECT` on a schema to include it. Set `MYSQL_URL`, for example `mysql://monitor:PASSWORD@mysql:3306`; `mariadb://` works too. Add `?tls=true`, `?tls=skip-verify`, or `?tls=preferred` for TLS.

The card names the server MySQL or MariaDB and shows connections, running queries, longest query duration, queries per second, slow queries, InnoDB buffer pool hit ratio, the five largest databases, and replication status on replicas. A stopped replication thread is critical; lag over 5 minutes is a warning.

### MongoDB

Create a monitoring user in the `admin` database:

```js
db.getSiblingDB("admin").createUser({ user: "monitor", pwd: "replace-with-a-unique-password", roles: ["clusterMonitor"] })
```

Set `MONGODB_URL` to a standard connection string, for example `mongodb://monitor:PASSWORD@mongo:27017/?authSource=admin`; `mongodb+srv://` is supported. To read one replica set member rather than the primary, add `directConnection=true`.

The card shows connections, operations per second, resident memory, the five largest databases, and replica set role. On replica sets it also warns about unreachable members and secondaries more than 5 minutes behind.

### Redis

Set `REDIS_URL`, for example `redis://monitor:PASSWORD@redis:6379`. The account needs permission to run [`INFO`](https://redis.io/docs/latest/commands/info/); password-only authentication also works with `redis://:PASSWORD@redis:6379`.

The card shows clients, memory, operations per second, cache hit ratio, evictions, and total keys across databases. The collector uses plain TCP; `rediss://` does not enable TLS, and URL database paths do not select a database. Use a trusted private connection.

### Memcached

Set `MEMCACHED_URL` to an address such as `memcached:11211`. The card shows connections, memory, commands per second, hit ratio, items, and evictions. Memcached has no authentication on its text protocol; keep it on a private network.

### Nginx

Expose `stub_status` on a location only the monitor can reach:

```nginx
location = /stub_status {
    stub_status;
    allow 172.16.0.0/12;
    deny all;
}
```

Set `NGINX_URL` to that page, for example `http://nginx/stub_status`. The card shows requests per second and connections by state. Connections dropped because `worker_connections` ran out raise a warning.

### Caddy

Expose the admin API to the monitor and turn on metrics in the Caddyfile's global options:

```caddyfile
{
	admin 0.0.0.0:2019
	metrics
}
```

Set `CADDY_URL`, for example `http://caddy:2019`. The admin API can change Caddy's configuration, so never publish port 2019: keep it on a private Docker network shared with the monitor, or bind it to an address only the monitor can reach. For Caddy installed on the host, bind the admin API to an address containers can reach, such as the Docker bridge address, and point `CADDY_URL` at `host.docker.internal`; if Caddy answers `403` because of the Host header, add that address to the admin `origins` option.

The card shows reverse-proxy upstreams and their health, requests per second, requests in flight, the share of server errors, average response time, and whether the latest config loaded. Without `metrics`, upstream health still works and the request figures stay empty. An unhealthy upstream is a warning, and all of them unhealthy is critical. The page lists every upstream, each server's listen addresses, hosts, handlers, and upstreams, and response counts by status.

### Traefik

Enable the API and Prometheus metrics in Traefik's static configuration, for example with `--api.insecure=true --metrics.prometheus=true`. Both are served on Traefik's internal `traefik` entry point, port 8080 by default; never publish it. Set `TRAEFIK_URL`, for example `http://traefik:8080`.

The card shows routers, services, backend servers that are up or down, requests per second, server errors, and open connections. A down server or a router with errors, such as one pointing at a missing service, raises a finding. The page lists every service with each server's status and every router with its rule, entry points, TLS, and errors.

### HAProxy

Add a stats frontend:

```haproxy
frontend stats
  bind :8404
  stats enable
  stats uri /stats
  stats auth monitor:replace-with-a-unique-password
```

Set `HAPROXY_URL` to the stats page, for example `http://monitor:PASSWORD@haproxy:8404/stats`; the monitor reads its CSV form. The card shows sessions, requests per second, servers up and down, and server errors. A backend that is down is critical; a server that is down is a warning. The page lists every backend and server with status, health check, sessions, totals, and when it last changed.

### Apache

Enable `mod_status` and allow the monitor to read it:

```apache
ExtendedStatus On
<Location /server-status>
  SetHandler server-status
  Require ip 172.16.0.0/12
</Location>
```

Set `APACHE_URL`, for example `http://apache/server-status`; the monitor reads its `?auto` form. The card shows requests per second, busy and idle workers, traffic, and connections, and warns when no idle workers are left. The page breaks workers down by state and lists the server's own figures.

### RabbitMQ

Enable the management plugin and create a user with the `monitoring` tag:

```sh
rabbitmqctl add_user monitor 'replace-with-a-unique-password'
rabbitmqctl set_user_tags monitor monitoring
```

Set `RABBITMQ_URL` to the management API, for example `http://monitor:PASSWORD@rabbitmq:15672`. The card shows queued, ready, and unacknowledged messages, publish and delivery rates, connections, queues, consumers, and each node. A stopped node, or a memory or disk alarm that blocks publishers, is critical.

### Endpoint checks

`CHECKS` covers anything without its own collector. Use `tcp://` to confirm a port accepts connections and `http://` or `https://` to confirm a URL answers below HTTP 400:

```dotenv
CHECKS="api=https://api.example.com/health elastic=http://elasticsearch:9200 smtp=tcp://mail:25"
```

Checks run every 15 seconds and show response time. Redirects count as up and are not followed. HTTPS checks warn 21 days before the certificate expires and turn critical at 7 days.

### Systemd units

Add the systemd override to `.env` and run `docker compose up -d`:

```dotenv
COMPOSE_FILE=compose.yaml:compose.systemd.yaml
SYSTEMD_UNITS="nginx mariadb ssh"
```

The override mounts the host's system D-Bus socket read-only into the Docker proxy, which answers the monitor's unit list request. The card counts running services and lists failed units. Every failed unit is critical, as is any unit in `SYSTEMD_UNITS` that is not active; names without a suffix mean `.service`. Combine overrides with colons, for example `compose.yaml:compose.network.yaml:compose.systemd.yaml`.

The proxy reads units because D-Bus rejects connections from users unknown to the host, such as the monitor's UID `65532`. Hosts without systemd and D-Bus cannot use this override.

### Drive health and host upkeep

The single Host image includes `smartctl`. SMART scanning is disabled by default. In `deploy/.env`, enable it and select the hardware permissions override:

```dotenv
MONITOR_SMART_ENABLED=true
MONITOR_SMART_INTERVAL=15m
COMPOSE_FILE=compose.yaml:compose.smart.yaml
```

Run `docker compose up -d --remove-orphans` from `deploy/`. The monitor process scans immediately and then at the configured interval; it writes `/data/smart.json`, which the dashboard reads once a minute. There is no separate SMART service or image. Existing database, HTTP, container and other optional collectors remain configured through their existing environment variables.

Physical drives must be visible to the container. `compose.smart.yaml` exposes the host device directory read-only, permits SATA/SCSI and NVMe block-device reads, and runs the monitor as root with `SYS_RAWIO` for disk commands and `DAC_OVERRIDE` for its existing data files. NVMe health logs can additionally require `SYS_ADMIN` and an explicit mapping for the controller character device, such as `/dev/nvme0`; add those in your hardware-specific Compose override. Cloud VMs and Docker Desktop may expose no physical drives.

Setting `MONITOR_SMART_ENABLED=false` stops integrated scanning. Docker device permissions are configured separately by the selected Compose files. Before removing the root-user hardware override, ensure files in the data volume are writable by UID/GID `65532:65532`, the default image user. Remove the old `COMPOSE_PROFILES=smart`, `MONITOR_SMART_IMAGE`, and `MONITOR_SMART_PATH` settings when migrating. `SMART_INTERVAL` remains a fallback for native or direct Docker runs; prefer `MONITOR_SMART_INTERVAL`.

The standalone `smart` command remains available in the same image for diagnostics or existing report-producing integrations. `SMART_FILE` overrides the output file. Native SMART scanning requires `smartctl` on `PATH`; invalid enabled settings or a missing tool refuse startup.

Host upkeep checks reboot flags and package update timestamps every minute. Update counts are checked every 30 minutes using the host's dpkg database and APT `*_Packages` (including `.gz`) lists, cached while those files are unchanged, and note when the local package index is stale. Missing data appears as unknown. The monitor refreshes indexes and installs updates only when an operator asks; see [Installing updates](#installing-updates).

### Rebooting the host

The Upkeep card offers **Reboot host** on demand. When updates require a reboot, the health summary also offers the action. Each reboot requires typing the exact hostname into a confirmation dialog. Reboots are always initiated by an operator; detecting a reboot requirement never restarts the host automatically.

For Docker, select the upkeep override in `deploy/.env`; it enables both reboots and [installing updates](#installing-updates):

```dotenv
COMPOSE_FILE=compose.yaml:compose.upkeep.yaml
```

Run `docker compose up -d` from `deploy/`. Combine this override with other overrides using colons. This requires a Linux host running systemd-logind and a proxy user permitted to schedule reboots (the default root proxy user). Keep the proxy on its private network. Without `MONITOR_PASSWORD`, anyone who can reach the dashboard can reboot the host, so keep it on loopback, a private network, or behind authentication. The D-Bus socket mount enables host control even though the mount is read-only; the monitor container itself retains its existing user and capabilities.

For a native Linux installation, set `MONITOR_REBOOT_ENABLED=true` and run the monitor under a user authorized by the host to reboot without an interactive prompt. `SYSTEMD_SOCKET` can override `/run/dbus/system_bus_socket`. macOS and hosts without systemd-logind show reboot as unavailable.

The action asks systemd-logind to schedule a normal reboot five seconds later, letting the response reach the browser before services stop. All workloads on the host are interrupted. Existing scheduled shutdowns are preserved and block another request. The dashboard waits for the host to return and verifies the changed Linux boot ID before reporting completion. If the request fails or its response is lost, check the displayed status before retrying. Ensure Docker and the monitor start at boot; the Compose restart policy restores the dashboard when Docker starts.

The API uses the dashboard's HTTP Basic authentication when `MONITOR_PASSWORD` is set. `GET /api/host/reboot` returns availability (`available`, `reason`), the current `bootId`, and any `scheduledAction` and `scheduledAt` (Unix milliseconds). Disabled configurations return `200` with `available: false`. A backend failure returns `502` with a JSON `error`.

`POST /api/host/reboot` requires `Content-Type: application/json`, `X-Monitor: 1`, and `{"hostname":"the-exact-monitored-hostname"}`. Browser requests must be same-origin. An accepted request returns `202` with the scheduled action and time; this confirms scheduling, not completion. Missing authentication, when a password is set, returns `401`; cross-site or disabled actions return `403`, invalid confirmation returns `400`, and an existing scheduled shutdown returns `409`. No reboot request bypasses the host's reboot permission checks. The private proxy exposes the corresponding `/host/reboot` route only for host reboot control; other Docker write routes remain forbidden.

### Installing updates

The Upkeep card offers **Install updates**, and the health summary offers it while security updates are waiting. After confirmation, the monitor asks systemd to start a transient `monitor-host-updates.service` unit on the host that runs `apt-get update` and then `apt-get upgrade --with-new-pkgs` without prompts, keeping existing configuration files when a package ships a new one. New packages a release depends on, such as a new kernel, are installed; nothing is removed. The run waits up to 10 minutes for another apt process, such as unattended-upgrades, to release its lock.

The unit belongs to systemd rather than the monitor, so installation continues if an upgrade restarts Docker, the monitor, or Tailscale. Upgrading Docker restarts every container. Output goes to `/var/log/monitor-host-updates.log`, which the dashboard shows live along with the result; update counts refresh as soon as the run finishes. When updates need a reboot, the reboot action becomes available as usual; installing updates never reboots the host. Only one run can be active at a time.

The setup matches reboots: `compose.upkeep.yaml` for Docker, or `MONITOR_UPDATES_ENABLED=true` for a native Linux installation running as a user allowed to manage systemd units. Without `MONITOR_PASSWORD`, anyone who can reach the dashboard can install updates.

`GET /api/host/updates` returns `available`, `reason`, `running`, and from the latest run `startedAt`, `finishedAt` (Unix seconds), `exitStatus`, and up to 200 lines of `output`. `POST /api/host/updates` has the same request requirements and error codes as `POST /api/host/reboot`, returns `202` with `running: true` once the unit starts, and returns `409` while a run is active. The private proxy exposes the matching `/host/updates` route.

## Alerts

The monitor turns its findings into alerts. A finding becomes an incident when it first appears and alerts only if it lasts: a minute for critical problems and five for warnings, so a container restart or one slow poll stays quiet. Problems that start within 30 seconds of each other share one message. When a problem has been clear for two minutes, the monitor sends a resolution with how long it lasted. A warning that turns critical sends one update, and critical problems that stay open send a reminder every four hours. Incidents, mutes, and 30 days of history survive restarts, so a restart neither repeats an alert nor forgets one.

Open **Alerts** from the bell in the top bar, or at `#/alerts`, to send a test message to each channel, mute an open problem for an hour, a day, or until it is fixed, pause everything for maintenance, and see history and every message sent. A channel that keeps failing to deliver becomes a finding of its own.

### Telegram

1. Message [@BotFather](https://t.me/BotFather), send `/newbot`, and copy the token.
2. Start a chat with the bot, or add it to a group, and send it any message.
3. Open `https://api.telegram.org/bot<token>/getUpdates` and copy `chat.id`; group IDs start with `-`.

```dotenv
TELEGRAM_BOT_TOKEN=123456789:AAH...
TELEGRAM_CHAT_ID=-1001234567890
MONITOR_PUBLIC_URL=http://100.72.89.56
```

Reminders, escalations, and recoveries are posted as replies to the original alert, and when a problem clears, its earlier messages are edited to show it resolved, so the chat shows at a glance what is still broken. Recoveries arrive silently. Critical alerts are pinned until they clear; in a group, make the bot an admin with only the Pin messages right. If Telegram upgrades the group to a supergroup, its ID changes; the monitor follows the new ID and the Alerts page shows the value to put in `TELEGRAM_CHAT_ID`.

### Email

Email goes over HTTPS by default, so it works on servers whose provider blocks the mail ports. Configure one or more providers; the monitor uses the first one set, in this order, and falls back to the next if it fails: Amazon SES, Resend, Postmark, Mailgun, SendGrid, then SMTP. The Alerts page shows the order and notes when a message needed a fallback. Messages are HTML, styled like the dashboard and readable in dark mode, with a plain-text copy for clients that block HTML.

For Amazon SES, verify the sender address or domain in the region you choose, and leave the SES sandbox to mail recipients you haven't verified. Give the monitor an IAM identity allowed only to send:

```json
{
  "Version": "2012-10-17",
  "Statement": [{ "Effect": "Allow", "Action": "ses:SendEmail", "Resource": "*" }]
}
```

```dotenv
SES_REGION=eu-west-1
AWS_ACCESS_KEY_ID=AKIA...
AWS_SECRET_ACCESS_KEY=...
EMAIL_FROM=monitor@example.com
EMAIL_TO=ops@example.com,you@example.com
```

On EC2, attach the policy to the instance role and leave the access keys out. A container reaches the instance role only if the instance metadata hop limit is at least 2: `aws ec2 modify-instance-metadata-options --instance-id i-... --http-put-response-hop-limit 2`.

For an email API, set its key instead, such as `RESEND_API_KEY=re_...`, with the sender's domain verified in that service. To fall back to SMTP, add `SMTP_URL=smtp://username:password@smtp.example.com:587`; the connection must use STARTTLS or TLS, and for a trusted relay on a private network, add `?tls=none`.

By default Telegram receives warnings and critical problems and email receives critical problems only; change that with `TELEGRAM_LEVEL` and `EMAIL_LEVEL`.

### Heartbeat

Alerts come from the server they describe, so they stop if the server loses power or its network. Create a check at [healthchecks.io](https://healthchecks.io), an Uptime Kuma push monitor, or a similar service, and set `HEARTBEAT_URL` to its ping URL. The monitor requests it every minute, and that service notifies you when the pings stop.

## Service pages

Select a service card's title, a check, a finding, or a search result to open its page at `#/services/<kind>/<name>`, where kind is `postgres`, `mysql`, `mongo`, `redis`, `memcached`, `nginx`, `caddy`, `traefik`, `haproxy`, `apache`, `rabbitmq`, `check`, or `systemd`. Its status, availability over the chosen range, and related findings stay at the top. Service cards show active findings even when the service is reachable. Findings include troubleshooting steps; failed systemd units include commands to inspect their status and journal on the monitored host. The monitor reports the state it can observe and does not collect systemd journal output or run repairs. Connection failures distinguish refused connections, DNS failures, missing files or sockets, timeouts, login rejection, and certificate validation errors.

History is recorded for every service, retained in SQLite for up to 24 hours across monitor restarts, and drawn on the shared time cursor. Detail is fetched only while a page is open, every 5 seconds, so watched servers see no extra queries otherwise.

| Service | Activity tab | Details tab |
| --- | --- | --- |
| PostgreSQL | Client sessions with state, wait event, duration, and query; sessions waiting on another's lock are marked with the blocking PID | Databases with size, cache hits, deadlocks, and temporary files; replicas and replay lag; key settings |
| MySQL, MariaDB | Process list with command, time, state, and query | Schemas with data and index size; replication status; counters such as temporary tables on disk and row lock waits; key variables |
| MongoDB | Operations in progress with namespace, client, duration, and command | Databases with storage, documents, and indexes; replica set members with state and lag; server facts |
| Redis | Slow log and connected clients | Keys per database; memory, persistence, client, stats, and replication facts |
| RabbitMQ | Queues with messages, consumers, and rates; queues holding messages without consumers are marked | Each node's memory, disk, file handles, and processes |
| Memcached | — | Every statistic the server reports |
| Nginx | — | — |
| Caddy | Upstreams with health, active requests, and failures | Sites with listen addresses, hosts, handlers, and upstreams; responses by status; requests by server |
| Traefik | Services with each server's status; routers with rule, entry points, TLS, and errors | Entry points and providers |
| HAProxy | Backends and servers with status, checks, sessions, and server errors | Frontends |
| Apache | — | Workers by state; server figures |
| Checks | Each change between passing and failing, with the error | — |
| systemd | Every loaded unit, failed first, with watched units marked | — |

Running query and command text can contain customer data or secrets. Set `MONITOR_QUERY_TEXT=false` to keep it off the dashboard; the pages then show everything else. The PostgreSQL `pg_monitor` role, MySQL `PROCESS` privilege, and MongoDB `clusterMonitor` role described above are enough for every tab; Redis needs permission for `SLOWLOG` and `CLIENT LIST` to fill the Activity tab.

## Container pages

Select a container in the dashboard, search for it, or select a finding about one to open its page at `#/containers/<name>`; the address is shareable and survives a recreated container with the same name. Its status stays at the top, and four tabs hold the rest, each with its own address such as `#/containers/<name>/logs`:

- **Overview:** live CPU, memory, disk, and network charts on the shared time cursor, key facts and published ports, resource limits with the memory makeup, and health-check results with their output. Container metrics are sampled every 5 seconds, retained in SQLite for up to 24 hours across monitor restarts, and associated with the container name.
- **Logs:** refreshed every 2 seconds at full window height, with a text filter and views of all lines, lines that mention errors, failures, or timeouts, or standard error only. The tab counts problem lines. Scrolling up pauses following; select **Paused** to jump back to the newest line. The page keeps the latest 5,000 lines.
- **Processes:** running processes with memory use, filterable by command, user, or PID; CPU and start-time columns appear where the Docker engine supports `ps aux`.
- **Configuration:** command and working directory, security settings, networks, mounts, environment variable names, labels, and the other containers in its Compose project, with a filter across all of them. The tab counts risky security settings.

Network figures come from each container's own network namespace; containers using the host network show none. Environment variable values never reach the dashboard: the proxy removes them before answering. Logs can contain secrets; set `MONITOR_CONTAINER_LOGS=false` to turn them off at the proxy.

## Access and security

Keep the default loopback binding and use an SSH tunnel, or publish through an HTTPS reverse proxy with authentication. Preserve streaming responses on `/api/stream`; disable proxy buffering and allow long-lived connections.

The server runs as a non-root user with a read-only root filesystem and read-only host mounts. Treat it as trusted host software: it can read host information allowed by filesystem permissions. A separate root proxy receives the Docker socket on an internal network and permits only GET requests that list containers, inspect one with its environment values removed, list its processes, or read its logs unless `MONITOR_CONTAINER_LOGS=false`. With `compose.systemd.yaml` it also receives the system D-Bus socket and answers a GET request for the unit list. The optional `compose.upkeep.yaml` mounts that socket and explicitly enables GET/POST host reboot and update control; with it the proxy can reboot the host and run apt as root through systemd. It does not enable Docker writes. Keep that proxy private.

## Updates and troubleshooting

Run these commands from `deploy/` after changing `.env` or selecting a release:

```sh
docker compose pull
docker compose up -d
docker compose logs --tail=100 monitor docker-proxy
```

The Host image is `ghcr.io/thekiharani/monitor`; CI publishes it for both amd64 and arm64. The separate `monitor-smart` image is no longer built. `latest` and `main-latest` follow main; `1.0.N`, `main-1.0.N`, and `main-<7-character-sha>` identify builds. Pin `IMAGE_TAG` to a published build for repeatable deployments; select an earlier build and repeat the commands to roll back.

`docker compose down` stops the stack while preserving its named volumes. Removing the `data` volume deletes saved metrics and alerts. Every chart range restores from SQLite after a restart, including the short ranges. Existing host minute history is imported automatically on the first start with SQLite; keep the same `data` volume when upgrading. The monitor refuses to start if its database cannot be opened or restored, rather than silently running without persistence.

Retention is deliberately bounded: 30 minutes of detailed samples and 24 hours of minute summaries. Lifetime raw history is not collected. Back up a live metrics database with SQLite's backup API or CLI `.backup` command; copying only `monitor.db` while the monitor is running can omit committed data still in its WAL.

- **No service card:** check the variable is set and the URLs are space-separated. Connection failures appear in the card; check credentials, permissions, and network reachability.
- **Host service unreachable:** use `host.docker.internal` and make the service listen beyond `127.0.0.1`; see [Services on the host](#services-on-the-host).
- **Systemd card unreachable:** check the override is in `COMPOSE_FILE` and the D-Bus socket exists at `HOST_DBUS_SOCKET_PATH`.
- **Zero container resource values:** check host cgroups v2 visibility and Docker cgroup paths. Rootless Docker or custom layouts may need mount changes.
- **No drive data:** check `docker compose logs monitor`, `MONITOR_SMART_ENABLED`, hardware visibility, and monitor device permissions.
- **Dashboard stays at “Connecting”:** check server logs and reverse-proxy streaming settings.
- **No temperature or update count:** those values depend on available host sensors and package metadata.

## HTTP API

These read endpoints use GET and share dashboard authentication, except `/healthz`:

| Endpoint | Response |
| --- | --- |
| `/healthz` | Public HTTP liveness probe returning `ok`; independent of monitored host health. |
| `/api/host` | Host identity, OS, kernel, CPU, and application version as JSON. |
| `/api/host/reboot` | Host reboot availability, current boot ID, and any scheduled shutdown. |
| `/api/host/updates` | Update installation availability and the latest run's state, result, and output. |
| `/api/history?range=1h` | Host history as JSON, downsampled to at most 240 points. |
| `/api/stream` | Server-sent events containing live JSON snapshots. |
| `/api/services/<kind>/<name>` | One service's live detail for its Activity and Details tabs. |
| `/api/alerts` | Channels, heartbeat, open incidents, mutes, history, and messages sent. |
| `/api/services/<kind>/<name>/history?range=1h` | One service's metric history, downsampled to at most 240 points. |
| `/api/containers/<name>` | One container's configuration, limits, health checks, and processes. |
| `/api/containers/<name>/history?range=1h` | One container's usage history, downsampled to at most 240 points. |
| `/api/containers/<name>/logs?since=<id>` | Up to 500 recent log lines, or those after the given line `id`. |

History ranges: `5m`, `15m`, `30m`, `1h`, `3h`, `6h`, `12h`, `24h`; default `5m`.

`POST /api/host/reboot` schedules a confirmed host reboot; see [Rebooting the host](#rebooting-the-host) for its contract and required setup. `POST /api/host/updates` starts a confirmed update run; see [Installing updates](#installing-updates).

```sh
curl -u monitor http://127.0.0.1:9100/api/host
curl -N -u monitor http://127.0.0.1:9100/api/stream
```

These commands prompt for the configured password.

## Development and contributions

To build and run this checkout with Docker Compose, from the repository root:

```sh
docker compose -f compose.local.yaml up --build -d --wait
```

Open [http://127.0.0.1:9100](http://127.0.0.1:9100). This local stack uses its own `monitor-local` project and persistent data volume, without loading `deploy/.env`. Authentication is disabled by default on the loopback-only port; optionally set `MONITOR_PASSWORD` when starting it. Set `MONITOR_PORT` to use a different port, or `DOCKER_SOCKET_PATH` if your Docker daemon uses another socket path.

On macOS or Windows, Docker runs Linux containers in a VM: host metrics describe that Linux environment rather than the native operating system. To monitor the Mac itself, use the native quick start above. Host paths must be accessible to your Docker runtime. Use the Linux deployment above for full host monitoring, systemd, and physical drive health.

```sh
docker compose -f compose.local.yaml logs -f
docker compose -f compose.local.yaml down
```

Stopping the local stack preserves its metrics; add `--volumes` to `down` to delete them.

Use Go 1.27.2 or newer. The interface is embedded at build time; no frontend build is required. Image builds run `go run ./cmd/webbuild web` first, which minifies the HTML, CSS, and JavaScript and writes gzip and Brotli copies beside them; the server sends the smallest encoding each browser accepts, with an ETag so unchanged files are revalidated rather than downloaded again. Local builds without that step serve the readable files, compressed with gzip on the fly.

```sh
go test -race ./...
go vet ./...
go build -trimpath -o monitor ./cmd/host
```

For a native run on macOS or Linux:

```sh
./monitor
```

Open [http://127.0.0.1:9100](http://127.0.0.1:9100). Optional collectors stay disabled until configured. Binary commands are `serve` (default), `healthcheck` (liveness), `docker-proxy`, and `smart` (requires `smartctl` on `PATH`).

The binary's entry point is `cmd/host`, and the image build's minifier is `cmd/webbuild`. Everything else is one package in `internal/host`: Linux host collection in `system.go`, macOS collection in `collector_darwin.go`, platform defaults in `runtime.go`, and other collection in `containers.go`, `services.go`, and `health.go`; alerting in `alerts.go`; history in `history.go` and SQLite persistence in `metricstore.go`; HTTP and streaming in `server.go`; and tests alongside those files. The interface lives in `internal/host/web/`, which `internal/host/web/web.go` embeds into the binary. Message templates, such as the alert email in `email.html`, live in `internal/host/templates/`, embedded the same way by `internal/host/templates/templates.go`.

Contributions go through pull requests to main with owner review and passing CI. External contributors' workflow runs require approval. Report bugs and feature requests in [Issues](https://github.com/thekiharani/monitor/issues).

CI runs for PRs targeting main and pushes to main. Go changes run race tests and vet on Linux and macOS; macOS also builds the native binary. It builds images only when runtime Go files, modules, embedded web assets or templates, the Dockerfile, Docker ignore rules, or the build workflow change. Test-only changes run Go checks; deployment-only changes validate Compose; docs-only changes pass the required checks without building. Main compares against its last successful run so unpublished changes are included.

Only relevant main pushes reserve a version and publish images. Each image builds in parallel on native `ubuntu-26.04` (amd64) and `ubuntu-26.04-arm` runners, then their digests are merged into a multi-platform image.

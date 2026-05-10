<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Project Sentinel Wiki</h1>
<blockquote>
<p><strong>Repository:</strong> <a href="https://github.com/DaniSam-STU/project-sentinel">DaniSam-STU/project-sentinel</a></p>
</blockquote>
<h2>Table of Contents</h2>
<ol>
<li><a href="https://claude.ai/chat/a862f359-8d4d-4dae-94d2-a917b3ff8ffa#1-project-overview">Project Overview</a></li>
<li><a href="https://claude.ai/chat/a862f359-8d4d-4dae-94d2-a917b3ff8ffa#2-architecture">Architecture</a></li>
<li><a href="https://claude.ai/chat/a862f359-8d4d-4dae-94d2-a917b3ff8ffa#3-repository-structure">Repository Structure</a></li>
<li><a href="https://claude.ai/chat/a862f359-8d4d-4dae-94d2-a917b3ff8ffa#4-database-schema">Database Schema</a></li>
<li><a href="https://claude.ai/chat/a862f359-8d4d-4dae-94d2-a917b3ff8ffa#5-core-api">Core API</a></li>
<li><a href="https://claude.ai/chat/a862f359-8d4d-4dae-94d2-a917b3ff8ffa#6-sensors">Sensors</a>
<ul>
<li><a href="https://claude.ai/chat/a862f359-8d4d-4dae-94d2-a917b3ff8ffa#ssh-honeypot-sensorsssh">SSH Honeypot</a></li>
<li><a href="https://claude.ai/chat/a862f359-8d4d-4dae-94d2-a917b3ff8ffa#http-honeypot-sensorshttp">HTTP Honeypot</a></li>
</ul>
</li>
<li><a href="https://claude.ai/chat/a862f359-8d4d-4dae-94d2-a917b3ff8ffa#7-alerting--monitoring-grafana">Alerting &amp; Monitoring (Grafana)</a></li>
<li><a href="https://claude.ai/chat/a862f359-8d4d-4dae-94d2-a917b3ff8ffa#8-configuration--environment-variables">Configuration &amp; Environment Variables</a></li>
<li><a href="https://claude.ai/chat/a862f359-8d4d-4dae-94d2-a917b3ff8ffa#9-api-reference">API Reference</a></li>
<li><a href="https://claude.ai/chat/a862f359-8d4d-4dae-94d2-a917b3ff8ffa#10-notification-system">Notification System</a></li>
<li><a href="https://claude.ai/chat/a862f359-8d4d-4dae-94d2-a917b3ff8ffa#11-ip-blocking-logic">IP Blocking Logic</a></li>
<li><a href="https://claude.ai/chat/a862f359-8d4d-4dae-94d2-a917b3ff8ffa#12-setup--deployment">Setup &amp; Deployment</a></li>
</ol>
<hr>
<h2>1. Project Overview</h2>
<p><strong>Project Sentinel</strong> is a distributed honeypot and security-event ingestion platform. It deploys decoy services (SSH, HTTP) that attract real-world attackers, captures their credentials and behaviour, stores the events in a PostgreSQL/TimescaleDB database, and pushes real-time alerts to registered users via <strong>email</strong> and <strong>Telegram</strong>.</p>
<p><strong>Key capabilities:</strong></p>
<ul>
<li>Low-interaction honeypots for SSH and HTTP</li>
<li>Centralized REST API for event ingestion (<code>core-api</code>)</li>
<li>GeoIP lookup per attacker IP</li>
<li>Per-IP rate-limiting and automatic blocking at the sensor level</li>
<li>Grafana dashboards with provisioned alerting rules</li>
<li>Email (Gmail SMTP) and Telegram bot notifications</li>
</ul>
<hr>
<h2>2. Architecture</h2>
<pre><code>┌─────────────────────────────────────────────────────────┐
│                      Internet                            │
└──────────────┬──────────────────────────┬───────────────┘
               │                          │
       Port 2222 (SSH)             Port 8080 (HTTP)
               │                          │
  ┌────────────▼────────┐    ┌────────────▼────────┐
  │  SSH Honeypot       │    │  HTTP Honeypot       │
  │  sensors/ssh/       │    │  sensors/http/       │
  │  (Python/Paramiko)  │    │  (Python/Flask)      │
  └────────────┬────────┘    └────────────┬────────┘
               │                          │
               │  POST /api/v1/ingest     │
               └──────────┬───────────────┘
                          │
               ┌──────────▼──────────┐
               │   Core API          │
               │   core-api/         │
               │   (Go / Gin)        │
               │   :8000             │
               └──────────┬──────────┘
                          │
            ┌─────────────┼──────────────┐
            │             │              │
   ┌────────▼───┐  ┌──────▼──────┐  ┌───▼────────┐
   │ PostgreSQL  │  │  Gmail SMTP │  │  Telegram   │
   │ TimescaleDB │  │  (gomail)   │  │  Bot API    │
   └────────────┘  └─────────────┘  └────────────┘
            │
   ┌────────▼──────┐
   │   Grafana     │
   │   Dashboards  │
   │   + Alerting  │
   └───────────────┘
</code></pre>
<hr>
<h2>3. Repository Structure</h2>

Path | Description
-- | --
core-api/ | Go REST API — event ingestion & notifications
core-api/main.go | Entry point, routes, handlers, email/Telegram
core-api/database/db.go | DB connection + migration (sqlx / pgx)
core-api/handlers/handlers.go | IngestLog, HealthCheck, GetLogs handlers
database-schema/ | Canonical PostgreSQL schema
database-schema/schema.sql | Table definitions and indexes
sensors/ | Honeypot sensor implementations
sensors/ssh/main.py | Paramiko-based SSH honeypot
sensors/http/main.py | Flask-based HTTP login honeypot
grafana/provisioning/ | Grafana datasource + alerting YAML
infrastructure/ | TimescaleDB init script
sentinel_dump.sql | Full DB dump (for restore / seeding)
LICENSE | MIT License
README.md | Project README


<p><strong>How it works:</strong></p>
<ol>
<li>Each IP's attempt timestamps are stored in a list</li>
<li>On each new attempt, timestamps older than <code>WINDOW_SECONDS</code> are pruned</li>
<li>If the remaining count reaches <code>MAX_ATTEMPTS</code>, the IP is added to <code>blocked_ips</code> with an unblock timestamp</li>
<li>Blocked IPs have connections / requests dropped immediately, and <code>interaction_level</code> is set to <code>"high"</code> for the triggering event before blocking</li>
<li>After <code>BLOCK_SECONDS</code> the block expires automatically on next access check</li>
</ol>
<blockquote>
<p>This blocking is in-memory only — it resets if the sensor process restarts.</p>
</blockquote>
<hr>
<h2>12. Setup &amp; Deployment</h2>
<h3>Prerequisites</h3>
<ul>
<li>Go 1.25+</li>
<li>Python 3.10+</li>
<li>PostgreSQL 14+ (with TimescaleDB extension recommended)</li>
<li>Grafana (for dashboards and alerting)</li>
</ul>
<h3>1. Database</h3>
<pre><code class="language-bash">psql -U postgres -c "CREATE DATABASE sentinel_db;"
psql -U postgres -d sentinel_db -f infrastructure/init-db.sql
psql -U postgres -d sentinel_db -f database-schema/schema.sql
</code></pre>
<p>To restore from the full dump:</p>
<pre><code class="language-bash">psql -U postgres sentinel_db &lt; sentinel_dump.sql
</code></pre>
<h3>2. Core API</h3>
<pre><code class="language-bash">cd core-api
cp .env.example .env   # fill in your secrets
go mod download
go run main.go
# Server starts on :8000
</code></pre>
<h3>3. SSH Sensor</h3>
<pre><code class="language-bash">cd sensors/ssh
pip install paramiko requests
python main.py
# Listens on 0.0.0.0:2222
</code></pre>
<h3>4. HTTP Sensor</h3>
<pre><code class="language-bash">cd sensors/http
pip install flask requests
python main.py
# Listens on 0.0.0.0:8080
</code></pre>
<h3>5. Grafana</h3>
<p>Point Grafana's provisioning directory at <code>grafana/provisioning/</code>. On startup, Grafana will automatically load the PostgreSQL datasource and all three alert rules.</p>
<p>The datasource expects the database to be reachable at <code>sentinel-db:5432</code> (Docker service name). Adjust <code>grafana/provisioning/datasources/postgres.yaml</code> if your host/port differs.</p>
<hr>
<p><em>Project Sentinel — built to watch the watchers.</em></p></body></html><!--EndFragment-->
</body>
</html># Project Sentinel Wiki

> **Repository:** [[DaniSam-STU/project-sentinel](https://github.com/DaniSam-STU/project-sentinel)](https://github.com/DaniSam-STU/project-sentinel)

## Table of Contents

1. [[Project Overview](https://claude.ai/chat/a862f359-8d4d-4dae-94d2-a917b3ff8ffa#1-project-overview)](#1-project-overview)
2. [[Architecture](https://claude.ai/chat/a862f359-8d4d-4dae-94d2-a917b3ff8ffa#2-architecture)](#2-architecture)
3. [[Repository Structure](https://claude.ai/chat/a862f359-8d4d-4dae-94d2-a917b3ff8ffa#3-repository-structure)](#3-repository-structure)
4. [[Database Schema](https://claude.ai/chat/a862f359-8d4d-4dae-94d2-a917b3ff8ffa#4-database-schema)](#4-database-schema)
5. [[Core API](https://claude.ai/chat/a862f359-8d4d-4dae-94d2-a917b3ff8ffa#5-core-api)](#5-core-api)
6. [[Sensors](https://claude.ai/chat/a862f359-8d4d-4dae-94d2-a917b3ff8ffa#6-sensors)](#6-sensors)
   - [[SSH Honeypot](https://claude.ai/chat/a862f359-8d4d-4dae-94d2-a917b3ff8ffa#ssh-honeypot-sensorsssh)](#ssh-honeypot-sensorsssh)
   - [[HTTP Honeypot](https://claude.ai/chat/a862f359-8d4d-4dae-94d2-a917b3ff8ffa#http-honeypot-sensorshttp)](#http-honeypot-sensorshttp)
7. [[Alerting & Monitoring (Grafana)](https://claude.ai/chat/a862f359-8d4d-4dae-94d2-a917b3ff8ffa#7-alerting--monitoring-grafana)](#7-alerting--monitoring-grafana)
8. [[Configuration & Environment Variables](https://claude.ai/chat/a862f359-8d4d-4dae-94d2-a917b3ff8ffa#8-configuration--environment-variables)](#8-configuration--environment-variables)
9. [[API Reference](https://claude.ai/chat/a862f359-8d4d-4dae-94d2-a917b3ff8ffa#9-api-reference)](#9-api-reference)
10. [[Notification System](https://claude.ai/chat/a862f359-8d4d-4dae-94d2-a917b3ff8ffa#10-notification-system)](#10-notification-system)
11. [[IP Blocking Logic](https://claude.ai/chat/a862f359-8d4d-4dae-94d2-a917b3ff8ffa#11-ip-blocking-logic)](#11-ip-blocking-logic)
12. [[Setup & Deployment](https://claude.ai/chat/a862f359-8d4d-4dae-94d2-a917b3ff8ffa#12-setup--deployment)](#12-setup--deployment)

---

## 1. Project Overview

**Project Sentinel** is a distributed honeypot and security-event ingestion platform. It deploys decoy services (SSH, HTTP) that attract real-world attackers, captures their credentials and behaviour, stores the events in a PostgreSQL/TimescaleDB database, and pushes real-time alerts to registered users via **email** and **Telegram**.

**Key capabilities:**

- Low-interaction honeypots for SSH and HTTP
- Centralized REST API for event ingestion (`core-api`)
- GeoIP lookup per attacker IP
- Per-IP rate-limiting and automatic blocking at the sensor level
- Grafana dashboards with provisioned alerting rules
- Email (Gmail SMTP) and Telegram bot notifications

---

## 2. Architecture

```
┌─────────────────────────────────────────────────────────┐
│                      Internet                            │
└──────────────┬──────────────────────────┬───────────────┘
               │                          │
       Port 2222 (SSH)             Port 8080 (HTTP)
               │                          │
  ┌────────────▼────────┐    ┌────────────▼────────┐
  │  SSH Honeypot       │    │  HTTP Honeypot       │
  │  sensors/ssh/       │    │  sensors/http/       │
  │  (Python/Paramiko)  │    │  (Python/Flask)      │
  └────────────┬────────┘    └────────────┬────────┘
               │                          │
               │  POST /api/v1/ingest     │
               └──────────┬───────────────┘
                          │
               ┌──────────▼──────────┐
               │   Core API          │
               │   [core-api/](https://github.com/DaniSam-STU/project-sentinel/tree/main/core-api)         │
               │   (Go / Gin)        │
               │   :8000             │
               └──────────┬──────────┘
                          │
            ┌─────────────┼──────────────┐
            │             │              │
   ┌────────▼───┐  ┌──────▼──────┐  ┌───▼────────┐
   │ PostgreSQL  │  │  Gmail SMTP │  │  Telegram   │
   │ TimescaleDB │  │  (gomail)   │  │  Bot API    │
   └────────────┘  └─────────────┘  └────────────┘
            │
   ┌────────▼──────┐
   │   Grafana     │
   │   Dashboards  │
   │   + Alerting  │
   └───────────────┘
```

---

## 3. Repository Structure

| Path | Description |
|---|---|
| [`core-api/`](https://github.com/DaniSam-STU/project-sentinel/tree/main/core-api) | Go REST API — event ingestion & notifications |
| [`[core-api/main.go](https://github.com/DaniSam-STU/project-sentinel/blob/main/core-api/main.go)`](https://github.com/DaniSam-STU/project-sentinel/blob/main/core-api/main.go) | Entry point, routes, handlers, email/Telegram |
| [`[core-api/database/db.go](https://github.com/DaniSam-STU/project-sentinel/blob/main/core-api/database/db.go)`](https://github.com/DaniSam-STU/project-sentinel/blob/main/core-api/database/db.go) | DB connection + migration (sqlx / pgx) |
| [`[core-api/handlers/handlers.go](https://github.com/DaniSam-STU/project-sentinel/blob/main/core-api/handlers/handlers.go)`](https://github.com/DaniSam-STU/project-sentinel/blob/main/core-api/handlers/handlers.go) | IngestLog, HealthCheck, GetLogs handlers |
| [`[database-schema/](https://github.com/DaniSam-STU/project-sentinel/tree/main/database-schema)`](https://github.com/DaniSam-STU/project-sentinel/tree/main/database-schema) | Canonical PostgreSQL schema |
| [`[database-schema/schema.sql](https://github.com/DaniSam-STU/project-sentinel/blob/main/database-schema/schema.sql)`](https://github.com/DaniSam-STU/project-sentinel/blob/main/database-schema/schema.sql) | Table definitions and indexes |
| [`[sensors/](https://github.com/DaniSam-STU/project-sentinel/tree/main/sensors)`](https://github.com/DaniSam-STU/project-sentinel/tree/main/sensors) | Honeypot sensor implementations |
| [`[sensors/ssh/main.py](https://github.com/DaniSam-STU/project-sentinel/blob/main/sensors/ssh/main.py)`](https://github.com/DaniSam-STU/project-sentinel/blob/main/sensors/ssh/main.py) | Paramiko-based SSH honeypot |
| [`[sensors/http/main.py](https://github.com/DaniSam-STU/project-sentinel/blob/main/sensors/http/main.py)`](https://github.com/DaniSam-STU/project-sentinel/blob/main/sensors/http/main.py) | Flask-based HTTP login honeypot |
| [`[grafana/provisioning/](https://github.com/DaniSam-STU/project-sentinel/tree/main/grafana/provisioning)`](https://github.com/DaniSam-STU/project-sentinel/tree/main/grafana/provisioning) | Grafana datasource + alerting YAML |
| [`[infrastructure/](https://github.com/DaniSam-STU/project-sentinel/tree/main/infrastructure)`](https://github.com/DaniSam-STU/project-sentinel/tree/main/infrastructure) | TimescaleDB init script |
| [`[sentinel_dump.sql](https://github.com/DaniSam-STU/project-sentinel/blob/main/sentinel_dump.sql)`](https://github.com/DaniSam-STU/project-sentinel/blob/main/sentinel_dump.sql) | Full DB dump (for restore / seeding) |
| [`[LICENSE](https://github.com/DaniSam-STU/project-sentinel/blob/main/LICENSE)`](https://github.com/DaniSam-STU/project-sentinel/blob/main/LICENSE) | MIT License |
| [`[README.md](https://github.com/DaniSam-STU/project-sentinel/blob/main/README.md)`](https://github.com/DaniSam-STU/project-sentinel/blob/main/README.md) | Project README |

**Visual tree:**

```
project-sentinel/
├── core-api/
│   ├── main.go
│   ├── database/db.go
│   ├── handlers/handlers.go
│   ├── go.mod / go.sum
│   └── .env
├── sensors/
│   ├── ssh/main.py
│   └── http/main.py + requirements.txt
├── database-schema/schema.sql
├── grafana/provisioning/
│   ├── alerting/ssh.yaml
│   ├── alerting/traffic-spike.yaml
│   ├── alerting/multiservice-attack.yaml
│   └── datasources/postgres.yaml
├── infrastructure/init-db.sql
├── sentinel_dump.sql
├── LICENSE
└── README.md
```

---

## 4. Database Schema

> Source: [`[database-schema/schema.sql](https://github.com/DaniSam-STU/project-sentinel/blob/main/database-schema/schema.sql)`](https://github.com/DaniSam-STU/project-sentinel/blob/main/database-schema/schema.sql) · [`[infrastructure/init-db.sql](https://github.com/DaniSam-STU/project-sentinel/blob/main/infrastructure/init-db.sql)`](https://github.com/DaniSam-STU/project-sentinel/blob/main/infrastructure/init-db.sql)

### `security_events` table (primary ingestion table — `main.go`)

| Column | Type | Notes |
|---|---|---|
| `event_id` | UUID | Primary key; deduplication via `ON CONFLICT DO NOTHING` |
| `timestamp` | TIMESTAMPTZ | When the attack occurred |
| `sensor_id` | TEXT | e.g. `ssh-eu-1`, `http-eu-1` |
| `sensor_location` | TEXT | e.g. `london` |
| `source_ip` | TEXT | Attacker IP |
| `attacker_country` | TEXT | Resolved via ip-api.com |
| `vector` | TEXT | `ssh` or `http` |
| `interaction_level` | TEXT | `low` or `high` (high = IP just got blocked) |
| `username_attempted` | TEXT | Credential harvested |
| `password_attempted` | TEXT | Credential harvested |
| `commands_executed` | JSONB | Array of shell commands (future use) |
| `files_dropped` | JSONB | Array of dropped file paths (future use) |

### `attack_logs` table (older schema — `db.go` / `handlers.go`)

| Column | Type | Notes |
|---|---|---|
| `id` | SERIAL | Auto-increment PK |
| `sensor_id` | TEXT | |
| `sensor_ip` | TEXT | |
| `protocol` | TEXT | `SSH`, `HTTP`, `SMB`, `Telnet` |
| `attacker_ip` | TEXT | |
| `attacker_port` | INT | |
| `timestamp` | TIMESTAMPTZ | Defaults to `NOW()` |
| `payload` | TEXT | Raw payload |
| `username` | TEXT | |
| `password` | TEXT | |
| `command` | TEXT | |
| `user_agent` | TEXT | |
| `raw_data` | JSONB | Catch-all structured data |

### `sensors` table

| Column | Type | Notes |
|---|---|---|
| `id` | TEXT | Primary key (sensor name) |
| `ip_address` | TEXT | Sensor's own IP |
| `location` | TEXT | |
| `last_seen` | TIMESTAMPTZ | Updated on every ingest |
| `status` | TEXT | `online` / `offline` |

Sensors are marked `offline` automatically if `last_seen` is older than 5 minutes.

### `events` table (TimescaleDB hypertable — `init-db.sql`)

Used by Grafana alerting queries.

| Column | Type | Notes |
|---|---|---|
| `event_id` | UUID | Part of composite PK |
| `timestamp` | TIMESTAMPTZ | Hypertable partition key |
| `sensor_id` | TEXT | |
| `sensor_type` | TEXT | |
| `source_ip` | INET | |
| `source_port` | INTEGER | |
| `destination_ip` | INET | |
| `destination_port` | INTEGER | |
| `protocol` | TEXT | |
| `event_type` | TEXT | e.g. `authentication` |
| `data` | JSONB | |
| `severity` | TEXT | |
| `tags` | TEXT[] | |

**Indexes:** `sensor_id + timestamp`, `source_ip + timestamp`, `event_type + timestamp`

---

## 5. Core API

> Source: [`[core-api/](https://github.com/DaniSam-STU/project-sentinel/tree/main/core-api)`](https://github.com/DaniSam-STU/project-sentinel/tree/main/core-api) — [`[main.go](https://github.com/DaniSam-STU/project-sentinel/blob/main/core-api/main.go)`](https://github.com/DaniSam-STU/project-sentinel/blob/main/core-api/main.go) · [`[handlers/handlers.go](https://github.com/DaniSam-STU/project-sentinel/blob/main/core-api/handlers/handlers.go)`](https://github.com/DaniSam-STU/project-sentinel/blob/main/core-api/handlers/handlers.go) · [`[database/db.go](https://github.com/DaniSam-STU/project-sentinel/blob/main/core-api/database/db.go)`](https://github.com/DaniSam-STU/project-sentinel/blob/main/core-api/database/db.go)

Written in **Go** using the **Gin** framework. Deployed to Render at `https://sentinel-api-6ojq.onrender.com`.

### Routes

| Method | Path | Handler | Description |
|---|---|---|---|
| `GET` | `/health` | `health` | Returns `{"status": "ok"}` |
| `POST` | `/api/v1/ingest` | `ingestEvent` | Ingests a security event from a sensor |

### `SecurityEvent` JSON Schema

```json
{
  "event_id": "550e8400-e29b-41d4-a716-446655440000",
  "timestamp": "2025-05-10T12:00:00Z",
  "sensor_id": "ssh-eu-1",
  "sensor_location": "london",
  "source_ip": "45.33.32.156",
  "attacker_country": "United States",
  "vector": "ssh",
  "interaction_level": "low",
  "payload": {
    "username_attempted": "root",
    "password_attempted": "admin123",
    "commands_executed": [],
    "files_dropped": []
  }
}
```

**Required fields:** `event_id`, `timestamp`, `sensor_id`, `source_ip`, `vector`

### Ingest flow (`ingestEvent`)

1. Validate and bind incoming JSON to `SecurityEvent`
2. Marshal `commands_executed` and `files_dropped` to JSONB
3. `INSERT INTO security_events … ON CONFLICT (event_id) DO NOTHING`
4. If `vector` is `ssh` or `http`, spawn a goroutine to send an HTML email to all users in `public.users`
5. Spawn a goroutine to send a Telegram alert regardless of vector

### Dependencies (`go.mod`)

| Package | Purpose |
|---|---|
| `github.com/gin-gonic/gin` | HTTP router & middleware |
| `github.com/jackc/pgx/v5` | PostgreSQL driver (pgxpool) |
| `github.com/jmoiron/sqlx` | Extended `database/sql` (handlers.go) |
| `github.com/lib/pq` | PostgreSQL driver (sqlx compat) |
| `github.com/google/uuid` | UUID parsing |
| `github.com/joho/godotenv` | `.env` file loader |
| `gopkg.in/gomail.v2` | SMTP email sending |

---

## 6. Sensors

### SSH Honeypot ([`[sensors/ssh/](https://github.com/DaniSam-STU/project-sentinel/tree/main/sensors/ssh)`](https://github.com/DaniSam-STU/project-sentinel/tree/main/sensors/ssh))

**Language:** Python 3  
**Library:** Paramiko  
**Default port:** `2222`

The sensor impersonates a real SSH server. It accepts connections, captures login credentials, and always returns `AUTH_FAILED` — the attacker never gets in.

#### Key settings

```python
API_URL         = "https://sentinel-api-6ojq.onrender.com/api/v1/ingest"
SENSOR_ID       = "ssh-eu-1"
SENSOR_LOCATION = "london"
PORT            = 2222
MAX_ATTEMPTS    = 3      # before blocking
WINDOW_SECONDS  = 300    # sliding window for attempt counting
BLOCK_SECONDS   = 120    # duration of IP block
```

#### Flow per connection

1. Accept TCP connection
2. Check if source IP is in `blocked_ips` — if so, drop the connection immediately
3. Start Paramiko transport with a freshly generated 2048-bit RSA host key
4. Wait for password authentication attempt
5. Look up attacker country via `ip-api.com`
6. Register the attempt; if the IP exceeds `MAX_ATTEMPTS` in `WINDOW_SECONDS`, block it and set `interaction_level = "high"`
7. POST event JSON to Core API (with a prior health ping to wake Render from sleep)
8. Return `AUTH_FAILED`

#### Running

```bash
cd sensors/ssh
pip install paramiko requests
python main.py
```

---

### HTTP Honeypot ([`[sensors/http/](https://github.com/DaniSam-STU/project-sentinel/tree/main/sensors/http)`](https://github.com/DaniSam-STU/project-sentinel/tree/main/sensors/http))

**Language:** Python 3  
**Library:** Flask  
**Default port:** `8080`

Serves a convincing fake admin login page. Any POST triggers event capture and forwarding.

#### Key settings

```python
API_URL         = "https://sentinel-api-6ojq.onrender.com/api/v1/ingest"
SENSOR_ID       = "http-eu-1"
SENSOR_LOCATION = "london"
PORT            = 8080
MAX_ATTEMPTS    = 5      # before blocking
WINDOW_SECONDS  = 120
BLOCK_SECONDS   = 120
```

#### Flow per POST

1. Check if source IP is blocked — return HTTP 403 if so
2. Extract `username` and `password` from form data
3. Look up attacker country via `ip-api.com`
4. Register the attempt; block IP if threshold crossed, set `interaction_level = "high"`
5. POST event to Core API
6. Always return the login page with `"Invalid username or password"` (never grant access)

#### Running

```bash
cd sensors/http
pip install flask requests
python main.py
```

---

## 7. Alerting & Monitoring (Grafana)

> Source: [`[grafana/provisioning/](https://github.com/DaniSam-STU/project-sentinel/tree/main/grafana/provisioning)`](https://github.com/DaniSam-STU/project-sentinel/tree/main/grafana/provisioning)

Grafana is provisioned via YAML files in `grafana/provisioning/`.

### Datasource (`datasources/postgres.yaml`)

| Setting | Value |
|---|---|
| Name | `Sentinel PostgreSQL` |
| Type | `postgres` |
| URL | `sentinel-db:5432` |
| User | `sentinel_user` |
| Database | `sentinel` |
| SSL | disabled |
| TimescaleDB | enabled |

### Alert Rules

#### SSH Brute-Force (`alerting/ssh.yaml`)

- **Check interval:** every 1 minute
- **Trigger:** any source IP with more than 3 `authentication` events in the last 5 minutes
- **Labels:** `severity: critical`, `type: bruteforce`

```sql
SELECT COUNT(*) as attempt_count, source_ip
FROM events
WHERE event_type = 'authentication'
  AND timestamp > now() - interval '5 minutes'
GROUP BY source_ip
HAVING COUNT(*) > 3
```

#### Unusual Traffic Spike (`alerting/traffic-spike.yaml`)

- **Check interval:** every 5 minutes
- **Trigger:** current 5-minute event rate is more than 3× the hourly baseline
- **Labels:** `team: operations`

Compares current window event count against the average of 5-minute buckets from the prior hour.

#### Coordinated Multi-Service Attack (`alerting/multiservice-attack.yaml`)

- **Check interval:** every 10 minutes
- **Trigger:** any source IP that has hit more than 2 distinct sensor types in the last 10 minutes
- **Labels:** `alert_type: coordinated_attack`, `team: security`

```sql
SELECT COUNT(DISTINCT source_ip) as multi_service_attackers
FROM events
WHERE timestamp > NOW() - INTERVAL '10 minutes'
GROUP BY source_ip
HAVING COUNT(DISTINCT sensor_type) > 2
```

---

## 8. Configuration & Environment Variables

The Core API reads configuration from `core-api/.env`:

| Variable | Description | Example |
|---|---|---|
| `DATABASE_URL` | Full PostgreSQL connection string | `postgres://user:pass@host/db` |
| `EMAIL` | Gmail address for sending alerts | `projectsentinel001@gmail.com` |
| `APP_PASSWORD` | Gmail App Password (not account password) | 16-character app password |
| `TELEGRAM_BOT_TOKEN` | Bot token from @BotFather | `1234567890:AAH...` |
| `TELEGRAM_CHAT_ID` | Target chat or user ID | `7516863572` |

> **Security note:** Never commit `.env` to version control. Add it to `.gitignore`.

Legacy DB vars used by `database/db.go`:

| Variable | Default |
|---|---|
| `DB_HOST` | `localhost` |
| `DB_PORT` | `5432` |
| `DB_USER` | `sentinel` |
| `DB_PASS` | `sentinel_pass` |
| `DB_NAME` | `sentinel_db` |

---

## 9. API Reference

### `GET /health`

Returns a simple liveness check.

**Response:**
```json
{ "status": "ok" }
```

---

### `POST /api/v1/ingest`

Accepts a security event from any sensor.

**Request body:** `application/json` — see `SecurityEvent` schema in section 5.

**Success response (200):**
```json
{ "status": "success" }
```

**Error responses:**

| Status | Cause |
|---|---|
| `400` | Missing required fields or malformed JSON |
| `500` | Database insert failure |

---

### `GET /api/v1/logs` *(handlers.go)*

Returns the 100 most recent attack log entries. Accepts an optional `protocol` query param.

**Query params:**

| Param | Description | Example |
|---|---|---|
| `protocol` | Filter by protocol | `?protocol=SSH` |

**Success response (200):**
```json
{
  "logs": [...],
  "count": 42
}
```

---

### `GET /api/v1/health` *(handlers.go)*

Returns status of all registered sensors. Sensors not seen in 5 minutes are automatically marked offline.

**Success response (200):**
```json
{
  "total_sensors": 2,
  "sensors": [
    {
      "sensor_id": "ssh-eu-1",
      "ip_address": "10.0.0.1",
      "location": "london",
      "last_seen": "2025-05-10 11:55:00",
      "status": "online"
    }
  ],
  "checked_at": "2025-05-10T12:00:00Z"
}
```

---

## 10. Notification System

### Email

On each ingested `ssh` or `http` event, the API queries `public.users` for all registered email addresses and sends each one an HTML alert via **Gmail SMTP (port 587, STARTTLS)**.

The email includes:

- Sensor ID and attack vector
- Source IP and resolved country
- Timestamp
- Credentials attempted (username / password)
- Commands executed and files dropped (if any)

### Telegram

On **every** ingested event (regardless of vector), a plain-text message is sent to the configured `TELEGRAM_CHAT_ID` via the Bot API:

```
🚨 ALERT: ssh attack from 45.33.32.156
```

Both notifications are dispatched in background goroutines so they do not block the HTTP response.

---

## 11. IP Blocking Logic

Both sensors implement an in-memory sliding-window rate limiter. The logic is identical in structure for both SSH and HTTP, with different thresholds:

| Parameter | SSH | HTTP |
|---|---|---|
| `MAX_ATTEMPTS` | 3 | 5 |
| `WINDOW_SECONDS` | 300 (5 min) | 120 (2 min) |
| `BLOCK_SECONDS` | 120 (2 min) | 120 (2 min) |

**How it works:**

1. Each IP's attempt timestamps are stored in a list
2. On each new attempt, timestamps older than `WINDOW_SECONDS` are pruned
3. If the remaining count reaches `MAX_ATTEMPTS`, the IP is added to `blocked_ips` with an unblock timestamp
4. Blocked IPs have connections / requests dropped immediately, and `interaction_level` is set to `"high"` for the triggering event before blocking
5. After `BLOCK_SECONDS` the block expires automatically on next access check

> This blocking is in-memory only — it resets if the sensor process restarts.

---

## 12. Setup & Deployment

### Prerequisites

- Go 1.25+
- Python 3.10+
- PostgreSQL 14+ (with TimescaleDB extension recommended)
- Grafana (for dashboards and alerting)

### 1. Database

```bash
psql -U postgres -c "CREATE DATABASE sentinel_db;"
psql -U postgres -d sentinel_db -f infrastructure/init-db.sql
psql -U postgres -d sentinel_db -f database-schema/schema.sql
```

To restore from the full dump:
```bash
psql -U postgres sentinel_db < sentinel_dump.sql
```

### 2. Core API

```bash
cd core-api
cp .env.example .env   # fill in your secrets
go mod download
go run main.go
# Server starts on :8000
```

### 3. SSH Sensor

```bash
cd sensors/ssh
pip install paramiko requests
python main.py
# Listens on 0.0.0.0:2222
```

### 4. HTTP Sensor

```bash
cd sensors/http
pip install flask requests
python main.py
# Listens on 0.0.0.0:8080
```

### 5. Grafana

Point Grafana's provisioning directory at `grafana/provisioning/`. On startup, Grafana will automatically load the PostgreSQL datasource and all three alert rules.

The datasource expects the database to be reachable at `sentinel-db:5432` (Docker service name). Adjust `grafana/provisioning/datasources/postgres.yaml` if your host/port differs.

---

****"Project Sentinel — built to watch the watchers."****
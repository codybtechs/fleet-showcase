# fleet architecture

This document describes how fleet is put together and why. It covers components, data flow, failure handling and security boundaries. Implementation details are intentionally left out; source is available on request.

## Components

```mermaid
flowchart TB
    subgraph edge["Edge: customer router"]
        A1["fleet-agent<br/>collect snapshot"]
        A2["RAM queue<br/>/tmp, max 24h"]
        A3["publish queue<br/>oldest-first"]
        A1 --> A2 --> A3
    end

    subgraph srv["Server: Docker Compose"]
        B["broker<br/>Mosquitto"]
        I["ingest<br/>Python"]
        DB[("db<br/>Postgres + TimescaleDB")]
        BR["brain<br/>FastAPI"]
    end

    UI["dashboard<br/>React"]

    A3 -- "MQTT, QoS 1" --> B
    B --> I --> DB --> BR --> UI
```

| Component | Runs on | Responsibility | Can it change anything? |
|---|---|---|---|
| fleet-agent | The router (OpenWrt) | Collect one snapshot per minute, buffer it, publish it | No. Read-only on the router; writes only to RAM |
| broker | Server | Accept telemetry from routers, hold it for ingest | Routes messages only |
| ingest | Server | Validate snapshots, register routers, store raw snapshots | Insert/update only; cannot delete |
| db | Server | Time-series storage with retention | n/a |
| brain | Server | Turn the latest snapshot into verdicts and a health card | No. Read-only database role |
| dashboard | Technician's browser | Show router list, verdict banner, device table | No |

## Data flow

1. **Collect.** Every minute, cron runs the agent. It gathers device facts (model, firmware, uptime, load, memory), WAN state (up/down, protocol, uptime, gateway), latency and loss to the provider gateway and to multiple public internet targets, and per-radio and per-client Wi-Fi statistics. The output is a single compact JSON snapshot.
2. **Buffer.** The snapshot is appended to a queue in RAM. The queue is capped at 24 hours of snapshots; when full, the oldest are dropped.
3. **Publish.** The whole queue is sent oldest-first over one connection with QoS 1. On success the queue is cleared. On failure it is kept and retried next minute.
4. **Ingest.** The ingest service holds a durable broker session, so messages published while it is down are queued by the broker and delivered when it returns. Each snapshot is validated, the router record is upserted, and the raw snapshot is inserted. A unique key on router plus timestamp makes replays and duplicates harmless.
5. **Store.** Snapshots land in a TimescaleDB hypertable keyed by measurement time, with a separate "received at" time so buffered (late) data is visible. A 90-day retention policy runs automatically.
6. **Diagnose.** When the dashboard asks for a router's health card, the brain reads the latest snapshot and evaluates it with a set of pure, side-effect-free rules. Thresholds live in one place so they are easy to review and tune.
7. **Display.** The dashboard polls every 30 seconds and renders the summary, connectivity verdict and a worst-first device table.

## Diagnosing "is it us or them?"

The connectivity verdict walks outward from the router and stops at the first broken hop, so a problem is attributed to the closest point of failure:

```mermaid
flowchart LR
    W{"WAN up?"} -- no --> V1["WAN down"]
    W -- yes --> G{"Provider gateway<br/>reachable?"}
    G -- no --> V2["Provider local issue<br/>(line or local equipment)"]
    G -- yes --> N{"Internet targets<br/>reachable?"}
    N -- none --> V3["Upstream outage"]
    N -- some --> V4["Single-route issue"]
    N -- all --> L{"Latency<br/>normal?"}
    L -- no --> V5["Slow"]
    L -- yes --> V6["Healthy"]
```

Wi-Fi is judged separately per device, so a healthy internet connection with one struggling laptop reads as "internet is fine, this device has a placement or range problem," which is a different call outcome than an outage.

Some raw counters (for example Wi-Fi retry and failure counts) are collected but deliberately **not** used in verdicts yet, because their meaning varies by Wi-Fi driver. They will be added only after being verified per chipset.

## Failure handling

| Failure | Behaviour |
|---|---|
| Router loses internet | Snapshots queue in RAM for up to 24 hours, then replay oldest-first. Tested with a multi-minute broker outage: zero gaps. |
| Broker restarts | Broker persistence plus the ingest service's durable session mean queued messages survive the restart. |
| Ingest restarts | Same durable session; the broker holds messages until ingest reconnects. |
| Database unavailable | Ingest retries and reconnects; the API returns a clear "database unavailable" error instead of hanging. |
| Duplicate or replayed snapshot | Ignored by the unique router-plus-timestamp key. |
| Router clock wrong | Timestamps outside a sanity window fall back to server time and are logged. |
| Agent run hangs | A lock prevents overlapping runs; locks older than a set age are treated as stale and cleared. |
| Router stops reporting | Shown as offline after a short silence; the last known health card is still available. |

## Security boundaries

- **Routers are untrusted.** Every field from the edge is validated. The router ID claimed in the payload must match the topic the message arrived on, so one router cannot write data as another.
- **Broker ACLs** restrict routers to writing their telemetry topics and the ingest service to reading them.
- **Database roles** are split per service: ingest cannot delete, the API cannot write at all.
- **No inbound exposure on customer equipment.** Routers only make outbound connections.
- **Localhost-only API** until authentication lands. Planned: staff login with MFA, role-based access, and an append-only audit log of every view and change.
- **Planned hardening:** TLS for MQTT, per-device credentials or certificates, encryption at rest.

## Capacity notes

Raw snapshots run roughly 2.6 MB per router per day. At 90-day retention that is on the order of a couple hundred GB per thousand routers before compression. TimescaleDB native compression is on the roadmap to bring that down substantially, and the raw-snapshot design means older data can be compressed or rolled up without changing the ingest path.

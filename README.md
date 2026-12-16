# Walkr: Event-Driven Microservices Platform

Walkr takes in walking and running events (distance and step counts) from many devices at once, stores them reliably, and serves running statistics. It is built as a set of small Python services connected by Kafka, with monitoring, logging and dashboards.

I built it over a term for ACIT 3855 (Service-Based Architectures) at BCIT, adding one layer at a time: REST APIs, a database, containers, a processing service, a message broker, fault tolerance, and observability.

**Tech:** Python · Connexion / OpenAPI 3 · Kafka (Redpanda) · MySQL · Redis · SQLAlchemy · Docker Compose · Prometheus · Loki / Alloy · Grafana · JMeter

## Architecture

```mermaid
flowchart LR
    C[Devices / JMeter] -->|POST /events| R[receiver]
    R -->|produce| K[(Redpanda<br/>topics: distance, steps)]
    K -->|consume| W[storage-worker]
    W --> DB[(MySQL)]
    S[storage API] --> DB
    H[hermes] -->|GET /events?after=| S
    H --> RD[(Redis)]
    P[pythia] --> RD
    U[Clients / Grafana] -->|GET /stats| P
```

| Service | Role | Port |
| --- | --- | --- |
| `receiver` | Validates incoming events against the OpenAPI spec, stamps each with a `trace_id`, and produces it to Kafka | 8080 |
| `storage-worker` | Consumes both topics and writes each event to MySQL | none |
| `storage` | REST API that returns stored events newer than a given timestamp | 8090 |
| `hermes` | Background worker that polls storage every 5 s and updates running statistics (counts, min, max) in Redis | none |
| `pythia` | REST API that serves the statistics | 8011 |
| `db`, `redis`, `redpanda` | MySQL 8, Redis 7, and Redpanda (Kafka-compatible broker) | internal |

Each service has its own Dockerfile, configuration through environment variables, and logging set up from a YAML file. Only the storage services can reach MySQL (database per service).

## Design highlights

- **Asynchronous ingestion.** The receiver only needs Kafka. If storage or MySQL goes down, events wait in the topic and the worker catches up when it returns.
- **No lost or duplicate events.** The worker commits its Kafka offset only after the row is saved (at-least-once delivery). A unique `trace_id` column turns any redelivered message into a logged duplicate instead of a second row.
- **Resilience.** Every service starts even when its dependencies are down and retries with exponential backoff. At runtime, failures degrade to a `503` instead of a crash. Kafka sends are bounded by a 5 s timeout, and pooled database connections are checked before use so a MySQL restart doesn't break the next query.
- **Incremental processing.** Hermes keeps a bookmark (the newest `recorded_timestamp` it has processed), so each round fetches only new events, and statistics survive restarts through Redis persistence.
- **Async where it matters.** The receiver uses an async Kafka client inside an ASGI lifespan so it never blocks the event loop under load. The workers stay simple synchronous loops.

## Observability

| Tool | Purpose | URL |
| --- | --- | --- |
| Grafana | "Walkr" dashboard: database counts, statistics, Kafka message counts, trace ID search, resilience log panel | http://localhost:3000 |
| Prometheus | Scrapes Redpanda metrics every 5 s | http://localhost:9090/targets |
| Loki + Alloy | Alloy discovers containers through the Docker socket and ships their logs to Loki | http://localhost:12345 |
| Redpanda Console | Topics, messages, consumer group lag | http://localhost:8085 |

Grafana's data sources and dashboard are provisioned from files in `grafana/`, so they come back after a full reset. Pasting a `trace_id` into the dashboard shows that event's path through the receiver and the worker.

## Running it

**Requirements:** Docker with Docker Compose. JMeter 5.6 for load testing (optional).

```bash
docker compose up -d --build
docker compose ps        # wait until every service is healthy
```

Send an event:

```bash
curl -X POST http://localhost:8080/events/distance \
  -H "Content-Type: application/json" \
  -d '{"device_id": "d290f1ee-6c54-4b01-90e6-d701748f0851", "distance": 5.2, "timestamp": "2026-12-01T09:12:33.001Z"}'
```

Then, after a few seconds, read the statistics:

```bash
curl http://localhost:8011/stats
```

Each API also has interactive Swagger docs at `/ui`: [receiver](http://localhost:8080/ui), [storage](http://localhost:8090/ui), [pythia](http://localhost:8011/ui).

### Load testing

`testing/runTest.ps1` runs the JMeter test plan from PowerShell and writes an HTML report to `testing/report`:

```powershell
.\testing\runTest.ps1 -Threads 100 -Loops 10    # 2,000 events
```

After a run, the request count in JMeter, the message count in Kafka, the row count in MySQL and the counts in `/stats` should all match.

### Useful commands

```bash
docker compose logs -f storage-worker                         # follow a service's logs
docker compose exec receiver curl -s http://storage:8090/status   # stored event counts
docker compose exec db mysql -u walkr_user -p walkr_db         # MySQL shell
docker compose exec redis redis-cli GET statistics             # raw statistics
docker compose down -v                                         # stop and delete all data
```

## Repository layout

```
receiver/        Kafka producer API (Connexion, aiokafka)
storage/         storage API (storage.py) and Kafka consumer (worker.py), shared models and DB setup
hermes/          statistics worker
pythia/          statistics API
prometheus/      Prometheus scrape config and Alloy log pipeline
grafana/         provisioned data sources and dashboard
testing/         JMeter test plan and runner script
check.sh         quick status check of every service and the row counts
```

## Notes

This is a course project, so credentials such as the MySQL password are kept in `docker-compose.yml` for convenience. In a real deployment they would come from a secrets manager or an untracked `.env` file.
# OpenTelemetry Observability Home Lab

![OpenTelemetry](https://img.shields.io/badge/OpenTelemetry-Collector%20v0.128.0-blue?logo=opentelemetry)
![Grafana](https://img.shields.io/badge/Grafana-v12.0.1-F46800?logo=grafana)
![Prometheus](https://img.shields.io/badge/Prometheus-v3.4.1-E6522C?logo=prometheus)
![Tempo](https://img.shields.io/badge/Tempo-v2.8.0-orange?logo=grafana)
![Docker Compose](https://img.shields.io/badge/Docker%20Compose-Ready-2496ED?logo=docker)
![Python](https://img.shields.io/badge/Python-Flask%203.x-3776AB?logo=python)

Welcome to my **OpenTelemetry Observability Home Lab**! This project provides a complete, locally deployable observability ecosystem built with Docker Compose. It demonstrates end-to-end telemetry pipelines—capturing distributed traces, metrics, and application performance data with zero cloud costs.

---

## Overview

In microservice and cloud-native architectures, understanding system health requires robust observability. This home lab demonstrates:

- **Instrumenting Applications**: Exporting OTLP (OpenTelemetry Protocol) traces and metrics from a Python/Flask application.
- **Centralized Collection**: Using the **OpenTelemetry Collector Contrib** to ingest, process, and route telemetry signals.
- **Distributed Tracing**: Storing and querying trace spans with **Grafana Tempo**.
- **Metrics Scraping & Storage**: Exposing Prometheus metrics from the collector and scraping them with **Prometheus**.
- **Unified Visualization**: Correlating traces and metrics in **Grafana** using pre-provisioned data sources.

---

## Architecture

```mermaid
flowchart LR
  subgraph Client["Traffic Generator"]
    User["HTTP Client / Browser / curl"]
  end

  subgraph AppLayer["Application Layer"]
    App["Python Flask App\n(Auto-instrumented OTel)"]
  end

  subgraph CollectorLayer["OpenTelemetry Pipeline"]
    Collector["OpenTelemetry Collector\n(:4317 gRPC / :4318 HTTP)"]
  end

  subgraph BackendLayer["Storage & Backends"]
    Prometheus["Prometheus\n(:9090 - Metrics Storage)"]
    Tempo["Grafana Tempo\n(:3200 - Trace Storage)"]
  end

  subgraph VisualizationLayer["Observability UI"]
    Grafana["Grafana Dashboards\n(:3000)"]
  end

  User -->|"HTTP Requests (/ , /slow, /error)"| App
  App -->|"OTLP gRPC (:4317)"| Collector
  Collector -->|"Prometheus Exporter (:8889)"| Prometheus
  Collector -->|"OTLP Exporter (:4317)"| Tempo
  Prometheus -->|"Metrics Datasource"| Grafana
  Tempo -->|"Traces Datasource"| Grafana
```

---

## Stack & Services

| Service | Port | Description |
| :--- | :--- | :--- |
| **Python App** | `8080` | Flask web application configured with OpenTelemetry SDK auto-instrumentation |
| **OTel Collector** | `4317` (gRPC), `4318` (HTTP), `8889` (metrics) | Central pipeline receiving telemetry and routing to Tempo & Prometheus |
| **Prometheus** | `9090` | Time-series database scraping metrics from the OTel Collector |
| **Grafana Tempo** | `3200` (internal) | High-volume distributed tracing backend |
| **Grafana** | `3000` | Unified visualization platform with pre-provisioned datasources |

---

## Prerequisites

- [Docker](https://docs.docker.com/get-docker/) (v24.0+)
- [Docker Compose](https://docs.docker.com/compose/) (v2.0+)
- `make` (optional, for running convenient Makefile targets)

---

## Quickstart

### 1. Validate & Start the Stack

Clone the repository and spin up all containers:

```bash
# Validate compose configuration
make validate

# Build and start all services in detached mode
make up
```

### 2. Verify Service Endpoints

Once the stack is running, access the following web interfaces:

- **Demo App**: [`http://localhost:8080`](http://localhost:8080)
- **Grafana**: [`http://localhost:3000`](http://localhost:3000) (Credentials: `admin` / `admin`)
- **Prometheus UI**: [`http://localhost:9090`](http://localhost:9090)

---

## Generating & Inspecting Telemetry

To generate sample traces and metrics across different scenarios (success, latency, errors), run:

```bash
# Normal request
curl http://localhost:8080/

# Latency-simulated request (random sleep 200ms - 1000ms)
curl http://localhost:8080/slow

# Simulated HTTP 500 error request
curl http://localhost:8080/error
```

### Exploring Traces in Grafana Tempo
1. Open Grafana at [`http://localhost:3000`](http://localhost:3000).
2. Go to **Explore** (compass icon on the left menu).
3. Select the **Tempo** data source.
4. Click **Search** to view all recent traces captured from `observability-app`.
5. Drill into a specific trace to inspect the timeline, span tags, duration, and error attributes.

### Exploring Metrics in Prometheus & Grafana
1. In Grafana Explore, switch the data source to **Prometheus**.
2. Run queries such as `http_server_request_duration_seconds_count` or `scrape_duration_seconds`.
3. View real-time scrape status directly in Prometheus UI at [`http://localhost:9090/targets`](http://localhost:9090/targets).

---

## Monitoring Logs

Stream live logs from the application and OpenTelemetry Collector:

```bash
make logs
```

The collector debug exporter is enabled (`verbosity: basic`), allowing you to observe incoming spans and metrics directly in the terminal stream.

---

## Troubleshooting

- **Port Conflicts (`3000`, `8080`, `9090`)**: If any port is already in use on your host, modify the exposed port on the left side of the port mapping in `docker-compose.yml` (e.g. `"3001:3000"`).
- **No Trace Data in Grafana**: Ensure you have sent traffic via the `curl` commands above. Spans are batched and exported in near real-time.
- **Collector Startup Issues**: Inspect logs with `docker compose logs otel-collector` to verify configuration syntax and backend connectivity.

---

## Stopping & Teardown

To shut down all containers and clean up volumes:

```bash
make down
```

---

## Extending This Lab

Here are some ways to expand this observability setup:
- [ ] Add custom OpenTelemetry spans, attributes, and Baggage in `app/app.py`.
- [ ] Integrate **Grafana Loki** to complete the full LGTM (Logs, Grafana, Tempo, Metrics) stack.
- [ ] Add Prometheus alert rules and alertmanager notifications for error rate anomalies.
- [ ] Implement sampling processors in `otel-collector.yaml` to manage high-volume throughput.

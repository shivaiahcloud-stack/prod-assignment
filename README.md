# Vehicle Tracking — SRE Observability Stack

## Architecture Overview

NestJS App (3000) ──► Prometheus (9090) ──► Grafana (3001)
Redis (6379) │
Node Exporter (9100) ───────┤
cAdvisor (8080) ────────────┘

App Logs ──► Promtail ──► Loki (3100) ──► Grafana (3001)

Prometheus ──► Alertmanager (9093)


## Prerequisites

- Docker Desktop >= 24.x
- Docker Compose >= 2.x
- Git

## Setup Instructions

### 1. Clone the repository

```bash
git clone https://github.com/shivaiahcloud-stack/prod-assignment.git
cd prod-assignment
git checkout feature/observability-stack
```

### 2. Start the full stack

```bash
docker compose up -d --build
```

### 3. Verify all services are running

```bash
docker compose ps
```

## Service Endpoints

| Service | URL | Credentials |
|---|---|---|
| Application | http://localhost:3000 | - |
| Health Check | http://localhost:3000/health | - |
| Grafana | http://localhost:3001 | admin / admin123 |
| Prometheus | http://localhost:9090 | - |
| Alertmanager | http://localhost:9093 | - |
| Loki | http://localhost:3100 | - |
| cAdvisor | http://localhost:8080 | - |
| Node Exporter | http://localhost:9100 | - |

## Available Dashboards

Login to Grafana at http://localhost:3001

- **Vehicle Tracking Observability**
  - CPU utilization
  - Memory utilization
  - Container CPU and memory usage
  - Service uptime status
  - Disk usage
  - Active container count
  - Live application logs

## How to Access Logs

Via Grafana Explore:
- Datasource: Loki
- All logs: `{job="containerlogs"}`
- App only: `{container_name="vehicle-tracking-app"}`
- Errors only: `{job="containerlogs"} |= "error"`

Via CLI:
```bash
docker logs vehicle-tracking-app -f
```

## Configured Alerts

| Alert | Condition | Severity |
|---|---|---|
| ServiceUnavailable | Target down > 1 min | Critical |
| HighCpuUsage | CPU > 80% for 2 mins | Warning |
| HighMemoryUsage | Memory > 85% for 2 mins | Warning |
| HighErrorRate | HTTP 5xx > 5% for 2 mins | Critical |
| HighRequestLatency | p99 latency > 2s for 2 mins | Warning |
| DiskSpaceLow | Disk < 20% for 5 mins | Warning |
| ContainerRestarting | Container not seen > 1 min | Warning |

## Stopping the Stack

```bash
docker compose down
docker compose down -v
```

## Assumptions and Trade-offs

- Redis adapter available but disabled — enable for horizontal WebSocket scaling
- Alertmanager uses webhook receivers — replace with Slack or PagerDuty in production
- Loki uses filesystem storage — replace with S3 in production
- Node Exporter metrics are limited on Windows Docker Desktop
- Promtail reads logs directly from Docker socket

## Improvements for Production

- S3 backend for Loki storage
- Jaeger distributed tracing via OpenTelemetry
- Slack or PagerDuty Alertmanager integration
- Grafana OAuth or LDAP authentication
- Prometheus recording rules for expensive queries
- Log retention policies in Loki

## Time Spent

| Task | Time |
|---|---|
| Architecture planning | 30 mins |
| Dockerfile and app setup | 45 mins |
| Monitoring stack | 90 mins |
| Grafana dashboards | 45 mins |
| Alerting rules | 30 mins |
| Documentation | 30 mins |
| Total | ~5 hours |
# Monitoring Stack

A complete monitoring solution for **single-machine self-hosted servers** using Prometheus, Grafana, and various exporters. This stack is designed for debugging and monitoring self-hosted applications on a single host.

> **Note:** This is a single-machine monitoring setup, not designed for distributed systems. For production distributed systems, consider using federated Prometheus, Thanos, or other distributed monitoring solutions.

## What's Included

- **Prometheus** - Metrics collection and time-series database
- **Grafana** - Visualization and dashboards
- **Node Exporter** - System metrics (CPU, memory, disk, network)
- **cAdvisor** - Docker container metrics
- **Raspberry Pi Exporter** (Optional) - ARM CPU temperature and hardware metrics

## Use Case

This monitoring stack is ideal for:
- Self-hosted servers and applications
- Single-machine deployments
- Development and debugging environments
- Home lab setups
- Raspberry Pi or ARM-based servers

## Quick Start

### 1. Prerequisites

- Docker and Docker Compose installed
- Ports 3000, 9090, 9091, 9100 available

### 2. Configuration

Copy the example environment file and set your credentials:

```bash
cp .env.example .env
```

Edit `.env` and set at minimum:

```bash
GRAFANA_ADMIN_PASSWORD=your_secure_password_here
```

### 3. Start the Stack

```bash
docker compose up -d
```

### 4. Access the Services

- **Grafana**: http://localhost:3000 (username: `admin`, password: from `.env`)
- **Prometheus**: http://localhost:9090
- **cAdvisor**: http://localhost:9091
- **Node Exporter Metrics**: http://localhost:9100/metrics

## Configuration Options

### Environment Variables

All configuration is done via the `.env` file:

| Variable                      | Default                 | Description                                  |
|-------------------------------|-------------------------|----------------------------------------------|
| `GRAFANA_ADMIN_USER`          | `admin`                 | Grafana admin username                       |
| `GRAFANA_ADMIN_PASSWORD`      | password                | Grafana admin password                       |
| `GRAFANA_ROOT_URL`            | `http://localhost:3000` | Root URL for Grafana (for reverse proxy)     |
| `GRAFANA_SERVE_FROM_SUB_PATH` | `false`                 | Enable if serving from subpath               |
| `COMPOSE_PROFILES`            | -                       | Set to `rpi` to enable Raspberry Pi exporter |

### Optional Services

#### Raspberry Pi Temperature Exporter

The Raspberry Pi exporter is optional and only works on ARM architecture. Enable it by:

**Option 1: Via .env file**
```bash
COMPOSE_PROFILES=rpi
```

**Option 2: Via command line**
```bash
docker compose --profile rpi up -d
```

### Reverse Proxy Setup

If you're running behind a reverse proxy (Nginx, Caddy, etc.), configure these in `.env`:

```bash
GRAFANA_ROOT_URL=https://yourdomain.com/grafana/
GRAFANA_SERVE_FROM_SUB_PATH=true
```

## Architecture

```
┌─────────────────────────────────────────────┐
│           Single Host Machine               │
│                                             │
│  ┌──────────┐    ┌──────────────┐           │
│  │ Grafana  │◄───│  Prometheus  │           │
│  │  :3000   │    │    :9090     │           │
│  └──────────┘    └───────┬──────┘           │
│                          │                  │
│                          ▼                  │
│         ┌────────────────┴────────────┐     │
│         │                             │     │
│    ┌────▼─────┐  ┌──────────┐  ┌──────▼──┐  │
│    │   Node   │  │ cAdvisor │  │   RPI   │  │
│    │ Exporter │  │  :9091   │  │Exporter │  │
│    │  :9100   │  │          │  │  :9243  │  │
│    └──────────┘  └──────────┘  └─────────┘  │
│         │              │              │     │
│         ▼              ▼              ▼     │
│    System Stats   Container Stats  HW Temp  │
└─────────────────────────────────────────────┘
```

## File Structure

```
.
├── docker-compose.yml              # Main compose configuration
├── .env                            # Your environment variables (create from .env.example)
├── .env.example                    # Example environment variables
├── prometheus.yml                  # Prometheus scrape configuration
└── grafana/
    └── provisioning/
        └── datasources/
            └── datasource.yml      # Auto-configured Prometheus datasource
```

## Data Persistence

Data is persisted in Docker volumes:

- `prometheus_data` - Prometheus time-series database
- `grafana_data` - Grafana dashboards and configuration

To backup your data:

```bash
docker compose down
docker run --rm -v monitoring-stack_prometheus_data:/data -v $(pwd):/backup alpine tar czf /backup/prometheus-backup.tar.gz -C /data .
docker run --rm -v monitoring-stack_grafana_data:/data -v $(pwd):/backup alpine tar czf /backup/grafana-backup.tar.gz -C /data .
```

## Monitoring Metrics

### Node Exporter
- CPU usage and load
- Memory usage
- Disk I/O and space
- Network traffic
- System uptime

### cAdvisor
- Container CPU usage
- Container memory usage
- Container network I/O
- Container filesystem usage

### Raspberry Pi Exporter (if enabled)
- CPU temperature
- CPU frequency
- Hardware sensor data

## Customization

### Adding More Scrape Targets

Edit `prometheus.yml` to add additional scrape targets:

```yaml
scrape_configs:
  - job_name: 'my-app'
    static_configs:
      - targets: ['my-app:8080']
```

Then reload Prometheus:

```bash
curl -X POST http://localhost:9090/-/reload
```

### Adding Grafana Dashboards

1. Import pre-built dashboards from [Grafana Dashboard Library](https://grafana.com/grafana/dashboards/)
2. Recommended dashboards:
   - **1860** - Node Exporter Full (system metrics)
   - **893** - Docker and System Monitoring (cAdvisor)
   - **14282** - Cadvisor exporter / Raspberry Pi Monitoring
   - **15202** - Node Exporter / Node Temperatures

To import a dashboard:
1. Go to Grafana → Dashboards → Import
2. Enter the dashboard ID
3. Select "Prometheus" as the datasource
4. Click "Import"

## Stopping and Removing

```bash
# Stop containers
docker compose down

# Stop and remove volumes (WARNING: deletes all data)
docker compose down -v
```

## License

This configuration is provided as-is for self-hosted monitoring setups.

## Contributing

This is a personal monitoring stack configuration. Feel free to fork and adapt for your needs.
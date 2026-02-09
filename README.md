# Loki-Prometheus-Grafana Docker Logging & Monitoring Tutorial

A comprehensive Docker Compose setup demonstrating a production-ready logging and monitoring stack using Loki, Prometheus, Grafana, and related tools. This tutorial showcases how to collect, store, query, and visualize logs and metrics in a distributed system.

## 🏗️ Architecture Overview

This project implements a microservices-based observability stack with the following components:

- **Loki**: Distributed log aggregation system (read, write, and backend components)
- **Promtail**: Log shipper that collects logs and sends them to Loki
- **Prometheus**: Metrics collection and alerting system
- **Grafana**: Visualization and dashboarding platform
- **Alertmanager**: Handles alerts sent by Prometheus
- **MinIO**: S3-compatible object storage for Loki data persistence
- **Nginx**: Gateway/load balancer for Loki services
- **Metrics Exporter**: Custom Python service that converts logs to Prometheus metrics
- **Log Generator**: Test service that generates sample JSON logs

## 📋 Prerequisites

- Docker Engine 20.10+ 
- Docker Compose 2.0+
- At least 4GB RAM available
- Ports available: 3000, 8081, 8082, 9090, 9093, 9000, 9001

## 🚀 Quick Start

1. **Clone the repository** (if not already done):
   ```bash
   git clone <repository-url>
   cd loki-prometheus-grafana-docker-logging-monitoring-tutorial-main
   ```

2. **Start all services**:
   ```bash
   docker-compose up -d
   ```

3. **Wait for services to initialize** (approximately 30-60 seconds):
   ```bash
   docker-compose ps
   ```

4. **Access the services**:
   - **Grafana**: http://localhost:3000 (anonymous login enabled)
   - **Prometheus**: http://localhost:9090
   - **Alertmanager**: http://localhost:9093
   - **Loki Gateway**: http://localhost:8081
   - **MinIO Console**: http://localhost:9001 (username: `loki`, password: `supersecret`)
   - **Metrics Exporter**: http://localhost:8082/metrics

## 📁 Project Structure

```
.
├── config/                    # Configuration files
│   ├── alertmanager.yml      # Alertmanager configuration
│   ├── datasources.yaml      # Grafana datasource provisioning
│   ├── loki.yaml             # Loki main configuration
│   ├── nginx.conf            # Nginx gateway configuration
│   ├── prometheus.yaml       # Prometheus scrape configuration
│   └── promtail.yaml         # Promtail log collection config
├── docker-compose.yaml       # Main Docker Compose file
├── loki/                     # Log directory (mounted volumes)
│   └── generated-logs.txt    # Generated test logs
├── rules/                    # Prometheus/Loki alerting rules
│   └── docker/
│       └── rules.yml         # Sample alerting and recording rules
└── scripts/                  # Custom scripts and services
    ├── Dockerfile            # Metrics exporter Dockerfile
    └── log_to_metrics.py     # Python script to convert logs to metrics
```

## 🔧 Configuration Details

### Loki Configuration

Loki is configured in **microservices mode** with three separate components:

- **loki-read** (3 replicas): Handles query operations
- **loki-write** (3 replicas): Handles log ingestion
- **loki-backend** (3 replicas): Handles backend operations (compactor, ruler)

Key features:
- **Storage**: MinIO S3-compatible storage
- **Replication Factor**: 3 (for high availability)
- **Retention**: 336 hours (14 days)
- **Schema**: Multiple schema versions for migration support
- **Ruler**: Remote evaluation mode with Prometheus remote write

### Prometheus Configuration

Prometheus scrapes metrics from:
- Prometheus itself
- Loki components (read, write, backend)
- Promtail
- Custom metrics exporter

### Promtail Configuration

Promtail collects logs from:
- `/var/log/generated-logs.txt` (test log file)
- Extracts JSON fields (`method`, `status`)
- Labels logs with `http_method` and `http_status`
- Sends to Loki via the gateway

### Grafana Configuration

Grafana is pre-configured with:
- **Anonymous access enabled** (no login required)
- **Loki datasource** pre-provisioned
- **Prometheus datasource** pre-provisioned

## 📊 Features

### Log Collection & Aggregation
- **Distributed log collection** via Promtail
- **High availability** with Loki microservices mode
- **Persistent storage** using MinIO S3-compatible storage
- **Log parsing** with JSON extraction and labeling

### Metrics & Monitoring
- **Prometheus metrics** collection from all components
- **Custom metrics exporter** that converts logs to Prometheus metrics
- **Recording rules** for pre-computed metrics
- **Alerting rules** for monitoring log generation

### Visualization
- **Grafana dashboards** for log and metrics visualization
- **Pre-configured datasources** for immediate use
- **LogQL queries** support in Grafana

### High Availability
- **3x replication** for Loki components
- **Load balancing** via Nginx gateway
- **Memberlist** for service discovery
- **WAL (Write-Ahead Log)** enabled for data durability

## 🔍 Usage Examples

### Query Logs in Grafana

1. Open Grafana at http://localhost:3000
2. Go to **Explore** (compass icon)
3. Select **Loki** datasource
4. Try these LogQL queries:

```logql
# All logs
{job="generated-logs"}

# Logs by HTTP method
{job="generated-logs", http_method="GET"}

# Logs with error status codes
{job="generated-logs"} | json | http_status >= 400

# Rate of logs per method
rate({job="generated-logs"}[1m])
```

### Query Metrics in Prometheus

1. Open Prometheus at http://localhost:9090
2. Try these PromQL queries:

```promql
# HTTP requests total
http_requests_total

# Request rate by method
rate(http_requests_total[5m])

# Status code distribution
sum by (status) (rate(http_status_codes[5m]))

# Log generation rate
rate({job="generated-logs"}[1m])
```

### View Generated Logs

The log generator creates JSON-formatted logs with the following structure:
```json
{
  "host": "IP_ADDRESS",
  "user-identifier": "USERNAME",
  "datetime": "TIMESTAMP",
  "method": "HTTP_METHOD",
  "request": "/PATH",
  "protocol": "HTTP_VERSION",
  "status": STATUS_CODE,
  "bytes": BYTES_SENT,
  "referer": "URL"
}
```

## 🛠️ Management Commands

### Start Services
```bash
docker-compose up -d
```

### Stop Services
```bash
docker-compose down
```

### View Logs
```bash
# All services
docker-compose logs -f

# Specific service
docker-compose logs -f loki-read
docker-compose logs -f promtail
```

### Restart a Service
```bash
docker-compose restart <service-name>
```

### Scale Loki Components
```bash
# Scale read replicas
docker-compose up -d --scale loki-read=5

# Scale write replicas
docker-compose up -d --scale loki-write=5
```

### Check Service Status
```bash
docker-compose ps
```

## 📈 Alerting Rules

The project includes sample alerting rules in `rules/docker/rules.yml`:

- **NoGeneratedLogs**: Fires when no logs are generated for 1 minute
- **AlwaysFiring**: Example alert (for testing purposes)

Alerts are evaluated by Loki's ruler and sent to Prometheus via remote write.

## 🔐 Security Notes

⚠️ **This setup is for tutorial/development purposes only!**

For production use, you should:
- Disable anonymous access in Grafana
- Set up proper authentication
- Use secure passwords for MinIO
- Enable TLS/SSL for all services
- Restrict network access
- Remove the log-generator service
- Configure proper retention policies
- Set up backup strategies

## 🐛 Troubleshooting

### Services Not Starting

1. **Check port conflicts**:
   ```bash
   netstat -an | findstr "3000 8081 9090"
   ```

2. **Check Docker resources**:
   ```bash
   docker stats
   ```

3. **View service logs**:
   ```bash
   docker-compose logs <service-name>
   ```

### Loki Not Receiving Logs

1. **Check Promtail status**:
   ```bash
   docker-compose logs promtail
   ```

2. **Verify log file exists**:
   ```bash
   docker-compose exec promtail ls -la /var/log/
   ```

3. **Check Loki gateway**:
   ```bash
   curl http://localhost:8081/ready
   ```

### Grafana Can't Connect to Loki

1. **Verify datasource configuration** in `config/datasources.yaml`
2. **Check Loki gateway** is accessible
3. **Verify tenant ID** matches (`docker` in this setup)

### Prometheus Not Scraping Metrics

1. **Check targets** in Prometheus UI: http://localhost:9090/targets
2. **Verify service discovery** is working
3. **Check network connectivity** between services

## 📚 Additional Resources

- [Loki Documentation](https://grafana.com/docs/loki/latest/)
- [Prometheus Documentation](https://prometheus.io/docs/)
- [Grafana Documentation](https://grafana.com/docs/grafana/latest/)
- [LogQL Query Language](https://grafana.com/docs/loki/latest/logql/)
- [PromQL Query Language](https://prometheus.io/docs/prometheus/latest/querying/basics/)

## 🧪 Testing the Setup

1. **Generate test logs**: The log-generator service automatically creates logs
2. **Query in Grafana**: Use Explore to search logs
3. **View metrics**: Check Prometheus targets and metrics
4. **Test alerts**: Modify rules to trigger alerts
5. **Check storage**: Access MinIO console to see stored data

## 📝 License

This is a tutorial/educational project. Check individual component licenses:
- Loki: AGPL-3.0
- Prometheus: Apache-2.0
- Grafana: AGPL-3.0

## 🤝 Contributing

This is a tutorial repository. Feel free to fork and modify for your own learning purposes!

---

**Happy Monitoring! 📊🔍**

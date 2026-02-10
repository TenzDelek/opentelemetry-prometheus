# OpenTelemetry Collector Demo

This demo shows how to collect **Prometheus-native histograms** exposed at a `/metrics` endpoint and transform the telemetry before sending it to a backend that accepts only OTLP.

## Overview

We demonstrate this by creating a **payment app** (Prometheus server with native histograms enabled). This demo app exposes metrics about itself—including native histograms for memory, CPU, and internal operations—at the `/metrics` endpoint.

Then we set up an **OpenTelemetry Collector** (`otel-collector`) that:

1. **Scrapes metrics** from the payment app every 15 seconds using multiple protocols (PrometheusProto for native histograms, with OpenMetrics and classic Prometheus text as fallbacks)

2. **Transforms the telemetry** by:
   - Adding resource attributes (`deployment.environment: production`, `service.name: payment-service`)
   - Filtering out unwanted metrics (`go_memstats_alloc_bytes`)
   - Enriching datapoints with a collector label (`collector: otel`)
   - Batching for efficient transmission

3. **Exports via OTLP** to Honeycomb (an observability backend that accepts only OTLP format)

## Architecture

```
┌─────────────────┐      ┌──────────────────┐      ┌─────────────┐
│   payment-app   │      │  otel-collector  │      │  Honeycomb  │
│   (Prometheus)  │─────▶│   (transform)    │─────▶│   (OTLP)    │
│  :8080/metrics  │      │                  │      │             │
└─────────────────┘      └──────────────────┘      └─────────────┘
   Native Histograms        Scrape + Process         Visualize
```

## Prerequisites

- Docker and Docker Compose
- Honeycomb account and API key (or any OTLP-compatible backend)

## Quick Start

1. **Clone the repository**

   ```bash
   git clone https://github.com/yourusername/otel-collector-demo.git
   cd otel-collector-demo
   ```

2. **Set your Honeycomb API key**

   ```bash
   export HONEYCOMB_API_KEY=your-api-key
   ```

3. **Start the services**

   ```bash
   docker compose up
   ```

4. **View your metrics** at [ui.honeycomb.io](https://ui.honeycomb.io)

## Configuration

### Collector Configuration (`otel-config.yaml`)

| Component      | Description                                                           |
| -------------- | --------------------------------------------------------------------- |
| **Receiver**   | Prometheus receiver scraping `/metrics` with native histogram support |
| **Processors** | Resource attributes, metric filtering, transformation, batching       |
| **Exporter**   | OTLP exporter sending to Honeycomb                                    |

### Scrape Protocols

The collector is configured to scrape using multiple protocols in order of preference:

1. `PrometheusProto` - Native histograms (protobuf format)
2. `OpenMetricsText1.0.0` - OpenMetrics format
3. `OpenMetricsText0.0.1` - Legacy OpenMetrics
4. `PrometheusText0.0.4` - Classic Prometheus text (fallback)

### Transformations Applied

| Transformation               | Details                                  |
| ---------------------------- | ---------------------------------------- |
| Add `deployment.environment` | Set to `production`                      |
| Add `service.name`           | Set to `payment-service`                 |
| Filter metrics               | Excludes `go_memstats_alloc_bytes`       |
| Add collector label          | Adds `collector: otel` to all datapoints |
| Batch processing             | 1000 metrics per batch, 10s timeout      |

## Files

```
.
├── docker-compose.yaml   # Container orchestration
├── otel-config.yaml      # OpenTelemetry Collector configuration
└── README.md             # This file
```

## Ports

| Service        | Port | Description                 |
| -------------- | ---- | --------------------------- |
| payment-app    | 8080 | Prometheus metrics endpoint |
| otel-collector | 4317 | OTLP gRPC receiver          |
| otel-collector | 4318 | OTLP HTTP receiver          |

## Using a Different Backend

To send metrics to a different OTLP-compatible backend, update the `exporters` section in `otel-config.yaml`:

```yaml
exporters:
  otlp:
    endpoint: "your-backend-endpoint:443"
    headers:
      "authorization": "Bearer ${env:YOUR_API_KEY}"
```

## Troubleshooting

### "Failed to scrape Prometheus endpoint"

This means the collector can't reach the payment app. Ensure both services are running:

```bash
docker compose ps
```

### No data in Honeycomb

1. Verify your API key is set correctly
2. Check collector logs: `docker compose logs otel-collector`
3. Ensure the dataset exists in Honeycomb

## Learn More

- [OpenTelemetry Collector Documentation](https://opentelemetry.io/docs/collector/)
- [Prometheus Native Histograms](https://prometheus.io/docs/concepts/metric_types/#histogram)
- [Honeycomb Documentation](https://docs.honeycomb.io/)

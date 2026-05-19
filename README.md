# MongoDB OpenTelemetry Log Collector

Ansible-based OpenTelemetry Collector deployment for MongoDB environments.

This project installs and configures the OpenTelemetry Collector to collect MongoDB and Linux diagnostic logs and ship them to an OTLP-compatible observability backend such as Grafana Loki, Grafana Cloud, or an OpenTelemetry Gateway.

## What it collects

- MongoDB logs
- mongos logs
- syslog
- kern.log
- dmesg
- MongoDB Automation Agent logs
- basic host filesystem metrics

## Features

- Preserves MongoDB log format
- Adds Linux diagnostic logs to the same observability pipeline
- Uses file storage checkpoints so logs are not re-read after collector restarts
- Parses common log formats into useful attributes
- Supports OpenTelemetry Collector Contrib v0.117.0
- Deployable with Ansible

## Example log output

MongoDB log:

```text
Nov 11 12:44:05 mongo-node-1 mongod: {"t":{"$date":"2025-11-11T12:44:05.650+00:00"},"s":"I","c":"NETWORK","msg":"Connection ended"}
```

Automation Agent log:

```text
Mar 05 17:45:07 automation-agent: AutomationVersion = 13.30.1.9360
```

Kernel log:

```text
Nov 08 03:56:00 mongo-node-1 kernel: loop7: detected capacity change from 0 to 121984
```

## Requirements

- Ansible 2.15+
- Linux target hosts
- `community.hashi_vault` collection if using Vault
- `ansible.posix` collection for ACL management
- Grafana OpenTelemetry Collector Ansible role
- OpenTelemetry Collector Contrib 0.117.0

## Quick start

Clone the repository:

```bash
git clone https://github.com/YOUR_USERNAME/mongodb-otel-log-collector.git
cd mongodb-otel-log-collector
```

Update inventory:

```bash
vi inventory/hosts.ini
```

Update variables:

```bash
vi group_vars/all.yml
```

Run the playbook:

```bash
ansible-playbook -i inventory/hosts.ini playbook.yml
```

## Configuration

Update these values in `group_vars/all.yml`:

```yaml
opentelemetry_endpoint_logs: 'https://your-logs-endpoint.example.com'
opentelemetry_endpoint_metrics: 'https://your-metrics-endpoint.example.com'
opentelemetry_tenant_id: 'example-tenant'
opentelemetry_auth_token: 'CHANGE_ME'
```

Do not commit real tokens, internal endpoints, tenant IDs, or private hostnames.

## Notes

This repo is intended as a reusable example. Adjust file paths, exporters, headers, and authentication for your own environment.

## License

MIT

# Ansible Role: observability_stack

[![CI](https://github.com/denis-volin/ansible-role-observability_stack/actions/workflows/ci.yml/badge.svg)](https://github.com/denis-volin/ansible-role-observability_stack/actions/workflows/ci.yml)

Deploy a single-host Docker Compose observability stack with Prometheus, Alertmanager, Loki, Grafana, cAdvisor, and optional Blackbox Exporter.

The role manages container lifecycle, self-monitoring, config validation, and Grafana provisioning while keeping your application scrape jobs, alerting rules, Blackbox modules, and notification policies as native files in your own repository.

## Overview

- **Dedicated Compose project**: Manages Prometheus, Alertmanager, Loki, Grafana, cAdvisor, and optional Blackbox Exporter in `{{ observability_stack_dir }}/compose.yml` with per-service toggles and `remove_orphans: true` (disabling a service removes its container). Don't share the project directory or `observability_stack_project_name` with other stacks. Persistent data lives under `{{ observability_stack_dir }}/data/`.
- **Loopback-by-default networking**: Every `<service>_bind` variable defaults to `127.0.0.1:<port>`. Set a quoted port (e.g. `"9090"`) to publish on all interfaces, or `""` to skip publishing the port on the host.
- **Native config files & unique basenames**: All file path variables (`scrape_configs`, `rule_files`, `alertmanager_templates`, `blackbox_config`, `blackbox_ca_file`) refer to files on the Ansible controller and are copied by basename — basenames must be unique within each destination directory.
- **Prometheus scrape configs & rules**: Copied verbatim (including Go templates) and listed explicitly in `prometheus.yml`. Removing a file from the list disables it on the next reload, though the old file stays on disk. The role always includes its own self-scrape jobs and `observability_stack.yml` rules (so `observability_stack.yml` is reserved).
- **Alertmanager defaults & secrets**: **The built-in default Alertmanager config discards all notifications.** Provide your own Jinja2 template via `observability_stack_alertmanager_config` for real delivery. Notification templates and secrets are installed under `/etc/alertmanager/<name>` (secrets use mode `0600` and `no_log: true`; `alertmanager.yml` is reserved). Remove retired secret files separately.
- **Optional Blackbox Exporter**: Disabled by default. Enable it with `observability_stack_blackbox_enabled: true` and provide a native modules YAML file via `observability_stack_blackbox_config`. If set, `observability_stack_blackbox_ca_file` is mounted at `/etc/blackbox/certs/ca.crt`. Add probe scrape jobs targeting `blackbox:9115` to `observability_stack_prometheus_scrape_configs`.
- **Grafana provisioning & pinned dashboards**: Automatically provisions Prometheus and Loki datasources and downloads pinned Grafana.com dashboards with optional SHA-256 checksum verification. Admin credentials (`observability_stack_grafana_admin_user` / `password`) are required when Grafana is enabled and only initialize a fresh database.
- **Pre-apply validation & failure behavior**: On a normal run, configs are written to disk and validated via `docker compose config` and ephemeral containers (`promtool`, `amtool`, Loki, Blackbox) before reconciling containers. Grafana provisioning YAML is validated on the controller in both normal and check mode.
  - **Failed validation leaves edited files on disk** with no automatic rollback, and queued handlers will not fire (even with `--force-handlers`). Fix the inputs and re-run; if several services changed before a failure, reload any whose files already match on retry.
- **Reloads, restarts & readiness probes**: After Compose reconciliation succeeds, Ansible flushes all pending handlers (including any queued by earlier roles). Prometheus, Alertmanager, and Blackbox changes trigger HTTP `/-/reload`; Loki and Grafana changes trigger container restarts. Readiness is then verified on the Compose network using `wget` from the Prometheus image — verify scrape targets, rule evaluation, and alert delivery separately.
- **Check mode (`--check --diff`)**: Previews directory, config, and rule changes, and verifies pinned dashboard SHA-256 checksums locally. Compose dry-run runs only when the existing `compose.yml` already matches the template. Check mode skips downloads, container validators, reloads/restarts, and readiness probes. Keep credentials out of custom scrape files when sharing diffs.

## Example

Keep your scrape configs, alerting rules, and Alertmanager templates as native files in your playbook repository, and wire them up in your playbook or inventory.

### `playbook.yml`

```yaml
---
- name: Deploy monitoring stack
  hosts: monitoring
  become: true

  roles:
    - role: denis-volin.observability_stack
      tags: obs
      vars:
        observability_stack_grafana_admin_user: admin
        observability_stack_grafana_admin_password: "{{ vault_grafana_password }}"

        observability_stack_prometheus_scrape_configs:
          - "{{ playbook_dir }}/files/scrape_configs/database.yml"
        observability_stack_prometheus_rule_files:
          - "{{ playbook_dir }}/files/rules/database.yml"

        observability_stack_alertmanager_config: "{{ playbook_dir }}/templates/alertmanager.yml.j2"
        observability_stack_alertmanager_templates:
          - "{{ playbook_dir }}/files/message.tmpl"
        observability_stack_alertmanager_secrets:
          - name: webhook-url
            content: "{{ vault_webhook_url }}"

        # Optional: enable Blackbox Exporter
        # observability_stack_blackbox_enabled: true
        # observability_stack_blackbox_config: "{{ playbook_dir }}/files/blackbox.yml"
        # observability_stack_blackbox_ca_file: "{{ playbook_dir }}/files/internal-ca.crt"
```

### `files/scrape_configs/database.yml`

```yaml
scrape_configs:
  - job_name: database
    static_configs:
      - targets: ["db.example.com:9187"]
        labels:
          service: database
```

### `files/rules/database.yml`

```yaml
groups:
  - name: database
    rules:
      - alert: DatabaseExporterDown
        expr: up{job="database"} == 0
        for: 5m
        labels:
          severity: warning
        annotations:
          summary: "Cannot scrape {{ $labels.instance }}"
```

Preview changes safely before applying:

```bash
ansible-playbook playbook.yml --check --diff
```

## Role Variables

All variables are defined in [defaults/main.yml](defaults/main.yml).

### Project & General

| Variable | Type | Default | Description |
| --- | --- | --- | --- |
| `observability_stack_dir` | string | `/opt/observability-stack` | Absolute path on the host for Compose files, configs, and persistent `data/`. |
| `observability_stack_project_name` | string | `obs` | Lowercase Docker Compose project name. |
| `observability_stack_healthcheck_timeout` | int | `120` | Readiness retry budget per service in seconds. |

### Prometheus & Exporters

| Variable | Type | Default | Description |
| --- | --- | --- | --- |
| `observability_stack_prometheus_enabled` | bool | `true` | Enable Prometheus. |
| `observability_stack_prometheus_image` | string | `prom/prometheus:v3.13.3` | Prometheus container image. |
| `observability_stack_prometheus_bind` | string | `"127.0.0.1:9090"` | Host bind address/port (or `""` to disable publishing). |
| `observability_stack_prometheus_retention` | string | `30d` | TSDB retention period (`--storage.tsdb.retention.time`). |
| `observability_stack_prometheus_scrape_configs` | list | `[]` | Controller paths to native Prometheus scrape config YAML files. |
| `observability_stack_prometheus_rule_files` | list | `[]` | Controller paths to native Prometheus alerting/recording rule YAML files. |
| `observability_stack_node_exporter_enabled` | bool | `true` | Scrape the host Node Exporter from Prometheus. |
| `observability_stack_node_exporter_address` | string | `host.docker.internal:9100` | Address of the host Node Exporter reachable from Docker. |
| `observability_stack_cadvisor_enabled` | bool | `true` | Enable privileged cAdvisor container. |
| `observability_stack_cadvisor_image` | string | `ghcr.io/google/cadvisor:v0.60.6` | cAdvisor container image. |
| `observability_stack_cadvisor_bind` | string | `"127.0.0.1:8080"` | Host bind address/port (or `""` to disable publishing). |

### Alertmanager

| Variable | Type | Default | Description |
| --- | --- | --- | --- |
| `observability_stack_alertmanager_enabled` | bool | `true` | Enable Alertmanager. |
| `observability_stack_alertmanager_image` | string | `prom/alertmanager:v0.34.1` | Alertmanager container image. |
| `observability_stack_alertmanager_bind` | string | `"127.0.0.1:9093"` | Host bind address/port (or `""` to disable publishing). |
| `observability_stack_alertmanager_config` | string | `alertmanager.yml.j2` | Jinja2 template path for `alertmanager.yml` (default discards all alerts). |
| `observability_stack_alertmanager_templates` | list | `[]` | Controller paths to Alertmanager notification `.tmpl` files. |
| `observability_stack_alertmanager_secrets` | list | `[]` | List of secret files written to `/etc/alertmanager/<name>` with mode `0600`. |

Each item in `observability_stack_alertmanager_secrets` supports:

| Key | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | string | *required* | Filename under `/etc/alertmanager/` (no path separators; `alertmanager.yml` is reserved). |
| `content` | string | *required* | Secret content (written with `no_log: true` and `diff: false`). |

### Blackbox Exporter

| Variable | Type | Default | Description |
| --- | --- | --- | --- |
| `observability_stack_blackbox_enabled` | bool | `false` | Enable Blackbox Exporter. |
| `observability_stack_blackbox_image` | string | `quay.io/prometheus/blackbox-exporter:v0.28.0` | Blackbox Exporter container image. |
| `observability_stack_blackbox_bind` | string | `"127.0.0.1:9115"` | Host bind address/port (or `""` to disable publishing). |
| `observability_stack_blackbox_config` | string | `""` | Controller path to a native Blackbox modules YAML file (*required when enabled*). |
| `observability_stack_blackbox_ca_file` | string | `""` | Optional controller path to a CA certificate, mounted at `/etc/blackbox/certs/ca.crt`. |

### Loki

| Variable | Type | Default | Description |
| --- | --- | --- | --- |
| `observability_stack_loki_enabled` | bool | `true` | Enable Loki. |
| `observability_stack_loki_image` | string | `grafana/loki:3.7` | Loki container image. |
| `observability_stack_loki_bind` | string | `"127.0.0.1:3100"` | Host bind address/port (or `""` to disable publishing). |
| `observability_stack_loki_retention` | string | `30d` | Log retention period. |

### Grafana

| Variable | Type | Default | Description |
| --- | --- | --- | --- |
| `observability_stack_grafana_enabled` | bool | `true` | Enable Grafana. |
| `observability_stack_grafana_image` | string | `grafana/grafana:13.2` | Grafana container image. |
| `observability_stack_grafana_bind` | string | `"127.0.0.1:3000"` | Host bind address/port (or `""` to disable publishing). |
| `observability_stack_grafana_admin_user` | string | `""` | Initial Grafana admin username (*required when Grafana is enabled*; applies to fresh DBs only). |
| `observability_stack_grafana_admin_password` | string | `""` | Initial Grafana admin password (*required when Grafana is enabled*; applies to fresh DBs only). |
| `observability_stack_grafana_dashboards` | list | *Node Exporter Full (1860, rev 37)* | Pinned Grafana.com dashboards to download and provision. |

Each item in `observability_stack_grafana_dashboards` supports:

| Key | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | string | *required* | Filename stem (`<name>.json`, letters/digits/underscores/hyphens only). |
| `id` | int | *required* | Positive Grafana.com dashboard ID. |
| `revision` | int | *required* | Positive dashboard revision number. |
| `checksum` | string | — | Optional checksum passed to `get_url` (e.g. `sha256:...`), also used in check mode. |

## Requirements

- **Ansible**: `>= 2.15.0`
- **External collections**: `community.docker >= 3.6.0`
- **Target OS**: Debian 12 (`bookworm`), Debian 13 (`trixie`)
- **Container runtime**: Docker Engine with Compose v2 installed on the target host
- **Privilege escalation**: `become: true`
- **Host prerequisites**:
  - Standard Linux Docker storage paths and `/dev/kmsg` (required by privileged cAdvisor).
  - A separately installed Node Exporter reachable from Docker (default `host.docker.internal:9100`), or set `observability_stack_node_exporter_enabled: false`.

> Keep Docker installation, firewall rules, TLS reverse proxies, and host exporters in your own playbook.

## Installation

Install directly from Ansible Galaxy:

```bash
ansible-galaxy role install denis-volin.observability_stack
ansible-galaxy collection install community.docker
```

Or add them to your `requirements.yml`:

```yaml
roles:
  # From Ansible Galaxy
  - name: denis-volin.observability_stack

  # Or directly from Git (e.g. pinned to a tag or branch)
  # - name: denis-volin.observability_stack
  #   src: https://github.com/denis-volin/ansible-role-observability_stack.git
  #   scm: git
  #   version: v1.0.0

collections:
  - name: community.docker
    version: ">=3.6.0"
```

Then install with:

```bash
ansible-galaxy install -r requirements.yml
```

## License

MIT

## Author Information

Denis Volin (<denis@volin.me>)

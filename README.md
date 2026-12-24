
# Ansible Role: observability_stack

Deploy Prometheus, Alertmanager, Loki, Grafana and cAdvisor on one Docker host.
The role manages service lifecycle, self-monitoring and Grafana provisioning.
Keep application rules, targets, Blackbox modules and notification policy in
the consuming repository as native configuration files.

## Requirements

- Debian 12 or 13 with root access, Docker Engine and Compose v2.
- Ansible Core 2.15+ and `community.docker` 3.6+ on the controller.
- Docker's standard Linux storage paths and `/dev/kmsg` for privileged cAdvisor.
- A separately installed Node Exporter reachable from Docker, or set
  `observability_stack_node_exporter_enabled: false`.

Use a dedicated Compose project. The role removes orphan containers in that
project when services are disabled. Keep firewall, TLS, Docker installation
and host exporters in your playbook.

## Installation

Install from Git using a requirements file. Pin a reviewed commit for production.

```yaml
roles:
  - name: denis-volin.observability_stack
    src: https://github.com/denis-volin/ansible-role-observability_stack.git
    scm: git
    version: main
collections:
  - name: community.docker
    version: ">=3.6.0"
```

```sh
ansible-galaxy install -r requirements.yml
```

## Example playbook

```yaml
---
- name: Deploy monitoring
  hosts: monitoring
  become: true
  roles:
    - role: denis-volin.observability_stack
      tags: obs
      vars:
        observability_stack_grafana_admin_user: admin
        observability_stack_grafana_admin_password: "{{ grafana_password }}"
        observability_stack_prometheus_scrape_configs:
          - "{{ playbook_dir }}/files/scrape_configs/database.yml"
        observability_stack_prometheus_rule_files:
          - "{{ playbook_dir }}/files/rules/database.yml"
        observability_stack_alertmanager_config: "{{ playbook_dir }}/templates/alertmanager.yml.j2"
        observability_stack_alertmanager_templates:
          - "{{ playbook_dir }}/files/message.tmpl"
        observability_stack_alertmanager_secrets:
          - name: webhook-url
            content: "{{ webhook_url }}"
```

All file paths refer to the Ansible controller. The role copies files by
basename. Use unique names within each destination directory.

### Adding an exporter

Add a native scrape file such as `files/scrape_configs/database.yml`.

```yaml
scrape_configs:
  - job_name: database
    static_configs:
      - targets: ["db.example.com:9187"]
        labels:
          service: database
```

Put alerting or recording rules in `files/rules/database.yml`.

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

Select both files in inventory as shown above. The role copies them unchanged,
including Go templates, and lists them explicitly in Prometheus. Removing a
path disables the file on reload and leaves it on disk. The role always includes
its own `observability_stack.yml` rules and self-scrape jobs.

### Alertmanager and Blackbox

**The default Alertmanager receiver discards all notifications.** Provide a
Jinja configuration for delivery. Reference templates and secret files by
their installed paths, for example `/etc/alertmanager/message.tmpl` and
`/etc/alertmanager/webhook-url`. The role copies notification templates verbatim
and writes secrets with mode `0600`. Remove retired credentials separately.

To run Blackbox Exporter, set `observability_stack_blackbox_enabled: true`
and point `observability_stack_blackbox_config` to a native modules file.
The optional `observability_stack_blackbox_ca_file` is mounted at
`/etc/blackbox/certs/ca.crt`. Supply probe jobs in the Prometheus scrape
file list and use `blackbox:9115` as the exporter address.

## Role variables

See [defaults/main.yml](defaults/main.yml) for image versions and all settings.
Variables below share the `observability_stack_` prefix.

| Suffix | Behavior |
| --- | --- |
| `dir`, `project_name` | Default to `/opt/observability-stack` and `obs`. |
| `<service>_enabled`, `<service>_image`, `<service>_bind` | Bind to loopback by default. A quoted port publishes on all interfaces. An empty string disables publication. |
| `prometheus_retention`, `loki_retention` | Both default to 30 days. |
| `node_exporter_address` | Local host exporter, default `host.docker.internal:9100`. |
| `grafana_admin_user`, `grafana_admin_password` | Required when Grafana is enabled. Initialize a fresh database only. |
| `grafana_dashboards` | Dashboard names, IDs, revisions and optional SHA-256 checksums. Defaults to Node Exporter Full revision 37. |
| `healthcheck_timeout` | Readiness retry budget per service in seconds, default 120. |

## Deployment behavior

Run `ansible-playbook monitoring.yml --check --diff` to preview directory,
configuration and rule changes. Check mode compares pinned dashboard checksums
locally. It asks Compose for a dry run only when the installed Compose file
matches the template. It skips downloads, container validators, service changes
and readiness probes. Keep credentials out of custom scrape jobs when sharing diffs.

A normal run writes files directly into the project directory. It validates
Compose and runs promtool, amtool, Loki and Blackbox configuration checks before
reconciling Compose, restarting or reloading services. Grafana provisioning YAML
is checked on the controller in both modes.

**Failed validation leaves the edited files on disk.** Correct the inputs and
rerun before restarting the stack. If several services changed in the failed
run, also reload any whose files already match on retry. Ansible only sees
changes made during the current run. Services that watch files may see edits
immediately. There is no automatic rollback.

Service data lives under `data/`. Ansible flushes pending handlers after
successful Compose reconciliation, including any queued by earlier roles.
Changed Prometheus, Alertmanager and Blackbox files trigger HTTP reloads.
Loki and Grafana changes trigger restarts. Readiness probes use wget in the
Prometheus image on the Compose network. Check targets, rule evaluations and
notification delivery separately.

## License

MIT. Author: denis-volin.

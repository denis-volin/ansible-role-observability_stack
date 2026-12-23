# Ansible Role: observability_stack

Deploy Prometheus, Alertmanager, Loki, Grafana and cAdvisor on one Docker host.
Optionally run Blackbox Exporter for HTTP and mail probes. The role includes
self-monitoring, alert rules, Telegram notifications and Grafana provisioning.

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
        observability_stack_node_targets:
          - web.example.com:9100
        observability_stack_cadvisor_targets:
          - web.example.com:9101
        observability_stack_blackbox_enabled: true
        observability_stack_blackbox_probes:
          - name: http
            module: http_2xx
            targets:
              - https://www.example.com
        observability_stack_telegram_bot_token: "{{ bot_token }}"
        observability_stack_telegram_chat_id: "{{ chat_id }}"
```

Provide secrets through your own encrypted variables. Grafana credentials
initialize a fresh database. Changing them does not reset an existing account.
Without Telegram credentials the default Alertmanager receiver drops all alerts.
With credentials it sends warnings, critical alerts and their resolutions.
Set `observability_stack_telegram_proxy_url` for an optional proxy or
`observability_stack_alertmanager_config` to a controller-side Jinja template
for custom routing.

## Role variables

See [defaults/main.yml](defaults/main.yml) for the full list and image versions.
Variables below share the `observability_stack_` prefix.

| Suffix | Behavior |
| --- | --- |
| `dir`, `project_name` | Default to `/opt/observability-stack` and `obs`. |
| `<service>_enabled`, `<service>_image`, `<service>_bind` | Enable a service, choose its image and set the host address and port. Bindings default to loopback. Use a quoted port alone to publish on all interfaces. Use an empty string to disable publication. |
| `prometheus_retention`, `loki_retention` | Both default to 30 days. |
| `node_exporter_address` | Defaults to `host.docker.internal:9100`. |
| `node_targets`, `cadvisor_targets` | Lists of additional host:port strings. |
| `blackbox_probes` | Each entry creates a one-minute job named `blackbox-<name>`. |
| `blackbox_ca_file` | Controller path to a PEM CA for `http_2xx_ca` and `pveproxy`. |
| `blackbox_extra_modules` | Mapping of additional module names to native Blackbox settings. Use unique names. |
| `rule_groups` | Select `observability_stack`, `node`, `cadvisor` and `blackbox`. Defaults follow enabled services and targets. |
| `prometheus_extra_scrape_configs` | List of native Prometheus job dictionaries with unique job names. |
| `prometheus_extra_rule_files` | Controller paths to rule files with unique YAML basenames. |
| `grafana_dashboards` | List of dashboard names, numeric IDs, revisions and optional checksums. Defaults to Node Exporter Full, revision 37. |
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
and probe settings are checked on the controller in both modes.

**Failed validation leaves the edited files on disk.** Correct the inputs and
rerun before restarting the stack. If several services changed in the failed
run, also reload any whose files already match on retry. Ansible only sees
changes made during the current run. Services that watch files may see edits
immediately. There is no automatic rollback.

Service data lives under `data/`. Prometheus uses an explicit rule list and
inline scrape jobs, so unreferenced files remain inactive. The role leaves old
files on disk, including any retired credentials. Remove those separately when
decommissioning a receiver.

The role reconciles Compose, restarts Loki or Grafana for changed configuration
and checks HTTP readiness from the Compose network using wget in the Prometheus
image. It submits configuration changes to the reload endpoints of Prometheus,
Alertmanager and Blackbox. Process readiness does not guarantee target health or
notification delivery. On a failure after installation, restore the previous
role and inventory revisions and rerun. Persistent data has no automatic rollback.

## License

MIT. Author: denis-volin. The alert rule files retain their upstream references.

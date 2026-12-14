# defit_fleet_policy

Configures Elastic Fleet on the Ludus Elastic VM so that the PHP2Shell challenge VM is monitored,
and renames the Ludus defaults to DEFIT.

The role installs a Python helper on the Elastic VM and runs it. The helper calls the Kibana Fleet API.
It uses only the Python standard library.

- **Version:** 1.1.5
- **Platforms:** Debian bookworm / trixie (the Elastic VM)
- **Minimum Ansible version:** 2.15
- **Requires:** the Ludus Elastic stack (`badsectorlabs.ludus_elastic_container`) already deployed,
  with its `.env` file in `defit_fleet_install_path`

## What it does

1. Copies `files/defit_fleet_policy.py` to `/opt/elastic_container/defit-fleet-policy.py`.
2. Reads `ELASTIC_PASSWORD` from `/opt/elastic_container/.env`. The password is never passed
   on the command line, and it is removed from error messages.
3. **Renames the agent policy** from `Ludus-Agent-Policy` to `DEFIT-Agent-Policy`.
   The policy ID and namespace stay the same.
4. **Adds two integrations** to that policy. Each only applies to Linux hosts whose name contains `php2shell`:
   - `DEFIT-Docker-ECS`: Docker package 2.16.1, collecting container metrics and container logs.
   - `DEFIT-Network-Packet-Capture`: Network Packet Capture package 2.0.0, collecting HTTP traffic
     (full request/response and headers) on the configured ports, plus network flows.
     All other protocols are turned off.
5. **Rebrands the Elastic Defend popups:** in the `elastic-defend-1` integration, it changes the
   10 popup messages that start with `Ludus - ` to start with `DEFIT - ` instead.
6. Reads every change back from Fleet to confirm it was saved.

Running the role again is safe. Settings that already match are left alone, and it reports `changed` only when it actually changed something.

### Safety checks

The helper stops with an error, without making changes, if it finds any of the following:

- zero or more than one agent policy named `Ludus-Agent-Policy` or `DEFIT-Agent-Policy`
- the agent policy is managed by Fleet
- an integration with the same name already belongs to a different agent policy
- a Defend popup message starts with something other than `Ludus - ` or `DEFIT - `

## Variables

| Variable | Default | Description |
|---|---|---|
| `defit_fleet_install_path` | `/opt/elastic_container` | Elastic container directory. The helper is installed here and `.env` is read from here. |
| `defit_fleet_python` | `/usr/bin/python3` | Python interpreter. |
| `defit_fleet_kibana_url` | `https://127.0.0.1:5601` | Kibana URL. |
| `defit_fleet_old_policy_name` | `Ludus-Agent-Policy` | Agent policy to rename. |
| `defit_fleet_policy_name` | `DEFIT-Agent-Policy` | New agent policy name. |
| `defit_fleet_docker_version` | `2.16.1` | Docker integration package version (`auto` uses the installed or latest version). |
| `defit_fleet_network_version` | `2.0.0` | Network Packet Capture package version (`auto` works here too). |
| `defit_fleet_condition` | Linux hosts matching `*php2shell*` | Fleet condition limiting where the two integrations run. |
| `defit_fleet_capture_interface` | `any` | Interface for packet capture. |
| `defit_fleet_http_ports` | `"80"` | Comma-separated HTTP ports to capture. |
| `defit_fleet_verify_tls` | `false` | Verify Kibana's TLS certificate. |
| `defit_fleet_dry_run` | `false` | Only report what would change. |
| `defit_fleet_defend_integration_name` | `elastic-defend-1` | Name of the Elastic Defend integration to rebrand. |

The default package versions were tested on Kibana 9.5.5.

## Example

Run it on the Elastic VM, after the Elastic stack role:

```yaml
roles:
  - badsectorlabs.ludus_elastic_container
  - defit_fleet_policy
role_vars:
  defit_fleet_http_ports: "80,8080"
```

Preview the changes without applying them:

```yaml
role_vars:
  defit_fleet_dry_run: true
```

## Output

The role prints the helper's progress log (lines starting with `[DEFIT]`) and a JSON summary like this:

```json
{"actions": ["rename_policy", "apply_docker", "apply_network_traffic", "update_defend_popups"],
 "changed": true, "policy_id": "...", "policy_name": "DEFIT-Agent-Policy", "would_change": true}
```

## License

MIT
# ludus-goad-roles

Custom Ansible roles for [GOAD](https://github.com/Orange-Cyberdefense/GOAD) ranges deployed with Ludus 2.

The roles cover the extra setup a Hungarian GOAD training range needs:
local time and keyboard on every machine, working DNS on the Kali attacker box,
a vulnerable PHP web challenge, and an Elastic Fleet policy that monitors that challenge.

## Roles

| Role | Runs on | What it does | Version |
|---|---|---|---|
| [`goad_hungarian_locale`](ansible/roles/goad_hungarian_locale/README.md) | Windows, Debian-based Linux | Sets the Budapest timezone and a Hungarian keyboard layout, and enables time sync. It leaves the Windows UI language alone by default. | 1.1.5 |
| [`goad_kali_dns`](ansible/roles/goad_kali_dns/README.md) | Kali Linux | Points DNS at the GOAD domain controllers on the Kali VM's own VLAN, and sets a Hungarian keyboard. | 1.1.5 |
| [`php2shell`](ansible/roles/php2shell/README.md) | Linux with Docker | Builds and runs the PHP 8.4.26 / Apache "NOVA Studio" web challenge container. | 1.1.5 |
| [`defit_fleet_policy`](ansible/roles/defit_fleet_policy/README.md) | Elastic VM | Renames the Fleet agent policy, adds Docker and network-capture integrations for the PHP2Shell VM, and rebrands the Elastic Defend popups. | 1.1.5 |

Each role's version is in the `VERSION` file in its folder.

## Installation

Install every role from this repository as a Ludus source as described in the Documentation.

> Run `ludus ansible role list` as the deploying user to see which copy is installed.

## Repository layout

```text
README.md
ansible/roles/
  goad_hungarian_locale/
  goad_kali_dns/
  php2shell/
  defit_fleet_policy/
```

## Testing status

Only static YAML/Jinja checks have been run on these roles.

## License

MIT
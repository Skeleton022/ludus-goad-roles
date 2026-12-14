# goad_kali_dns

Makes a Kali VM in a GOAD range use the GOAD domain controllers for DNS,
and sets a Hungarian keyboard layout.

The DNS servers are not hard-coded. The role takes the first three octets of the Kali VM's
IPv4 address and adds the last octets you configure. This lets the same role work in
every range and VLAN.

- **Version:** 1.1.5
- **Platforms:** Debian family (Kali)
- **Minimum Ansible version:** 2.14

## What it does

### DNS

1. Checks that the host is Debian-family and has a default IPv4 address.
2. Builds the DNS server list. For a Kali VM at `10.2.10.99`, with the default variables, it is:
   - `10.2.10.10` and `10.2.10.11`, the GOAD domain controllers
   - `10.2.10.254`, the router, used as a fallback
3. Applies the DNS servers and the search domains (`sevenkingdoms.local`, `north.sevenkingdoms.local`, `essos.local`):
   - **If NetworkManager manages the interface:** it updates the active connection
     (`ipv4.ignore-auto-dns yes`, `ipv4.dns`, `ipv4.dns-search`) and runs `nmcli connection up` again.
   - **If it doesn't:** it installs `/usr/local/sbin/goad-kali-dns-apply` and the
     `goad-kali-dns.service` systemd oneshot. The service writes `/etc/resolv.conf` at every boot.

### Keyboard

1. Writes `/etc/default/keyboard` and runs `setupcon` if that file changed.
2. Writes `/etc/X11/xorg.conf.d/00-goad-keyboard.conf` and `/etc/X11/Xsession.d/90goad-hungarian-keyboard`.
3. Runs `setxkbmap` in X sessions that are already open, so the new layout applies without a new login.

## Variables

| Variable | Default | Description |
|---|---|---|
| `goad_kali_dns_interface` | default IPv4 interface, or `eth0` | Interface to configure. |
| `goad_kali_dns_server_last_octets` | `[10, 11]` | Last octets of the DNS servers in the Kali VM's `/24`. |
| `goad_kali_dns_include_router_fallback` | `true` | Add the router as the last DNS server. |
| `goad_kali_dns_router_last_octet` | `254` | Last octet of the router. |
| `goad_kali_dns_search_domains` | GOAD's three domains | DNS search domains. |
| `goad_kali_keyboard_layout` | `hu` | XKB layout. |
| `goad_kali_keyboard_model` | `pc105` | XKB model. |

## Example

```yaml
roles:
  - goad_kali_dns
role_vars:
  goad_kali_dns_include_router_fallback: false
```

## Verifying

```bash
cat /etc/resolv.conf
nmcli device show eth0 | grep -i dns     # NetworkManager setups
systemctl status goad-kali-dns.service   # setups without NetworkManager
nslookup kingslanding.sevenkingdoms.local
setxkbmap -query
```

## Limitations

- The role assumes the domain controllers are in the same `/24` as the Kali VM. Check this
  against your range layout.
- With NetworkManager, every run modifies and reactivates the connection. This can briefly
  drop the network, including the Ansible connection.
- Without NetworkManager, `/etc/resolv.conf` is overwritten directly. Check first if another
  service (for example `systemd-resolved` or `resolvconf`) manages that file.

## License

MIT
unbound
=======

This role configures `unbound` on Debian servers. While most roles do not install recommended packages by default, this role does install the recommended `dns-root-data` package, which contains trust anchors for root servers.

Requirements
------------

None

Role Variables
--------------

| Name | Type | Description |
| --- | --- | --- |
| `unbound_conf` | String | If present, the contents of this variable are copied to the configuration file at `/etc/unbound/unbound.conf`. If absent, the current file is not modified. |
| `unbound_conf_d` | Mapping | If present, each key in this mapping is used as a file name to create a file in `/etc/unbound/unbound.conf.d` while the value is used as file content. Unknown files are removed from the directory. If absent, the directory is not modified. |
| `unbound_defaults` | String | If present, the contents of this variable are copied to `/etc/default/unbound`. If absent, the current file is not modified. |
| `unbound_systemd_override` | String | If present, the contents of this variable are copied to `/etc/systemd/system/unbound.service.d/override.conf` to override or add settings to the systemd service unit running `unbound`. If absent, the drop-in directory `/etc/systemd/system/unbound.service.d` is removed. |

Dependencies
------------

None

Example Playbook
----------------

```yml
- hosts: servers
  gather_facts: false
  roles:
    - puetzp.debian.unbound
```

Example variables
-----------------

```yml
# host_vars/dns.internal.yml
---
unbound_conf: |
  include-toplevel: "/etc/unbound/unbound.conf.d/*.conf"

unbound_conf_d:
  custom.conf: |
    server:
      interface: {{ ipv4_address }}
      do-ip4: yes
      do-ip6: no
      tcp-upstream: yes
      access-control: 192.168.122.1/32 allow
      use-syslog: no
      log-queries: yes
      log-replies: yes
      log-servfail: yes
      auto-trust-anchor-file: "/var/lib/unbound/root.key"
      tls-system-cert: yes
      do-not-query-localhost: no
    forward-zone:
      name: .
      forward-addr: 9.9.9.9#dns.quad9.net
      forward-addr: 149.112.112.112#dns.quad9.net
      forward-tls-upstream: yes
```


Links
-----

- [unbound(8)](https://manpages.debian.org/latest/unbound/unbound.8.en.html)
- [Documentation](https://unbound.docs.nlnetlabs.nl/en/latest/)

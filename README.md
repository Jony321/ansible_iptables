sbog/iptables
=============

Role to install and configure iptables (vendored fork with external SNAT support).

#### Requirements

Ansible 2.9

#### Role Variables

```yaml
iptables:
  # Enable whole role
  enabled: yes
  # Flush all rules before adding role ones
  flush_all: yes
  # Allow NTP
  ntp_allowed: yes
  # List of allowed TCP ports
  default_allowed_tcp_ports: [22, 80, 443]
  group_allowed_tcp_ports: []
  host_allowed_tcp_ports: []
  # List of allowed UDP ports
  default_allowed_udp_ports: []
  group_allowed_udp_ports: []
  host_allowed_udp_ports: []
  # Any raw rules can be added
  default_raw_rules: []
  raw_rules: []
  # Deny all which were not explicitly allowed
  deny_all_unallowed: yes
  # Allow ICMP
  icmp_allowed: yes
```

#### External SNAT (optional)

SNAT for virtual machines behind an external gateway. Disabled by default
(opt-in). When enabled, the role deploys the netfilter-persistent plugin
`20-external-snat`, which keeps the nat chain `EXTERNAL_SNAT` (one SNAT rule per
external IP plus a fallback) and a single jump from `POSTROUTING`. The plugin is
idempotent and re-applies SNAT on `save`/`start`/`flush`, so SNAT survives
`flush_all: yes` and reboot.

```yaml
# Enable external SNAT (default: false)
external_snat_enabled: true

# nat chain that holds the SNAT rules
external_snat_chain: EXTERNAL_SNAT

# First VM host octet used by the first chunk (.10 stays for the fallback)
external_snat_chunk_start: 11

# Number of VM IPs per external IP (chunk size); override per host if needed
external_snat_vms_per_ip: 5

# Provided by the external gateway role / host_vars:
external_interface: enp1s0f0
external_ip: [203.0.113.10, 203.0.113.11]
external_subnet_mask: 28
external_gateway: 203.0.113.1
external_vm_private_subnet: 198.51.100.0/24
external_vm_private_gateway: 198.51.100.1
```

Preconditions are asserted before any change: non-empty interface, valid IPv4
`external_ip` list, `external_subnet_mask` 0-32, `/24` VM subnet with the
gateway inside it, chunk range not exceeding `.254`, and the interface present
in `ansible_interfaces` (run the external gateway role / `netplan apply` first).

The plugin also removes the legacy `20-foreign-snat` plugin and legacy inline
`SNAT Chunk` / `SNAT Fallback` rules from `POSTROUTING`.

#### Dependencies

None

#### Example Playbook

```yaml
- name: Run and configure Iptables
  hosts: all
  remote_user: root

  roles:
    - iptables
```

#### License

Apache 2.0

#### Author Information

Stanislaw Bogatkin (https://sbog.ru), fork maintained by Jony321

# HPC lab: param.com

Satej Rajendra Chougule

A step-by-step build of a small HPC lab on Ubuntu virtual machines. This page is the summary; detailed guides are linked from it.

## Progress

| # | Topic | Status | Guide |
|---|---|---|---|
| 1 | DNS server (BIND9, split-horizon) | Built | [DNS server setup](dns-server-setup.md) |
| 2 | Internet access for host-only storage | Working; final firewall rules to verify | [Internet access](internet-access-host-only.md) |
| 3 | NTP (time synchronisation) | Server set up, client reaching it; upstream not syncing | [NTP setup](ntp-server-setup.md) |
| 4 | Storage server (LVM and NFS) | Exported; mounts and client access to verify | [Storage setup](storage-server-setup.md) |
| 5 | LDAP (OpenLDAP and LAM) | Users and groups done; TLS, client and backup pending | [LDAP setup](ldap-server-setup.md) |
| 6 | Monitoring (Prometheus and Grafana) | Working; alerting pending | [Monitoring setup](monitoring-setup.md) |

## Network

| Host | IP | Role |
|---|---|---|
| head | 192.168.100.128 (internal), 192.168.110.128 (external) | DNS server and gateway |
| storage | 192.168.100.20 | Storage (NFS) |
| ldap | 192.168.100.30 | Directory server |
| monitor | 192.168.100.40 | Prometheus and Grafana |

```mermaid
flowchart LR
  S["storage .100.20"] --> H["head: DNS, NAT, firewall"]
  L["ldap .100.30"] -->|DNS| H
  H --> N["VMware NAT .110.2"] --> I["Internet"]
```

## 1. DNS server

BIND9 on `head` serves `param.com`. Internal clients see all hosts and can resolve internet names. External clients see only `head`. Unresolved names are forwarded to 192.168.110.2.

```bash
sudo named-checkconf -z
dig @192.168.100.128 storage.param.com +short
```

## 2. Internet access

`head` routes traffic for the host-only storage server using IP forwarding, a UFW route rule and NAT (masquerading). Storage uses 192.168.100.128 as gateway and DNS.

```bash
ip route          # on storage
sudo apt update
```

## 3. NTP

chrony on `head` serves time to 192.168.100.0/24, so cluster clocks agree. The upstream servers are not reachable yet, so `head` uses its own clock (stratum 10).

```bash
chronyc sources -v
chronyc tracking
```

## 4. Storage server

LVM volume group `nfs-vg` provides three logical volumes, shared over NFS.

| Volume | Size | Share | Use |
|---|---|---|---|
| home-nfs | 10 GiB | /exports/home | Home directories |
| project-data | 10 GiB | /exports/project | Project space |
| opt-nfs | 4 GiB | /exports/opt | Shared software |

```bash
sudo lvs
sudo exportfs -v
```

## 5. LDAP

OpenLDAP on `ldap.param.com` (base DN `dc=param,dc=com`), managed with LDAP Account Manager. It has `ou=People` for users and `ou=group` for groups. The server is host-only, so the web page is reached through an SSH tunnel:

```bash
ssh -L 8080:192.168.100.30:80 satej@192.168.110.128
```

Then open http://localhost:8080/lam/.

## 6. Monitoring

`monitor` collects metrics with Prometheus from node_exporter on each machine and shows them in Grafana. See the guide for setup and load tests.

## Next

- NTP: find a reachable upstream server
- Verify NFS mounts and client access
- LDAP: TLS, client login and backup

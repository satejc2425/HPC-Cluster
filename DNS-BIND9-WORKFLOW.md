# Split-Horizon DNS Server using BIND9

A DNS server for an HPC cluster lab (`param.com`) built with **BIND9** on Ubuntu. One server gives **different answers to different clients**: cluster users see every host, outside users see only the head node.

## 1. Project goals

| Goal | How it is met |
|---|---|
| Name resolution for all cluster nodes | Internal forward and reverse zones |
| Hide internal hosts from outside | Separate external view with one record |
| Internet lookups for cluster nodes | Recursion + forwarders in the internal view only |
| Safe public-facing behaviour | No recursion, no zone transfers, rate limiting, hidden version for external clients |
| Slurm needs working hostnames | `master1` and `master2` (Slurm controllers) resolve on every node |

## 2. Network and hosts

| Name | IP | Role |
|---|---|---|
| head | 192.168.100.128 (internal), 192.168.110.5 (external) | Head node and DNS server |
| master1 | 192.168.100.50 | Slurm controller (primary) |
| master2 | 192.168.100.60 | Slurm controller (backup) |
| storage | 192.168.100.20 | Storage / NFS |
| compute-01 to compute-03 | 192.168.100.101 to .103 | Compute nodes |
| login | 192.168.110.22 | Login / gateway |

Aliases: `submit` is a CNAME for `login`, `nfs` is a CNAME for `storage`.

> Adjust the IPs to match your own lab. They are examples taken from my class notes and diagram.

## 3. Repository structure

```
bind/
  named.conf                 # entry point, includes the 3 files below
  named.conf.acl             # client groups (who is "internal")
  named.conf.options         # global server settings
  named.conf.local           # views and zone declarations
  zones/
    internal/
      db.param.com.internal        # name -> IP (all hosts)
      db.192.168.100.internal      # IP -> name (cluster network)
      db.192.168.110.internal      # IP -> name (login network)
    external/
      db.param.com.external        # name -> IP (head only)
docs/
  dns_workflow.drawio        # editable diagram
```

Install location on the server: copy `bind/*` into `/etc/bind/`.

## 4. Detailed workflow

### 4.1 Big picture

```mermaid
flowchart TD
  A["Client query"] --> B["named listening on 192.168.100.128"]
  B --> C{"Client IP in internal-network?"}
  C -- "Yes" --> D["View internal: recursion yes"]
  C -- "No" --> E["View external: recursion no"]
  D --> F["zones/internal files"]
  E --> G["zones/external file"]
  D -. "internet names" .-> H["Forwarders 8.8.8.8, 1.1.1.1"]
  F --> I["Answer: all cluster hosts"]
  G --> J["Answer: head only"]
```

### 4.2 Phase 1: server startup

This happens once, when `named` starts or restarts.

```mermaid
flowchart TD
  S1["systemctl start named"] --> S2["Read /etc/bind/named.conf"]
  S2 --> S3["Include named.conf.acl: define internal-network, external-clients"]
  S3 --> S4["Include named.conf.options: listen-on, forwarders, rate-limit"]
  S4 --> S5["Include named.conf.local: create views"]
  S5 --> S6["Load every zone file inside its view"]
  S6 --> S7{"Syntax and zone data valid?"}
  S7 -- "No" --> S8["Zone not loaded, error in journalctl"]
  S7 -- "Yes" --> S9["Listen on port 53 UDP and TCP"]
```

1. `named` reads `named.conf`, which only contains three `include` lines.
2. The ACL file is read first, because later files refer to its names.
3. The options file sets global behaviour (listening IPs, forwarders, security limits).
4. The local file builds the two views and attaches zone files to each.
5. Each zone file is parsed. A missing file or syntax error stops that zone from loading, and queries for it fail.
6. The server starts listening on `127.0.0.1`, `192.168.100.128` and `192.168.110.128`, port 53.

### 4.3 Phase 2: handling a query

Every query goes through the same five checks.

| Step | What BIND checks | Where it is set |
|---|---|---|
| 1. Receive | Which IP and port did the packet arrive on? | `listen-on` in `named.conf.options` |
| 2. Pick view | Does the source IP match `internal-network`? | `match-clients` in `named.conf.local`, ACL in `named.conf.acl` |
| 3. Find zone | Is the name inside a zone that this view owns? | `zone` blocks inside the view |
| 4. Look up record | Is there a matching A, PTR or CNAME record? | Zone files in `/etc/bind/zones/` |
| 5. Reply or forward | Found: answer. Not found: NXDOMAIN, forward, or refuse | `recursion`, `forwarders` |

```mermaid
sequenceDiagram
  participant C as Internal client
  participant N as named
  participant V as View internal
  participant Z as db.param.com.internal
  C->>N: master1.param.com A?
  N->>N: Source 192.168.100.x matches internal-network
  N->>V: Use view internal
  V->>Z: Look up master1
  Z-->>V: 192.168.100.50
  V-->>C: Answer 192.168.100.50
```

### 4.4 Scenario walk-throughs

**A. Internal user asks for a cluster host** (`dig master1.param.com`)
1. Source IP `192.168.100.x` matches `internal-network`, so the internal view is used.
2. `master1.param.com` belongs to zone `param.com`, owned by this view.
3. `db.param.com.internal` has `master1 IN A 192.168.100.50`.
4. Reply: `192.168.100.50`.

**B. Internal user asks for an IP lookup** (`dig -x 192.168.100.50`)
1. The IP is reversed into `50.100.168.192.in-addr.arpa`.
2. It falls inside zone `100.168.192.in-addr.arpa`.
3. `db.192.168.100.internal` has `50 IN PTR master1.param.com.`.
4. Reply: `master1.param.com.`.

**C. Internal user asks for an internet name** (`dig google.com`)
1. Internal view is selected.
2. `google.com` is not in any local zone.
3. Recursion is allowed for `internal-network`, so BIND asks the forwarders `8.8.8.8` or `1.1.1.1`.
4. The answer is returned to the client and cached for its TTL.

**D. External user asks for the head node** (`dig head.param.com`)
1. Source IP is not in `internal-network`, so the external view is used.
2. `db.param.com.external` has `head IN A 192.168.110.5`.
3. Reply: `192.168.110.5`.

**E. External user asks for an internal host** (`dig master1.param.com`)
1. External view is used, and its `param.com` zone has no `master1` record.
2. Because the server is authoritative for `param.com`, it answers `NXDOMAIN`.
3. Nothing about the internal network is revealed.

**F. External user asks for an internet name** (`dig google.com`)
1. External view has `recursion no`.
2. `google.com` is not in its zones, so the server answers `REFUSED`.

### 4.5 Phase 3: changing a record

```mermaid
flowchart LR
  U1["Edit zone file"] --> U2["Increase serial"]
  U2 --> U3["named-checkzone"]
  U3 --> U4["sudo rndc reload"]
  U4 --> U5["dig to verify"]
```

1. Edit the right zone file. For a new host, add an A record and a PTR record, in the internal files.
2. Increase the serial (`2026122101` to `2026122102`).
3. Check with `named-checkzone`, then `named-checkconf -z`.
4. Reload with `sudo rndc reload`. A full restart is not needed.
5. Verify with `dig` from both an internal and an external client.

### 4.6 Phase 4: how a cluster node uses the server

1. The node's network settings point DNS to `192.168.100.128` and set the search domain `param.com`.
2. A command such as `ssh compute-01` or Slurm looking up `master1` asks the system resolver.
3. The resolver sends the query to `192.168.100.128` (Phase 2, scenario A).
4. Short names work because the search domain turns `master1` into `master1.param.com`.

### 4.7 Phase 5: deployment workflow (used for this project)

1. Design: diagram of networks, hosts and which clients see what.
2. Write config files and zone files.
3. Install BIND9 and copy files into `/etc/bind/`.
4. Validate with `named-checkconf -z`. Fix errors before restarting.
5. Restart `named`, open port 53 in the firewall.
6. Point nodes to the DNS server.
7. Test internal and external results with `dig`.

## 5. Configuration files explained

### `named.conf.acl`
Gives names to groups of clients so the rest of the config reads clearly.
```
acl "internal-network" { 127.0.0.1; 192.168.100.0/24; };
acl "external-clients" { any; };
```

### `named.conf.options`
Server-wide behaviour.

| Setting | Purpose |
|---|---|
| `directory "/var/cache/bind"` | Working directory |
| `listen-on` | IPs the server answers on |
| `allow-transfer { none; }` | No zone copies: only one DNS server exists |
| `forwarders` | Upstream resolvers for internet names |
| `dnssec-validation auto` | Verifies signed answers from the internet |
| `rate-limit` | Limits repeated identical responses, reducing DNS amplification abuse |
| `version "not disclosed"` | Hides the BIND version from scanners |

### `named.conf.local`
Declares the two views. Once any `view` is used, **every** zone must be inside a view, so the built-in zones (`named.conf.default-zones`) are included inside the internal view.

### Zone files
- **SOA**: zone authority record (primary server, admin email, serial, refresh, retry, expire, negative TTL).
- **NS**: the authoritative name server (`head.param.com.`).
- **A**: name to IPv4 address.
- **PTR**: IP back to name (reverse zones).
- **CNAME**: alias to another name.

The serial (`2026122101`) uses `YYYYMMDDnn`. **Increase it after every edit.**

## 6. Setup

```bash
sudo apt install -y bind9 bind9-utils dnsutils
sudo cp /etc/bind/named.conf /etc/bind/named.conf.bak
sudo cp -r bind/* /etc/bind/
sudo named-checkconf -z
sudo systemctl restart named
sudo ufw allow 53        # if UFW is enabled
```

Client side (NetworkManager):
```bash
sudo nmcli con mod <connection> ipv4.dns 192.168.100.128 ipv4.dns-search param.com ipv4.ignore-auto-dns yes
sudo nmcli con up <connection>
```

## 7. Testing

```bash
dig @192.168.100.128 master1.param.com +short     # 192.168.100.50
dig @192.168.100.128 -x 192.168.100.60 +short     # master2.param.com.
dig @192.168.100.128 google.com +short            # works via forwarders
dig @192.168.110.128 head.param.com +short        # from external side
dig @192.168.110.128 master1.param.com            # status: NXDOMAIN
```

Useful tools: `named-checkconf -z`, `named-checkzone <zone> <file>`, `rndc reload`, `journalctl -u named`.

## 8. Troubleshooting (problems met while building this)

| Symptom | Cause | Fix |
|---|---|---|
| `file not found` for a zone | Typo in the `file` path inside `named.conf.local` (stray characters added by the editor) | Correct the path to match the real filename |
| `zone ... not loaded due to errors` | Syntax error in the zone file | Run `named-checkzone` and read the line number |
| Names resolve with `.param.com.param.com` | Missing trailing dot in a zone file | End full names with `.` |
| Changes not seen | Serial not increased | Increase serial, then `rndc reload` |
| External client gets internal data | View order wrong or client IP in `internal-network` | Keep external view last, check ACL |
| `CNAME and other data` error | Alias used on a name that already has an A record | Remove the extra record |

## 9. Security notes

- Split horizon hides records in DNS only. It does **not** block network access, so keep firewall rules.
- External view: `recursion no` prevents the server being used as an open resolver.
- `allow-transfer { none; }` stops zone data being copied.
- Possible hardening: restrict `listen-on`, enable query logging, add TSIG for any future secondary server.

## 10. Role in the Slurm cluster

Slurm uses hostnames in `slurm.conf` (`SlurmctldHost`, `NodeName`). DNS gives every node one consistent mapping. With controllers `master1` and `master2`, the config lists both:
```
SlurmctldHost=master1
SlurmctldHost=master2
```
Failover also needs shared state (`StateSaveLocation` on shared storage). DNS only provides the names.

## 11. Future improvements

- Secondary DNS server (`type slave`) for redundancy
- DNSSEC signing of `param.com`
- Dynamic DNS updates from DHCP
- Monitoring and query logging

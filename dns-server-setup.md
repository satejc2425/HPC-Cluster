# Split-horizon DNS server with BIND9 (param.com lab)

Satej Rajendra Chougule

Follow the steps in order. Each one says why you do it and how to check it.

## What you will learn

- **DNS** turns names such as `storage.param.com` into IP addresses. It uses port 53.
- An **authoritative** server holds the official records for a zone. A **recursive** server finds answers for clients. A **forwarding** server passes questions to another server. Our BIND server does all three.
- **Split-horizon DNS** gives different answers depending on who asks. Internal clients see every host. External clients see only `head`.

| Record | Meaning |
|---|---|
| SOA | Primary server, admin contact, serial and timers for a zone |
| NS | Name server of the zone |
| A | Name to IPv4 address |
| PTR | IPv4 address to name |
| CNAME | Alias for another name |

## Lab network

| Host | IP | Role |
|---|---|---|
| head (ens38) | 192.168.100.128 | DNS server, internal side |
| head (ens37) | 192.168.110.128 | DNS server, external side |
| VMware NAT | 192.168.110.2 | Gateway of head and DNS forwarder |
| storage | 192.168.100.20 | Storage server |
| ldap | 192.168.100.30 | LDAP server |
| master1, master2 | 192.168.100.50, .60 | Slurm controllers |
| compute-01 to 03 | 192.168.100.101 to .103 | Compute nodes |
| login | 192.168.110.22 | Login node |

Interface names and IPs differ between machines. Check yours with `ip -br a`.

## How a query is handled

```mermaid
flowchart TD
  Q["Client query"] --> C{"Source in internal-network?"}
  C -->|Yes| I["Internal view: all hosts, recursion yes"]
  C -->|No| E["External view: head only, recursion no"]
  I -->|Internet names| F["Forwarder 192.168.110.2"]
```

## Step 1: install BIND9

```bash
sudo apt update
sudo apt install -y bind9 bind9-utils dnsutils
sudo mkdir -p /etc/bind/zones/internal /etc/bind/zones/external
sudo cp /etc/bind/named.conf /etc/bind/named.conf.bak
```

**Why:** `bind9` is the server, `dnsutils` gives you `dig` to test it. The backup lets you undo mistakes.

## Step 2: main configuration

`/etc/bind/named.conf`

```
include "/etc/bind/named.conf.acl";
include "/etc/bind/named.conf.options";
include "/etc/bind/named.conf.local";
```

**Why:** splitting the settings keeps each file short. The ACL file comes first because later files use its names.

## Step 3: define who is internal

`/etc/bind/named.conf.acl`

```
acl "internal-network" { 127.0.0.1; 192.168.100.0/24; 192.168.110.128; };
acl "external-clients" { any; };
```

**Why:** an ACL is a named list of client addresses. `192.168.110.128` is listed so head gets the internal view on either of its IPs.

## Step 4: global options

`/etc/bind/named.conf.options`

```
options {
    directory "/var/cache/bind";
    listen-on { 127.0.0.1; 192.168.100.128; 192.168.110.128; };
    listen-on-v6 { none; };
    allow-query { any; };
    allow-transfer { none; };
    forwarders { 192.168.110.2; };
    forward only;
    dnssec-validation no;
    rate-limit { responses-per-second 50; window 5; };
    version "not disclosed";
};
```

| Setting | Why |
|---|---|
| listen-on | Addresses the server answers on |
| allow-transfer none | Stops others copying your host list |
| forwarders, forward only | Internet names go to VMware NAT, because our network blocks Google DNS |
| dnssec-validation no | Avoids upstream failures, but removes that security check |
| rate-limit | Slows floods of repeated responses |
| version | Hides the BIND version |

## Step 5: create the two views

`/etc/bind/named.conf.local`

```
view "internal" {
    match-destinations { 127.0.0.1; 192.168.100.128; };
    match-clients { "internal-network"; };
    recursion yes;
    allow-recursion { "internal-network"; };

    zone "param.com" { type master; file "/etc/bind/zones/internal/db.param.com.internal"; };
    zone "100.168.192.in-addr.arpa" { type master; file "/etc/bind/zones/internal/db.192.168.100.internal"; };
    zone "110.168.192.in-addr.arpa" { type master; file "/etc/bind/zones/internal/db.192.168.110.internal"; };

    include "/etc/bind/named.conf.default-zones";
};

view "external" {
    match-destinations { 192.168.110.128; };
    match-clients { "external-clients"; };
    recursion no;

    zone "param.com" { type master; file "/etc/bind/zones/external/db.param.com.external"; };
};
```

**Why:** BIND uses the first view that matches, so the catch-all external view must be last. Once you use views, every zone must be inside one.

## Step 6: write the zone files

A **forward zone** maps names to IPs. A **reverse zone** (`in-addr.arpa`) maps IPs to names. A full name must end with a dot.

`/etc/bind/zones/internal/db.param.com.internal`

```
$TTL 86400
@   IN  SOA head.param.com. admin.param.com. (
        2026122801 3600 1800 604800 86400 )
@   IN  NS  head.param.com.

@           IN A 192.168.100.128
head        IN A 192.168.100.128
storage     IN A 192.168.100.20
ldap        IN A 192.168.100.30
master1     IN A 192.168.100.50
master2     IN A 192.168.100.60
compute-01  IN A 192.168.100.101
compute-02  IN A 192.168.100.102
compute-03  IN A 192.168.100.103
login       IN A 192.168.110.22
submit      IN CNAME login
nfs         IN CNAME storage
```

`/etc/bind/zones/internal/db.192.168.100.internal`

```
$TTL 86400
@   IN  SOA head.param.com. admin.param.com. (
        2026122801 3600 1800 604800 86400 )
@   IN  NS  head.param.com.

128  IN PTR head.param.com.
20   IN PTR storage.param.com.
30   IN PTR ldap.param.com.
50   IN PTR master1.param.com.
60   IN PTR master2.param.com.
101  IN PTR compute-01.param.com.
102  IN PTR compute-02.param.com.
103  IN PTR compute-03.param.com.
```

`/etc/bind/zones/internal/db.192.168.110.internal`

```
$TTL 86400
@   IN  SOA head.param.com. admin.param.com. (
        2026122801 3600 1800 604800 86400 )
@   IN  NS  head.param.com.

22  IN PTR login.param.com.
```

`/etc/bind/zones/external/db.param.com.external`

```
$TTL 86400
@   IN  SOA head.param.com. admin.param.com. (
        2026122801 3600 1800 604800 86400 )
@   IN  NS  head.param.com.

head  IN A 192.168.110.128
```

**Why:** the external zone has one record, so outsiders learn nothing about the internal hosts.

## Step 7: check and start

```bash
sudo named-checkconf -z
sudo systemctl restart named
sudo systemctl status named
```

**Why:** `named-checkconf -z` finds typing errors and loads every zone before you restart. Fix every error it reports.

If UFW is enabled, allow DNS:

```bash
sudo ufw allow 53
```

## Step 8: point clients to the server

Set each client's DNS to `192.168.100.128` and the search domain to `param.com`. With NetworkManager:

```bash
nmcli -f NAME,DEVICE con show --active
sudo nmcli con mod "PROFILE" ipv4.dns 192.168.100.128 ipv4.dns-search param.com ipv4.ignore-auto-dns yes
sudo nmcli con up "PROFILE"
```

**Why:** the search domain turns the short name `storage` into `storage.param.com`.

## Step 9: test

Internal client:

```bash
dig @192.168.100.128 storage.param.com +short    # 192.168.100.20
dig @192.168.100.128 -x 192.168.100.60 +short    # master2.param.com.
dig @192.168.100.128 google.com +short           # public IP addresses
```

External client:

```bash
dig @192.168.110.128 head.param.com +short       # 192.168.110.128
dig @192.168.110.128 master1.param.com           # status: NXDOMAIN
dig @192.168.110.128 google.com                  # status: REFUSED
```

## Adding a record later

1. Add the A record in the forward zone and the PTR record in the reverse zone.
2. Increase the serial (format `YYYYMMDDnn`) in each file you changed.
3. Run `sudo named-checkconf -z`, then `sudo rndc reload`.
4. Test with `dig`.

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| file not found | Wrong `file` path | Match the real filename |
| Zone not loaded | Syntax error | `named-checkzone param.com <file>` |
| `.param.com.param.com` | Missing trailing dot | End full names with `.` |
| SERVFAIL for internet names | Forwarder not answering | Check `forwarders` |
| External client sees internal data | View order or ACL wrong | Keep the external view last |
| `CNAME and other data` | Alias on a name with other records | Remove the extra record |

Logs: `journalctl -u named`

Split-horizon hides names, not machines, so keep firewall rules as well.

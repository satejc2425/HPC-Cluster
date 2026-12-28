# HPC lab: split-horizon DNS and storage internet access

Satej Rajendra Chougule · PRN 260840127022 · as of 23 December 2026

## 1. Objective and status

Build one BIND9 DNS server for `param.com`, then give the host-only storage server internet access through it without exposing storage to the external network.

This project covers Linux networking and system administration on Ubuntu virtual machines:

- **DNS:** BIND9 with split-horizon views, forward and reverse zones, and a forwarder
- **Networking:** routing, masquerading and firewall rules that give one host-only server internet access
- **Storage:** LVM logical volumes and NFS exports
- **Troubleshooting:** name resolution, forwarder and default route faults

Sections 2 to 4 and 18 describe the build. Sections 5 to 7 cover faults and verification. Sections 8 onwards give concepts and reference material, with storage in section 18.

The DNS, routing and internet access results are confirmed. Storage volume mounts and NFS client access have not yet been verified.

| Item | Status |
| --- | --- |
| Split-horizon DNS files | Written |
| Internal lookup of `storage.param.com` | Confirmed |
| IP forwarding on head | Confirmed |
| NAT on head (first tested with 192.168.100.0/24) | Confirmed (packets counted) |
| Forwarder change to 192.168.110.2 | Confirmed (google.com resolves from storage) |
| UFW rules, storage-only NAT | To verify |
| Default route on storage | **Confirmed** |
| `apt update` on storage | **Working** through head |

## 2. Network

| Machine | Interface | IP | Role |
| --- | --- | --- | --- |
| head | ens38 | 192.168.100.128 | Internal side: DNS and gateway |
| head | ens37 | 192.168.110.128 | External side |
| storage | host-only | 192.168.100.20 | Storage server (NFS) |
| VMware NAT |  | 192.168.110.2 | Head’s gateway and DNS forwarder |

Both machines run Ubuntu.

Other names in the zone:

| Name | IP |
| --- | --- |
| master1 (Slurm controller) | 192.168.100.50 |
| master2 (Slurm controller) | 192.168.100.60 |
| compute-01 to compute-03 | 192.168.100.101 to 103 |
| login | 192.168.110.22 |

Aliases: `submit` points to `login`, `nfs` points to `storage`.

## 3. DNS server

Internal clients see every host and can look up internet names. External clients see only `head` and get no recursion.

```bash
sudo apt install -y bind9 bind9-utils dnsutils
```

### named.conf

```
include "/etc/bind/named.conf.acl";
include "/etc/bind/named.conf.options";
include "/etc/bind/named.conf.local";
```

### named.conf.acl (updated)

`192.168.110.128` is added so that head itself gets the internal view on either of its IPs.

```
acl "internal-network" { 127.0.0.1; 192.168.100.0/24; 192.168.110.128; };
acl "external-clients" { any; };
```

### named.conf.options (updated)

The organization firewall blocks Google DNS, so BIND forwards to VMware NAT. DNSSEC validation is off to avoid upstream failures, which also removes that security check.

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

### named.conf.local

Recursion is controlled inside each view. The external view must stay last.

```
view "internal" {
    match-clients { "internal-network"; };
    recursion yes;
    allow-recursion { "internal-network"; };

    zone "param.com" { type master; file "/etc/bind/zones/internal/db.param.com.internal"; };
    zone "100.168.192.in-addr.arpa" { type master; file "/etc/bind/zones/internal/db.192.168.100.internal"; };
    zone "110.168.192.in-addr.arpa" { type master; file "/etc/bind/zones/internal/db.192.168.110.internal"; };

    include "/etc/bind/named.conf.default-zones";
};

view "external" {
    match-clients { "external-clients"; };
    recursion no;

    zone "param.com" { type master; file "/etc/bind/zones/external/db.param.com.external"; };
};
```

### Zone files

Every zone file starts with this header. Increase the serial after each edit.

```
$TTL 86400
@   IN  SOA head.param.com. admin.param.com. (
        2026122301 3600 1800 604800 86400 )
@   IN  NS  head.param.com.
```

`zones/internal/db.param.com.internal`

```
@           IN A 192.168.100.128
head        IN A 192.168.100.128
master1     IN A 192.168.100.50
master2     IN A 192.168.100.60
storage     IN A 192.168.100.20
compute-01  IN A 192.168.100.101
compute-02  IN A 192.168.100.102
compute-03  IN A 192.168.100.103
login       IN A 192.168.110.22
submit      IN CNAME login
nfs         IN CNAME storage
```

`zones/internal/db.192.168.100.internal`

```
128  IN PTR head.param.com.
50   IN PTR master1.param.com.
60   IN PTR master2.param.com.
20   IN PTR storage.param.com.
101  IN PTR compute-01.param.com.
102  IN PTR compute-02.param.com.
103  IN PTR compute-03.param.com.
```

`zones/internal/db.192.168.110.internal`

```
22   IN PTR login.param.com.
```

`zones/external/db.param.com.external` (the earlier file had 192.168.110.5; head’s actual address is .128)

```
head  IN A 192.168.110.128
```

### Apply

```bash
sudo named-checkconf -z
sudo systemctl restart named
```

### Head’s own resolver

`/etc/resolv.conf` (may be rewritten after a reboot or network restart):

```
search param.com
nameserver 192.168.100.128
nameserver 192.168.110.128
```

## 4. Internet access for storage

**Internet access is for the storage server only (`192.168.100.20`).** Head’s NAT rule and UFW route rule both name this one address, and no broader forwarding rule should remain. Other internal hosts can still use head for DNS.

### Routing on head

```bash
echo "net.ipv4.ip_forward=1" | sudo tee /etc/sysctl.d/99-forward.conf
sudo sysctl --system
```

### NAT on head

Keep exactly one `*nat` block, after the existing `COMMIT` in `/etc/ufw/before.rules`. This version allows only storage.

```
COMMIT
*nat
:POSTROUTING ACCEPT [0:0]
-F POSTROUTING
-A POSTROUTING -s 192.168.100.20/32 -o ens37 -j MASQUERADE
COMMIT
```

### Firewall on head

```bash
sudo ufw allow OpenSSH
sudo ufw allow in on ens38 from 192.168.100.0/24
sudo ufw allow in on ens37 to any port 53
sudo ufw route allow in on ens38 out on ens37 from 192.168.100.20
sudo ufw enable
sudo ufw reload
```

If the broader forwarding rule was added earlier, remove it:

```bash
sudo ufw route delete allow in on ens38 out on ens37
```

The `ens37` port 53 rule lets outside clients use the external view. Skip it if none need to.

### Storage server

Find the active profile, then save the settings on it.

```bash
nmcli -f NAME,DEVICE con show --active
sudo nmcli con mod "PROFILE" ipv4.method manual ipv4.addresses 192.168.100.20/24 ipv4.gateway 192.168.100.128 ipv4.dns 192.168.100.128 ipv4.dns-search param.com
sudo nmcli con up "PROFILE"
ip route
```

Expected: `default via 192.168.100.128`.

## 5. Troubleshooting

| Symptom | Cause | Fix |
| --- | --- | --- |
| `ping storage` fails, `nslookup` works | External DNS IP listed first | Put 192.168.100.128 first |
| SERVFAIL for internet names | Forwarders 8.8.8.8 and 1.1.1.1 timing out | Forward to 192.168.110.2 |
| Recursion not available on 192.168.110.128 | Head matched the external view | Add the IP to the internal ACL |
| Three identical MASQUERADE rules | NAT rules re-added on reload | One block with `-F POSTROUTING` |
| Network is unreachable on storage | No default route | Set the gateway on the active profile |

## 6. Verification

On head:

```bash
dig @192.168.100.128 google.com +short
dig @192.168.110.128 storage.param.com +short
sudo ufw status verbose
sudo iptables -t nat -L POSTROUTING -n -v
```

On storage:

```bash
ip route
ping -c 2 192.168.100.128
nslookup google.com
sudo apt update
```

## 7. Result

Storage has internet access through head. Its default route is `192.168.100.128` on `ens33`, saved in the profile `Ethernet connection 1`. `ping` to head, `nslookup google.com` and `sudo apt update` all work from storage.

## 8. Theory and concepts

### 8.1 What DNS does

The Domain Name System translates names such as `storage.param.com` into IP addresses, so people and programs need not remember numbers. It is a distributed hierarchy: root servers point to top-level domains such as `.com`, which point to the servers responsible for each domain. DNS uses port 53, over UDP for most queries and TCP for large replies and zone transfers.

### 8.2 Kinds of DNS server

- **Authoritative:** holds the official records for a zone. Your server is authoritative for `param.com`.
- **Recursive:** finds the complete answer on the client’s behalf and caches it for the record’s TTL (time to live).
- **Forwarding:** passes queries it cannot answer to another server. `forward only` means it never tries the root servers itself.

One BIND server can do all three.

### 8.3 Zones and records

A zone is the part of the namespace a server manages. A forward zone maps names to addresses, and a reverse zone (`in-addr.arpa`) maps addresses to names.

| Record | Meaning |
| --- | --- |
| SOA | Start of authority: primary server, admin contact, serial and timers |
| NS | Name server for the zone |
| A | Name to IPv4 address |
| PTR | IPv4 address to name |
| CNAME | Alias for another name |

The serial number marks the zone’s version. Secondary servers use it to detect changes, so it is good practice to increase it after every edit.

### 8.4 The client resolver

`/etc/resolv.conf` lists the name servers and the search domain, which turns `storage` into `storage.param.com`. Servers are tried in order. A later one is used when an earlier one fails to respond or returns certain errors, not to get a second opinion on a valid answer. Tools such as `dig` and `nslookup` query DNS directly, while `ping` and `apt` use the system resolver, so their results can differ.

### 8.5 Split-horizon DNS, views and ACLs

Split-horizon DNS gives different answers to the same question depending on who asks. An ACL names a group of client addresses, and a view binds such a group to its own zones and recursion rules. BIND uses the first view that matches, so the catch-all external view comes last.

### 8.6 DNS security

- Refusing recursion to outsiders prevents an open resolver, which attackers can abuse for amplification attacks.
- Blocking zone transfers stops others copying your host list.
- Rate limiting slows floods of repeated responses.
- DNSSEC uses digital signatures to check that answers are genuine. It is turned off here for compatibility.

### 8.7 Subnets and the default gateway

In `192.168.100.20/24`, the first 24 bits identify the network. Hosts in the same subnet talk directly. Anything else goes to the default gateway, which must itself be in the sender’s subnet. Without a default route, Linux reports “Network is unreachable”.

### 8.8 VMware network types

- **Host-only:** a private network among the virtual machines and the host, with no internet access of its own.
- **NAT:** virtual machines reach outside networks through the host’s address.

### 8.9 IP forwarding and NAT

By default Linux does not pass packets from one interface to another. `net.ipv4.ip_forward=1` makes it act as a router.

Source NAT, here called masquerading, replaces storage’s private address with the gateway’s external address as packets leave. Connection tracking remembers each flow so replies return to the right machine.

### 8.10 Firewall

UFW is a front end to the Linux packet filter. **Input** rules cover traffic addressed to head, **forward** (route) rules cover traffic passing through it, and the **NAT table** rewrites addresses. NAT alone is not a security boundary: the firewall rules decide what is allowed.

### 8.11 NetworkManager and netplan

Netplan is Ubuntu’s YAML layer for network settings. It hands them to a backend, either NetworkManager or systemd-networkd. `nmcli` changes saved in a connection profile persist after reboot, while `ip route add` lasts only until the network restarts.

### 8.12 How it fits together

```mermaid
flowchart LR
  S["storage 192.168.100.20"] -->|DNS query| H["head: BIND"]
  H -->|forward| F["192.168.110.2"]
  S -->|other traffic| G["head: routing, firewall, NAT"]
  G --> F
  F --> I["Internet"]
```

## 9. Masquerading in detail

Masquerading is a form of source NAT (SNAT). As a packet leaves the gateway, its private source address is replaced with the address of the outgoing interface. Outside networks have no route back to `192.168.100.20`, so without this the replies would not return.

### 9.1 Packet journey

| Stage | Source | Destination |
| --- | --- | --- |
| storage sends to head | 192.168.100.20 | Internet server |
| head sends out of ens37 | 192.168.110.128 | Internet server |
| reply reaches head | Internet server | 192.168.110.128 |
| head delivers to storage | Internet server | 192.168.100.20 |

VMware NAT then translates `192.168.110.128` once more to reach the outside network.

Head records each connection in its connection tracking table, including ports, and uses that to reverse the translation for replies.

### 9.2 The rule, part by part

`-A POSTROUTING -s 192.168.100.20/32 -o ens37 -j MASQUERADE`

| Part | Meaning |
| --- | --- |
| `*nat` | The table that rewrites addresses |
| `-F POSTROUTING` | Clear the chain first, preventing duplicates |
| `-A POSTROUTING` | Add to the chain applied after routing, just before a packet leaves |
| `-s 192.168.100.20/32` | Only packets from this one address |
| `-o ens37` | Only packets leaving by the external interface |
| `-j MASQUERADE` | Replace the source with that interface’s address |
| `COMMIT` | Apply the table |

`-F POSTROUTING` also removes any other rule in that chain, such as one added by Docker or virtualization software.

### 9.3 MASQUERADE and SNAT

`SNAT` writes a fixed address into the rule. `MASQUERADE` reads the interface’s current address, which suits interfaces that get it by DHCP.

The packet counter counts the first packet of each new connection, not all traffic.

### 9.4 What it does not do

It does not forward packets (that needs `ip_forward`), permit them (that needs a UFW route rule), or publish storage to outsiders (that would need destination NAT, which is not configured).

## 10. Command reference

| Command | Purpose |
| --- | --- |
| `ip -br a` | Interfaces and addresses |
| `ip route` | Routing table and default gateway |
| `ping` | Basic reachability |
| `nslookup`, `dig`, `host` | Query DNS directly |
| `getent hosts` | Lookup through the system resolver |
| `nmcli`, `nmtui` | Manage NetworkManager profiles |
| `netplan try` | Test settings, reverting if not confirmed |
| `sysctl --system` | Load kernel settings |
| `ufw`, `iptables -t nat -L -n -v` | Firewall and NAT rules |
| `named-checkconf`, `journalctl -u named` | Check BIND and read its logs |
| `tee -a` | Append to a file as root |

## 11. Error reference

| Message | Meaning |
| --- | --- |
| Temporary failure in name resolution | The system resolver got no usable answer |
| Recursion not available | That server or view will not look up the name for you |
| SERVFAIL | The server tried and failed, here because forwarders timed out |
| NXDOMAIN | The name does not exist in that view or domain |
| REFUSED | Policy does not allow the query |
| Network is unreachable | No route to the destination |
| apt: no longer has a Release file | Follows from the failed connection above |

## 12. Operational notes

- IPv6 “unreachable” lines from `apt` are expected here, as only IPv4 is routed.
- An organization web proxy may be required even when DNS and NAT work.
- `ip route add` and `ip route replace` are temporary. A saved NetworkManager profile or netplan file is permanent.
- Set the gateway on the profile that is active on the interface, and use one configuration method.
- Change network settings from the VMware console to avoid losing SSH access.
- Storage gets no second (NAT or bridged) adapter and no port forwarding. Keep a firewall on it too.
- Head’s default gateway is 192.168.110.2 on ens37. ens38 has none. Gateways do not go in `/etc/resolv.conf`.

## 13. Project goals and file layout

| Goal | How it is met |
| --- | --- |
| Name resolution for all cluster nodes | Internal forward and reverse zones |
| Hide internal hosts from outside | External view with one record |
| Internet lookups for cluster nodes | Recursion and forwarder in the internal view only |
| Safe behaviour toward outsiders | No recursion, no zone transfers, rate limiting, hidden version |
| Working hostnames for Slurm | `master1` and `master2` resolve on internal nodes |

The files in `bind/` are copied into `/etc/bind/`.

```
bind/
  named.conf
  named.conf.acl
  named.conf.options
  named.conf.local
  zones/internal/db.param.com.internal
  zones/internal/db.192.168.100.internal
  zones/internal/db.192.168.110.internal
  zones/external/db.param.com.external
docs/
  dns_workflow.drawio
  dns-overview-README.md
```

First installation:

```bash
sudo cp /etc/bind/named.conf /etc/bind/named.conf.bak
sudo cp -r bind/* /etc/bind/
sudo named-checkconf -z
sudo systemctl restart named
```

## 14. Workflows

### 14.1 Split-horizon diagram

```mermaid
flowchart TD
  I["Internal client 192.168.100.0/24"] --> N["named on head"]
  E["External client"] --> N
  N --> C{"Source in internal-network?"}
  C -->|Yes| VI["Internal view, recursion yes"]
  C -->|No| VE["External view, recursion no"]
  VI --> ZI["Internal zones: all hosts"]
  VE --> ZE["External zone: head only"]
  VI -->|Internet names| F["Forwarder 192.168.110.2"]
```

### 14.2 Server startup

1. `named` reads `named.conf`.
2. The ACL file defines the client groups.
3. The options file sets listening addresses, forwarder and limits.
4. The local file creates the views.
5. Each zone file is loaded. A zone with errors is not served.
6. The server listens on port 53.

### 14.3 Handling a query

| Step | Check | Set in |
| --- | --- | --- |
| Receive | Address and port | `listen-on` |
| Pick view | Client source address | `match-clients` and ACL |
| Find zone | Does the view own the name? | `zone` blocks |
| Look up | A, PTR or CNAME record | Zone files |
| Reply | Answer, NXDOMAIN, forward or refuse | `recursion`, `forwarders` |

### 14.4 Walk-throughs

| Query | From | Result |
| --- | --- | --- |
| `master1.param.com` | Internal | 192.168.100.50 |
| Reverse of 192.168.100.50 | Internal | `master1.param.com.` |
| `google.com` | Internal | Forwarded, then cached |
| `head.param.com` | External | 192.168.110.128 |
| `master1.param.com` | External | NXDOMAIN |
| `google.com` | External | REFUSED |

### 14.5 Adding or changing a record

1. Edit the zone file. A new internal host needs both an A and a PTR record.
2. Increase the serial, written as `YYYYMMDDnn`.
3. Run `named-checkzone <zone> <file>` and `named-checkconf -z`.
4. Run `sudo rndc reload`.
5. Test with `dig` from inside and outside.

### 14.6 How a node uses the server

The node points its DNS to `192.168.100.128` with search domain `param.com`. A command such as `ssh compute-01` asks the system resolver, which queries head for `compute-01.param.com`.

### 14.7 Deployment order

Design the network, write the files, install BIND, validate, restart, open port 53, point the clients at the server, then test.

## 15. DNS troubleshooting

| Symptom | Cause | Fix |
| --- | --- | --- |
| Zone `file not found` | Typo in the `file` path | Match the real filename |
| Zone not loaded due to errors | Zone syntax error | Run `named-checkzone` |
| `.param.com.param.com` | Missing trailing dot | End full names with `.` |
| Changes not seen on secondary or cached client | Serial not increased, or cached answer | Increase serial, reload, wait for TTL |
| External client sees internal data | View order or ACL wrong | Keep external view last |
| `CNAME and other data` | Alias on a name that has other records | Remove the extra record |

## 16. Role in the Slurm cluster

Slurm refers to controllers and nodes by hostname, for example:

```
SlurmctldHost=master1
SlurmctldHost=master2
```

Controller failover also needs a shared `StateSaveLocation`. DNS only supplies the names.

## 17. Security notes and future improvements

Split horizon hides names, not machines, so firewall rules are still needed. Possible next steps:

- Secondary DNS server for redundancy
- DNSSEC signing of `param.com`
- Dynamic DNS updates from DHCP
- Query logging and monitoring
- Narrower `listen-on` and `allow-query`, and TSIG if a secondary is added

## 18. Storage server: LVM and NFS

The storage server provides home, project and shared software directories over NFS.

### 18.1 Concepts

LVM combines physical volumes into a volume group, which is divided into resizable logical volumes. NFS shares directories over the network so clients use them like local folders.

### 18.2 Volume layout

Volume group `nfs-vg` has three physical volumes and just under 25 GiB.

| Logical volume | Size | Intended mount point | Purpose |
| --- | --- | --- | --- |
| home-nfs | 10 GiB | /exports/home | User home directories |
| project-data | 10 GiB | /exports/project | Project space |
| opt-nfs | 4 GiB | /exports/opt | Shared software |

`opt-nfs` was removed and recreated at a smaller size. `lvremove` destroys the data on a volume.

```bash
sudo lvremove /dev/nfs-vg/opt-nfs
sudo lvcreate -l 1280 -n project-data nfs-vg
sudo lvcreate -l 512 -n opt-nfs nfs-vg
sudo lvs
sudo vgs
```

The `-l` option counts extents, here 8 MiB each.

### LVM setup step by step

The disk names `/dev/sdb`, `/dev/sdc` and `/dev/sdd` are examples. Identify the real empty disks first, because `pvcreate` on the wrong disk can destroy data. The original creation output was not recorded, so these are the standard steps for this layout.

**1. Identify the disks**

```bash
lsblk -f
sudo fdisk -l
sudo apt install -y lvm2
```

**2. Create physical volumes**

```bash
sudo pvcreate /dev/sdb /dev/sdc /dev/sdd
sudo pvs
sudo pvdisplay
```

**3. Create the volume group**

`-s 8M` sets the extent size used in this lab.

```bash
sudo vgcreate -s 8M nfs-vg /dev/sdb /dev/sdc /dev/sdd
sudo vgs
sudo vgdisplay nfs-vg
```

**4. Create logical volumes**

```bash
sudo lvcreate -L 10G -n home-nfs nfs-vg
sudo lvcreate -l 1280 -n project-data nfs-vg
sudo lvcreate -l 512 -n opt-nfs nfs-vg
sudo lvs
sudo lvdisplay nfs-vg
```

`-L` takes a size, while `-l` takes a number of extents.

**5. Extend a volume (when needed)**

`-r` grows the filesystem along with the volume.

```bash
sudo lvextend -r -L +2G /dev/nfs-vg/project-data
```

To add another disk to the group:

```bash
sudo pvcreate /dev/sde
sudo vgextend nfs-vg /dev/sde
```

**6. Remove (destroys data)**

Unmount and remove the matching `/etc/fstab` and export entries first.

```bash
sudo umount /exports/opt
sudo lvremove /dev/nfs-vg/opt-nfs
```

`vgremove` deletes a whole group and `pvremove` clears the LVM label from a disk.

### 18.3 Filesystems and mounting (not yet verified)

Check for existing filesystems and mounts first. `mkfs` erases data, so use it only on a volume with no filesystem.

```bash
findmnt -R /exports
sudo blkid /dev/nfs-vg/*
sudo mkfs.ext4 /dev/nfs-vg/<volume>
```

Entries for `/etc/fstab`:

```
/dev/nfs-vg/home-nfs      /exports/home     ext4  defaults  0  2
/dev/nfs-vg/project-data  /exports/project  ext4  defaults  0  2
/dev/nfs-vg/opt-nfs       /exports/opt      ext4  defaults  0  2
```

```bash
sudo systemctl daemon-reload
sudo mount -a
df -h /exports/*
```

### 18.4 NFS server setup

```bash
sudo apt install -y nfs-kernel-server
sudo mkdir -p /exports/{home,project,opt}
sudo chown nobody:nogroup /exports
```

`/etc/idmapd.conf`, with the same domain on clients:

```
[General]
Domain = param.com
```

### The idmapd.conf file explained

NFSv4 names file owners as `user@domain`, such as `satej@param.com`. `idmapd` translates these names to and from local users. Lines starting with `#` are ignored, so the built-in default applies.

| Line | State | Reason |
| --- | --- | --- |
| `[General]` | Active | Section that holds `Domain` |
| `#Verbosity = 0` | Commented | Default logging is enough; raise it for debugging |
| `Domain = param.com` | Active | Server and clients must match |
| `[Mapping]` | Active | Section for fallback accounts |
| `#Nobody-User = nobody` | Commented | Default on Ubuntu |
| `#Nobody-Group = nogroup` | Commented | Default on Ubuntu |

The domain is normally taken from the full hostname. Setting it explicitly avoids mismatches, which can show files as owned by `nobody:nogroup`.

With `sec=sys`, permissions are checked by numeric UID and GID, so each user needs the same numbers on every machine. Check with `id satej`.

After editing, restart the services on the server:

```bash
sudo systemctl restart nfs-idmapd nfs-server
```

On each client, set the same domain and clear cached names with `sudo nfsidmap -c`.

`/etc/exports` as configured:

```
/exports *(ro,fsid=0,no_subtree_check)
/exports/home compute-*(rw,sync,no_subtree_check,no_root_squash,fsid=1)
/exports/project 192.168.100.0/24(rw,async,no_subtree_check,no_root_squash,fsid=2)
/exports/opt 192.168.100.0/24(ro,sync,no_subtree_check,root_squash,fsid=3)
```

| Option | Meaning |
| --- | --- |
| rw / ro | Read-write or read-only |
| sync / async | Reply after or before data reaches disk; async risks loss in a crash |
| root\_squash | Client root is mapped to an unprivileged user |
| no\_root\_squash | Client root keeps root rights |
| fsid=0 | NFSv4 root export |
| no\_subtree\_check | Skips subtree checking |

### 18.5 Service and verification

```bash
sudo exportfs -av
sudo systemctl enable nfs-kernel-server
sudo systemctl restart nfs-kernel-server
sudo exportfs -v
sudo cat /proc/fs/nfsd/threads
```

The service reports `active (exited)`, which is normal, with 8 threads. All four paths are exported.

### 18.6 Hardening and client access (planned)

- Limit `/exports` to `192.168.100.0/24` instead of `*`.
- Use `compute-*.param.com` for the home export.
- Use `root_squash` unless a client needs root access.

A client would mount a share as follows. This has not been tested.

```bash
sudo apt install -y nfs-common
sudo mount -t nfs4 storage.param.com:/project /mnt
```

### 18.7 Functions and data flow

The storage server is the shared disk for the cluster.

| Share | Planned access | Use |
| --- | --- | --- |
| /exports/home | Compute nodes, read-write | Same home directory on every node |
| /exports/project | Internal subnet, read-write | Shared job input and output |
| /exports/opt | Internal subnet, read-only | Software shared by all nodes |

LVM provides the volumes, filesystems are mounted under `/exports`, and NFS shares them. A client mounts a share over port 2049. The server checks the client’s address and the user’s UID and GID. File traffic stays on the internal subnet and does not pass through head.

Limits of this design: no backup, no failover and no per-user quotas. Each volume has its own size limit.

### 18.8 Remaining setup steps (planned)

1. Format empty volumes, mount them and verify (18.3).
2. Set directory permissions after mounting.

```bash
sudo chmod 755 /exports/home /exports/opt
sudo groupadd -g 3000 project
sudo chgrp project /exports/project
sudo chmod 2775 /exports/project
sudo usermod -aG project satej
```

3. Create users and the `project` group with matching UID and GID on all machines, then home directories.

```bash
sudo install -d -o satej -g satej -m 700 /exports/home/satej
```

4. Apply the tighter exports (18.6) and run `sudo exportfs -rav`.
5. Enable the firewall on storage.

```bash
sudo ufw allow from 192.168.100.0/24 to any port 22 proto tcp
sudo ufw allow from 192.168.100.0/24 to any port 2049 proto tcp
sudo ufw enable
```

6. Check time synchronization with `timedatectl`.
7. Mount from a compute node and write a test file as a `project` group member.

```bash
sudo apt install -y nfs-common
sudo mkdir -p /mnt/project
sudo mount -t nfs4 storage.param.com:/project /mnt/project
touch /mnt/project/test.txt
```

Client `/etc/fstab` entry:

```
storage.param.com:/project  /mnt/project  nfs4  defaults,_netdev  0  0
```

8. Reboot both machines and recheck.
9. Add backups and disk space monitoring.

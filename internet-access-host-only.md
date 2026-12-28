# Internet access for a host-only server (param.com lab)

Satej Rajendra Chougule

The storage server sits on a host-only network with no internet. Here `head` acts as its router, without connecting storage to the external network.

Complete [dns-server-setup.md](dns-server-setup.md) first.

## What you will learn

- A **host-only** network connects virtual machines to each other and the host, with no internet of its own.
- A **default gateway** is where a machine sends traffic for other networks.
- **IP forwarding** lets Linux pass packets from one interface to another.
- **NAT (masquerading)** replaces a private source address with the gateway's address, so replies can come back.

## Network

| Machine | Interface | IP | Role |
|---|---|---|---|
| head | ens38 | 192.168.100.128 | Internal side: gateway and DNS |
| head | ens37 | 192.168.110.128 | External side, gateway 192.168.110.2 |
| storage | ens33 | 192.168.100.20 | Host-only server |

```mermaid
flowchart LR
  S["storage .100.20"] --> H["head: forwarding, firewall, NAT"]
  H --> N["VMware NAT .110.2"]
  N --> I["Internet"]
```

Check your own interface names with `ip -br a` and replace them where needed. Work from the VMware console, so a network mistake can't cut off your only session.

## Step 1: enable forwarding (on head)

```bash
echo "net.ipv4.ip_forward=1" | sudo tee /etc/sysctl.d/99-forward.conf
sudo sysctl --system
sysctl net.ipv4.ip_forward
```

**Why:** by default Linux drops packets meant for other machines. The last command should show `= 1`.

## Step 2: add the NAT rule (on head)

Edit `/etc/ufw/before.rules`. After the existing `COMMIT` at the end, add:

```
*nat
:POSTROUTING ACCEPT [0:0]
-F POSTROUTING
-A POSTROUTING -s 192.168.100.20/32 -o ens37 -j MASQUERADE
COMMIT
```

| Part | Meaning |
|---|---|
| `*nat` | The table that rewrites addresses |
| `-F POSTROUTING` | Clears the chain first, so reloads don't create duplicates |
| `-s 192.168.100.20/32` | Only storage |
| `-o ens37` | Only traffic leaving by the external interface |
| `-j MASQUERADE` | Replace the source with that interface's address |

**Note:** `-F` also removes other rules in this chain, such as Docker's.

## Step 3: set the firewall (on head)

```bash
sudo ufw allow OpenSSH
sudo ufw allow in on ens38 from 192.168.100.0/24
sudo ufw allow in on ens37 to any port 53
sudo ufw route allow in on ens38 out on ens37 from 192.168.100.20
sudo ufw enable
sudo ufw reload
```

**Why:** NAT only rewrites addresses. The `route allow` rule is what permits storage's traffic to pass through head. Allow SSH before enabling UFW. The port 53 rule on ens37 is only needed if outside clients use your DNS.

## Step 4: set gateway and DNS (on storage)

With NetworkManager:

```bash
nmcli -f NAME,DEVICE con show --active
sudo nmcli con mod "PROFILE" ipv4.method manual ipv4.addresses 192.168.100.20/24 ipv4.gateway 192.168.100.128 ipv4.dns 192.168.100.128 ipv4.dns-search param.com
sudo nmcli con up "PROFILE"
ip route
```

Replace `PROFILE` with the name from the first command. You should see `default via 192.168.100.128`.

If your server uses netplan instead, put this in your existing file in `/etc/netplan/`, then run `sudo netplan apply`:

```yaml
network:
  version: 2
  ethernets:
    ens33:
      dhcp4: false
      addresses: [192.168.100.20/24]
      routes:
        - to: default
          via: 192.168.100.128
      nameservers:
        addresses: [192.168.100.128]
        search: [param.com]
```

Use one method, not both.

## Step 5: test

On storage, in this order, so you know which layer fails:

```bash
ip route                      # default route exists
ping -c 2 192.168.100.128     # head is reachable
ping -c 2 8.8.8.8             # routing and NAT (ping may be blocked by your network)
nslookup google.com           # DNS
sudo apt update               # real download
```

On head:

```bash
sudo ufw status verbose
sudo iptables -t nat -L POSTROUTING -n -v    # packet counter rises
```

## Giving another host-only server access

For example, the LDAP server at 192.168.100.30. On head, add a second line under the storage rule in `before.rules`:

```
-A POSTROUTING -s 192.168.100.30/32 -o ens37 -j MASQUERADE
```

Then run:

```bash
sudo ufw route allow in on ens38 out on ens37 from 192.168.100.30
sudo ufw reload
```

Set that server's gateway and DNS to 192.168.100.128, as in step 4.

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| Network is unreachable | No default route | Set the gateway on the active profile |
| Head reachable, no internet | Forwarding, NAT or route rule missing | Recheck steps 1 to 3 |
| SERVFAIL for internet names | Forwarder not answering | Forward to 192.168.110.2 in BIND |
| `ping storage` fails, `nslookup` works | External DNS IP listed first | Put 192.168.100.128 first |
| Several identical NAT rules | Rules re-added on reload | One `*nat` block with `-F POSTROUTING` |

## Lab status

Confirmed on 23 December 2026: IP forwarding, storage's default route, DNS lookups and `apt update` from storage. The final storage-only UFW and NAT rules still need verification. The netplan option and the second-server example have not been tested.

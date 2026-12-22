# HPC-Cluster
Building cluster Step by Step
# DNS in the HPC Cluster

The cluster uses a **BIND9 DNS server** for its domain `param.com`. It lets every node reach the others by name (for example `master1` or `compute-01`) instead of remembering IP addresses. This matters for Slurm, which refers to controllers and compute nodes by hostname[cite: 2].

## Why DNS is used here

- **Consistent names:** every node resolves the same hostnames to the same IPs.
- **Slurm support:** controllers (`master1`, `master2`) and compute nodes are found by name.
- **Access control:** outside users can see only the head node, not the internal cluster[cite: 2].

## Split-horizon DNS

One DNS server gives **different answers depending on who asks**[cite: 2].

| Client | What it can resolve | Internet lookups |
|---|---|---|
| Internal (`192.168.100.0/24`) | All cluster hosts | Yes, through forwarders |
| External (any other IP) | `head.param.com` only | No[cite: 2] |

## Cluster hosts

| Name | Role |
|---|---|
| head | Head node and DNS server (`192.168.100.128`) |
| master1, master2 | Slurm controllers |
| storage | Shared storage |
| compute-01 to compute-03 | Compute nodes |
| login | Login node[cite: 2] |

## How a query is answered

1. A client sends a DNS query to the server.
2. BIND checks the client's IP and picks a **view**: internal or external.
3. The view answers only from its own zone files.
4. Internal clients can also look up internet names through forwarders[cite: 2].

## Real-time workflow

```text
                       [Admin Edit / GitOps Sync]
                                    │
         ┌──────────────────────────┴──────────────────────────┐
         ▼                                                     ▼
  named-checkconf /                                    rndc reload /
  named-checkzone                                      systemctl reload
         │                                                     │
         └──────────────────────────┬──────────────────────────┘
                                    ▼
                        ┌───────────────────────┐
                        │   named (BIND 9)      │
                        │  Boot / Reload Parse  │
                        └───────────┬───────────┘
                                    │
     ┌──────────────────────────────┼──────────────────────────────┐
     ▼                              ▼                              ▼
named.conf.acl               named.conf.options              named.conf.local
(internal-network,           (listen-on .100.128,           (views: internal
 external-clients)            .110.128, 127.0.0.1;           first, external last;
                              forwarders, RRL)               default-zones)
                                    │
                                    ▼
                    [Client DNS Query arrives UDP/TCP 53]
                                    │
                                    ▼
                   Matches "internal-network" ACL?
                     ├── YES ──▶ view "internal"
                     │             ├── Authoritative match?
                     │             │     ├── param.com (db.param.com.internal)
                     │             │     ├── 100.168.192.in-addr.arpa
                     │             │     └── 110.168.192.in-addr.arpa
                     │             ├── Cache hit? ──▶ Return cached answer
                     │             └── Recursion needed?
                     │                   └── Forward to 8.8.8.8 / 1.1.1.1
                     │                         └── DNSSEC check ──▶ Cache & reply
                     │
                     └── NO  ──▶ view "external" (fallback)
                                   ├── recursion no (REFUSED for external lookups)
                                   ├── Serve db.param.com.external
                                   └── allow-transfer { none; }
                                    │
                                    ▼
                        Rate-Limit (RRL) check
                     (50 resp/sec, 5s window)
                                    │
                                    ▼
                      [Reply sent to client / logs]



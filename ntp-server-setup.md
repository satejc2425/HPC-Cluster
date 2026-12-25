# NTP Server Setup (chrony)

Time synchronisation for the `param.com` HPC lab. The head node (`192.168.100.128`, which also runs DNS) acts as the NTP server, and all other machines take their time from it.

## 1. Why NTP is needed

- **Slurm and munge** authenticate with timestamps. If node clocks drift apart, jobs and credentials fail.
- **LDAP and Kerberos-style logins** are sensitive to time differences.
- **Logs** from different machines can only be compared if clocks agree.

## 2. Design

| Item | Value |
|---|---|
| Software | chrony (replaces `systemd-timesyncd`) |
| NTP server | head node, `192.168.100.128` (`head.param.com`) |
| Clients | LDAP, storage, master1, master2, compute nodes |
| Network served | `192.168.100.0/24` |
| Protocol and port | NTP, UDP 123 |
| Fallback | `local stratum 10`: the head node serves its own clock if no upstream source is reachable |

```mermaid
flowchart TD
  U["Upstream NTP servers (pool)"] -. "when reachable" .-> H["Head node: chrony server 192.168.100.128"]
  H --> L["ldap"]
  H --> S["storage"]
  H --> M["master1, master2"]
  H --> C["compute-01 to 03"]
```

## 3. Server setup (head node)

### 3.1 Install

```bash
sudo apt update
sudo apt install -y chrony
```

Installing chrony replaces the default `systemd-timesyncd`, so only one time service runs.

### 3.2 Configure

Back up the original file, then edit it:

```bash
sudo cp /etc/chrony/chrony.conf /etc/chrony/chrony.conf.bak
sudo vim /etc/chrony/chrony.conf
```

Add at the end:

```
# serve time to the cluster network
allow 192.168.100.0/24

# keep serving the cluster if upstream servers are unreachable
local stratum 10
```

| Line | Meaning |
|---|---|
| `pool ...` (already in file) | Upstream servers the head node syncs from |
| `allow 192.168.100.0/24` | Lets clients in this network use the head node as a time source |
| `local stratum 10` | Uses the local clock as a low-priority source when no upstream is reachable |

### 3.3 Start

```bash
sudo systemctl enable --now chrony
sudo systemctl restart chrony
```

### 3.4 Firewall

NTP uses UDP port 123. The lab's UFW already allows all traffic from `192.168.100.0/24` on the internal interface (`ens38`), so no extra rule is needed. If that rule is ever removed:

```bash
sudo ufw allow in on ens38 to any port 123 proto udp
```

### 3.5 Time zone

```bash
sudo timedatectl set-timezone Asia/Kolkata
timedatectl
```

### 3.6 Optional DNS alias

In `/etc/bind/zones/internal/db.param.com.internal` add:

```
ntp         IN CNAME head
```

Increase the zone serial, then run `sudo rndc reload`. Clients can then use `ntp.param.com`.

## 4. Client setup (each node)

```bash
sudo apt install -y chrony
sudo vim /etc/chrony/chrony.conf
```

Comment out the default `pool` lines (put `#` in front) and add:

```
server 192.168.100.128 iburst
```

Or in one go:

```bash
sudo sed -i 's/^pool/#pool/' /etc/chrony/chrony.conf
echo "server 192.168.100.128 iburst" | sudo tee -a /etc/chrony/chrony.conf
sudo systemctl restart chrony
```

`iburst` sends several quick requests at start, so the first sync is faster.

## 5. Verification

### On the head node

| Command | What to check |
|---|---|
| `chronyc sources -v` | Upstream servers; `^*` marks the one in use |
| `chronyc tracking` | `Leap status: Normal`; stratum and offset |
| `sudo chronyc clients` | Lists client IPs that have contacted the server |
| `timedatectl` | `System clock synchronized`, `NTP service: active`, time zone |

### On a client

```bash
chronyc sources -v
chronyc tracking
timedatectl
date
```

### Reading `chronyc sources`

| Symbol | Meaning |
|---|---|
| `^` | Server source |
| `*` | Current best source |
| `+` | Usable, combined with the best one |
| `?` | Unusable or not enough samples yet |
| `Reach` | Octal history of the last 8 polls; `0` means no reply ever, `377` means all replied |

## 6. Results observed in this lab

**Client (`ldap`)** after restarting chrony:

```
^? head.param.com   Stratum 10   Poll 6   Reach 1   LastRx 1   +41us [+41us] +/- 278us
```

- `head.param.com` was resolved by the lab DNS server.
- The first reply arrived (`Reach 1`), so UDP 123 is open between the nodes.
- Offset of 41 microseconds between the two machines.
- `^?` was shown only because a single sample had been collected. It changes to `^*` or `^+` after a few polls.
- Stratum 10 reflects the head node's `local stratum 10` setting.

**Head node upstream status:**

- The upstream pool servers (Ubuntu and public NTP servers) were resolved by name but showed `Reach 0` and `^?`, even after `sudo chronyc burst 4/4`.
- `chronyc tracking` showed Reference ID `7F7F0101` and Stratum 10, meaning the head node was using its own clock.
- `timedatectl` showed `System clock synchronized: no`.
- Likely cause: outbound NTP (UDP 123) is blocked by the organization's network. This has not been confirmed, and the lab already notes that Google DNS is blocked there.

**Effect:** the cluster nodes agree with each other, which is what Slurm and munge require. Their shared time depends on the head node's own clock rather than real world time.

## 7. Troubleshooting

| Symptom | Likely cause | Action |
|---|---|---|
| Server shows `Reach 0` for all upstream sources | No internet route or outbound UDP 123 blocked | `ping 8.8.8.8`; `sudo tcpdump -ni <external-if> udp port 123` while running `sudo chronyc burst 4/4`; ask the network team for an internal NTP server |
| Client shows `Reach 0` for `head.param.com` | Firewall, wrong IP, or `allow` line missing | Check `allow 192.168.100.0/24`, UFW rules, `ping 192.168.100.128` |
| Client cannot resolve `head.param.com` | DNS settings on the client | Check the client's DNS server and search domain |
| `System clock synchronized: no` | Not yet synced, or only a local source is available | Wait a few minutes; check `chronyc tracking` |
| Large time offset on first start | Clock very far off | `sudo chronyc makestep` to step the clock immediately |
| Wrong time zone | Time zone not set | `sudo timedatectl set-timezone Asia/Kolkata` |
| Two time services conflict | `systemd-timesyncd` still running | `sudo systemctl disable --now systemd-timesyncd` |

## 8. Useful commands

```bash
chronyc sources -v          # list time sources
chronyc tracking            # sync status and offset
sudo chronyc clients        # clients served (on the server)
sudo chronyc burst 4/4      # retry sources quickly
sudo chronyc makestep       # step the clock now
sudo systemctl status chrony
sudo journalctl -u chrony -n 30
```

## 9. Possible improvements

- Get an internal or allowed upstream NTP server so the head node syncs to real world time.
- Add a second time source in the lab so the cluster does not depend on one clock.
- Add the `ntp.param.com` DNS alias and use it in the client configuration.

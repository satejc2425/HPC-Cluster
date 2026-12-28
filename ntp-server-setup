# NTP server setup with chrony (param.com lab)

Satej Rajendra Chougule

Make every machine in the cluster agree on the time. `head` (192.168.100.128) is the NTP server and the other machines are its clients. Set up [DNS](dns-server-setup.md) first.

## What you will learn

- **NTP** (Network Time Protocol) keeps computer clocks in step. It uses **UDP port 123**.
- **Why it matters:** Slurm with munge, login systems and TLS certificates all check timestamps. Logs can only be compared if clocks agree.
- **Stratum** is the distance from a reference clock. A lower number is closer to the true time.
- **chrony** is the NTP software used here. It can be both a client and a server.

```mermaid
flowchart TD
  U["Upstream NTP pool"] -. when reachable .-> H["head: chrony server"]
  H --> L["ldap"]
  H --> S["storage"]
  H --> M["master1, master2"]
  H --> C["compute-01 to 03"]
```

## Part A: server (on head)

### Step 1: install chrony

```bash
sudo apt update
sudo apt install -y chrony
```

**Why:** chrony replaces `systemd-timesyncd`, so only one time service runs.

### Step 2: configure

```bash
sudo cp /etc/chrony/chrony.conf /etc/chrony/chrony.conf.bak
sudo nano /etc/chrony/chrony.conf
```

Add at the end:

```
# serve time to the cluster network
allow 192.168.100.0/24

# keep serving if upstream servers are unreachable
local stratum 10
```

| Line | Why |
|---|---|
| `pool ...` (already there) | Upstream servers head syncs from |
| `allow 192.168.100.0/24` | Lets cluster machines ask head for time |
| `local stratum 10` | Head serves its own clock when no upstream answers |

Some Ubuntu releases keep the pool lines in `/etc/chrony/sources.d/` instead.

### Step 3: start the service

```bash
sudo systemctl enable --now chrony
sudo systemctl restart chrony
systemctl status chrony
```

### Step 4: firewall

The lab's UFW rule already allows all traffic from 192.168.100.0/24 on `ens38`. If you don't have that rule:

```bash
sudo ufw allow in on ens38 to any port 123 proto udp
```

### Step 5: set the time zone

```bash
sudo timedatectl set-timezone Asia/Kolkata
timedatectl
```

**Why:** NTP syncs in UTC. The time zone only changes how the time is shown.

### Step 6 (optional): DNS alias

In `/etc/bind/zones/internal/db.param.com.internal` add:

```
ntp         IN CNAME head
```

Increase the serial and run `sudo rndc reload`. Clients can then use `ntp.param.com`.

## Part B: clients (on each node)

### Step 7: install and point to head

```bash
sudo apt install -y chrony
sudo sed -i 's/^pool/#pool/' /etc/chrony/chrony.conf
echo "server 192.168.100.128 iburst" | sudo tee -a /etc/chrony/chrony.conf
sudo systemctl restart chrony
```

**Why:** commenting out `pool` stops the node using those internet servers. `iburst` sends several requests at start for a faster first sync. Run the `echo` line only once.

Set the same time zone as in step 5.

## Part C: verify

On a client:

```bash
chronyc sources -v
chronyc tracking
timedatectl
```

On head:

```bash
chronyc sources -v
chronyc tracking
sudo chronyc clients
```

`chronyc clients` lists the machines that have asked head for time.

| Symbol in `chronyc sources` | Meaning |
|---|---|
| `^` | A server source |
| `*` | The source in use |
| `+` | Also usable and combined |
| `?` | Unusable, or not enough samples yet |
| `Reach` | History of the last 8 polls: 0 is no reply, 377 is all replied |

## Results in this lab

**Client (ldap):**

```
^? head.param.com   Stratum 10   Poll 6   Reach 1   LastRx 1   +41us [+41us] +/- 278us
```

The name resolved through our DNS, head replied, and the offset was 41 microseconds. `^?` appeared because only one sample had been collected. Check again after a few polls for `^*`.

**Head:** the upstream servers showed `Reach 0`, and `timedatectl` showed `System clock synchronized: no`. Head is using its own clock (stratum 10). The likely cause is that our network blocks outbound UDP 123, which is not confirmed.

So the cluster machines can agree with each other, but their time is only as accurate as head's clock.

## Troubleshooting

| Symptom | Likely cause | Action |
|---|---|---|
| Upstream `Reach 0` on head | No route, or UDP 123 blocked | Run `sudo tcpdump -ni ens37 udp port 123` while running `sudo chronyc burst 4/4` in another terminal |
| Client `Reach 0` | Firewall, wrong IP or missing `allow` | Check the `allow` line, UFW rules and `ping 192.168.100.128` |
| Cannot resolve `head.param.com` | Client DNS settings | Point DNS to 192.168.100.128 |
| Clock very far off | Large initial offset | `sudo chronyc makestep` |
| Two time services | timesyncd still running | `sudo systemctl disable --now systemd-timesyncd` |

Logs: `sudo journalctl -u chrony -n 30`

# Cluster monitoring with Prometheus and Grafana (param.com lab)

Satej Rajendra Chougule

A dedicated server, `monitor.param.com`, collects metrics from the lab machines and shows them as dashboards.

## 1. Why monitoring

- See which machine is down without logging in to each one.
- Catch problems early, such as a disk filling up.
- Find out whether a slow job is short of CPU, memory, disk or network.
- Look back at what happened before a failure.

## 2. How it works

| Tool | Job | Runs on | Port |
|---|---|---|---|
| node_exporter | Publishes a machine's CPU, memory, disk and network numbers | every machine | 9100 |
| Prometheus | Fetches ("scrapes") those numbers and stores them over time | monitor | 9090 |
| Grafana | Draws dashboards from Prometheus | monitor | 3000 |

```mermaid
flowchart LR
  H["head :9100"] --> P["monitor: Prometheus :9090"]
  S["storage :9100"] --> P
  L["ldap :9100"] --> P
  M["monitor :9100"] --> P
  P --> G["Grafana :3000"] --> B["Browser through SSH tunnel"]
```

Prometheus **pulls** data from each node, so adding a machine is one line in its configuration.

| Machine | IP |
|---|---|
| head (DNS, gateway) | 192.168.100.128 and 192.168.110.128 |
| storage | 192.168.100.20 |
| ldap | 192.168.100.30 |
| monitor | 192.168.100.40 |

## 3. Prepare the monitor server

### 3.1 Network

In the file under `/etc/netplan/`:

```yaml
network:
  version: 2
  ethernets:
    ens33:
      dhcp4: false
      addresses: [192.168.100.40/24]
      routes:
        - to: default
          via: 192.168.100.128
      nameservers:
        addresses: [192.168.100.128]
        search: [param.com]
```

```bash
sudo netplan apply
sudo hostnamectl set-hostname monitor.param.com
```

**Why:** other machines and firewall rules need a fixed address. Make sure no other machine uses the same IP.

### 3.2 DNS records (on head)

Forward zone: `monitor  IN A  192.168.100.40`

Reverse zone: `40  IN PTR  monitor.param.com.`

Increase both serials, then run `sudo named-checkconf -z && sudo rndc reload`.

### 3.3 Internet access (on head)

Add inside the `*nat` block of `/etc/ufw/before.rules`, above its `COMMIT`:

```
-A POSTROUTING -s 192.168.100.40/32 -o ens37 -j MASQUERADE
```

```bash
sudo ufw route allow in on ens38 out on ens37 from 192.168.100.40
sudo ufw reload
```

### 3.4 Time

Graphs are plotted against time, so set up [NTP](ntp-server-setup.md) on `monitor`.

## 4. Install node_exporter (every machine)

```bash
sudo apt update
sudo apt install -y prometheus-node-exporter
sudo systemctl enable --now prometheus-node-exporter
curl -s localhost:9100/metrics | head
```

On machines with UFW, other than `monitor`:

```bash
sudo ufw allow from 192.168.100.40 to any port 9100 proto tcp
```

## 5. Install Prometheus (on monitor)

```bash
sudo apt install -y prometheus
sudo cp /etc/prometheus/prometheus.yml /etc/prometheus/prometheus.yml.bak
sudo nano /etc/prometheus/prometheus.yml
```

```yaml
global:
  scrape_interval: 15s

scrape_configs:
  - job_name: prometheus
    static_configs:
      - targets: ['localhost:9090']

  - job_name: nodes
    static_configs:
      - targets:
          - 'monitor.param.com:9100'
          - 'head.param.com:9100'
          - 'storage.param.com:9100'
          - 'ldap.param.com:9100'
```

| Setting | Meaning |
|---|---|
| scrape_interval | How often data is collected |
| job_name | A label for a group of targets |
| targets | The machines and ports to read |

```bash
promtool check config /etc/prometheus/prometheus.yml
sudo systemctl restart prometheus
curl -s 'http://localhost:9090/api/v1/query?query=up'
```

`"1"` means up and `"0"` means down.

## 6. Install Grafana (on monitor)

```bash
sudo apt install -y apt-transport-https wget gnupg
sudo mkdir -p /etc/apt/keyrings
sudo wget -O /etc/apt/keyrings/grafana.asc https://apt.grafana.com/gpg-full.key
sudo chmod 644 /etc/apt/keyrings/grafana.asc
echo "deb [signed-by=/etc/apt/keyrings/grafana.asc] https://apt.grafana.com stable main" | sudo tee /etc/apt/sources.list.d/grafana.list
sudo apt update
sudo apt install -y grafana
sudo systemctl enable --now grafana-server
```

The key lets apt check that packages really come from Grafana.

## 7. Firewall (on monitor)

```bash
sudo ufw allow from 192.168.100.0/24 to any port 22 proto tcp
sudo ufw allow from 192.168.100.128 to any port 3000 proto tcp
sudo ufw enable
```

## 8. Open Grafana

On your own computer:

```bash
ssh -L 3000:192.168.100.40:3000 satej@192.168.110.128
```

Browse to http://localhost:3000. Log in with `admin` / `admin` and set a strong password. The tunnel is needed because `monitor` is on a host-only network.

## 9. Dashboard

1. **Connections → Data sources → Add data source → Prometheus**, URL `http://localhost:9090`, then **Save & test**.
2. **Dashboards → New → Import**, enter `1860`, click **Load**, then **Import**.
3. Choose your Prometheus data source, job `nodes` and a machine.

`1860` is the Grafana.com ID of **Node Exporter Full**. It brings the layout and queries; the data comes from your Prometheus.

## 10. Load tests

Run one at a time, on the machine you want to watch.

```bash
sudo apt install -y stress-ng iperf3
stress-ng --cpu 0 --timeout 180s                          # CPU
stress-ng --vm 1 --vm-bytes 50% --vm-keep --timeout 180s  # memory
stress-ng --hdd 2 --hdd-bytes 1G --temp-path /var/tmp --timeout 180s  # disk
```

Network: on `storage` allow the port and start the server.

```bash
sudo ufw allow from 192.168.100.40 to any port 5201 proto tcp
iperf3 -s
```

On `monitor` run `iperf3 -c storage.param.com -t 120`. Afterwards, stop the server and delete the rule:

```bash
sudo ufw delete allow from 192.168.100.40 to any port 5201 proto tcp
```

## 11. Problem solved: "No route to host"

**Symptom:** Grafana answered on `monitor` itself, `head` could ping `monitor`, but port 3000 failed with "No route to host".

**Cause:** `firewalld` was running alongside UFW and allowed only SSH. A packet must pass both.

**Fix:** keep one firewall.

```bash
sudo systemctl disable --now firewalld
sudo ufw reload
```

**Lesson:** if a port is open in UFW but still blocked, run `sudo nft list ruleset` and look for another firewall.

## 12. Troubleshooting

| Symptom | Check |
|---|---|
| Target shows `0` | From monitor: `curl http://storage.param.com:9100/metrics` |
| Name not found | `dig storage.param.com` |
| Prometheus won't start | `journalctl -u prometheus -n 30` |
| Grafana won't open | `systemctl status grafana-server`, then the tunnel |
| Dashboard empty | Data source, job and time range |

## Status

Working: Grafana opens in the browser, and `head`, `ldap`, `storage` and `monitor` all report `up = 1`. Alerting is not set up yet.

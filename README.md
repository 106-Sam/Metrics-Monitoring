*Task: Prometheus, Grafana and Alertmanager*

🔹 Install and configure Prometheus for monitoring.

🔹 Connect Grafana and create a monitoring dashboard.

🔹 Configure Alertmanager for alert notifications.

🔹 Generate a test alert and verify the notification.

*Expected Outcome:* Successfully monitor system metrics and configure alerts.

---

### Setting Up the Prometheus Server

```bash
wget https://github.com/prometheus/prometheus/releases/download/v3.17.0/prometheus-3.17.0.linux-amd64.tar.gz 

tar -xvf prometheus-3.17.0.linux-amd64.tar.gz
mv prometheus-x.x.x prometheus/
cd prometheus/
```
#### Creating Prometheus Service

It will be easier for managing the service.

- Create a dedicated user and directories

Running Prometheus as root is a security risk. Create a non-login system user and the standard folders for configuration and time-series data:

```bash
sudo useradd --no-create-home --shell /bin/false prometheus
sudo mkdir -p /etc/prometheus /var/lib/prometheus
```

- Move the binaries and config file

```bash
sudo cp prometheus/prometheus prometheus/promtool /usr/local/bin/
sudo chown prometheus:prometheus /usr/local/bin/prometheus /usr/local/bin/promtool

sudo cp prometheus/prometheus.yml /etc/prometheus/
sudo chown -R prometheus:prometheus /etc/prometheus /var/lib/prometheus

promtool check config /etc/prometheus/prometheus.yml #just to verify if .yml is correct output: SUCCESS
```

- Create the Systemd service file

`sudo vi /etc/systemd/system/prometheus.service`

```toml
[Unit]
Description=Prometheus Monitoring System
Wants=network-online.target
After=network-online.target

[Service]
User=prometheus
Group=prometheus
Type=simple
ExecStart=/usr/local/bin/prometheus \
  --config.file=/etc/prometheus/prometheus.yml \
  --storage.tsdb.path=/var/lib/prometheus/
ExecReload=/bin/kill -HUP $MAINPID
Restart=on-failure

[Install]
WantedBy=multi-user.target
```

- Reload systemd and start the service

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now prometheus
sudo systemctl status prometheus
```

Verify the Prometheus Web UI at `http://<PROMETHEUS_PUBLIC_IP>:9090` (ensure inbound TCP port `9090` is allowed in `prometheus-sg`).

---

### Setting Up the App Server (Node Exporter Service)

The `App-Server` runs in a **private subnet** (with outbound internet via a NAT Gateway) and its security group (`app-sg`) only allows SSH (`22`) and Node Exporter (`9100`) traffic from the public subnet (`172.16.1.0/24`).

1. **Copy your `.pem` key to the Prometheus Server and SSH into the App Server:**
   ```bash
   # From your local machine
   scp -i <KEY>.pem <KEY>.pem ubuntu@<PROMETHEUS_PUBLIC_IP>:~/.ssh/

   # From the Prometheus Server
   chmod 400 ~/.ssh/<KEY>.pem
   ssh -i ~/.ssh/<KEY>.pem ubuntu@<APP_SERVER_PRIVATE_IP>
   ```

2. **Download and run Node Exporter on the App Server:**
   ```bash
   wget https://github.com/prometheus/node_exporter/releases/download/v1.13.1/node_exporter-1.13.1.linux-amd64.tar.gz
   tar -xvf node_exporter-1.13.1.linux-amd64.tar.gz
   mv node_exporter-1.13.1.linux-amd64/ node_exporter/
   cd node_exporter/

   nohup ./node_exporter &
   ```

3. **Add the App Server target in `/etc/prometheus/prometheus.yml` (on Prometheus Server):**
   ```yaml
   scrape_configs:
     - job_name: "prometheus"
       static_configs:
         - targets: ["<APP_SERVER_PRIVATE_IP>:9100"]
           labels:
             app: "node_exporter"
   ```

4. **Restart Prometheus and verify:**
   ```bash
   sudo systemctl restart prometheus
   ```
   Open `http://<PROMETHEUS_PUBLIC_IP>:9090`, run the PromQL query `up`, and confirm the target returns **`1`** (or check **Status > Target health**).

---

### Setting Up Alertmanager & Email Notifications (Gmail SMTP)

Alertmanager is installed on the Prometheus Server (ensure inbound TCP port `9093` is allowed in `prometheus-sg`).

1. **Download and extract Alertmanager:**
   ```bash
   wget https://github.com/prometheus/alertmanager/releases/download/v0.35.1/alertmanager-0.35.1.linux-amd64.tar.gz
   tar -xvf alertmanager-0.35.1.linux-amd64.tar.gz
   mv alertmanager-0.35.1.linux-amd64/ alertmanager/
   cd alertmanager/
   ```

2. **Generate a Gmail App Password:**
   * Go to [Google App Passwords](https://myaccount.google.com/apppasswords), create a new app password, and save the 16-character password.

3. **Install and configure MSMTP (optional SMTP test):**
   ```bash
   sudo apt update && sudo apt install msmtp msmtp-mta mailutils ca-certificates -y
   sudo update-ca-certificates
   ```
   Create `/etc/msmtprc` (see [`msmtprc`](./msmtprc) in this repo) with `tls_trust_file /etc/ssl/certs/ca-certificates.crt` and your Gmail App Password, then set permissions:
   ```bash
   sudo chmod 644 /etc/msmtprc
   sudo touch /var/log/msmtp.log
   sudo chmod 666 /var/log/msmtp.log
   ```

4. **Configure `alertmanager.yml`:**
   Update [`alertmanager.yml`](./alertmanager.yml) with your sender Gmail, recipient email, and generated App Password (`smtp_auth_password`), then start Alertmanager:
   ```bash
   nohup ./alertmanager --config.file=alertmanager.yml &
   ```

5. **Configure Alert Rules (`multi_rules.yml`):**
   Copy [`multi_rules.yml`](./multi_rules.yml) to `/etc/prometheus/`, validate it with `promtool`, and reference it in `/etc/prometheus/prometheus.yml`:
   ```bash
   sudo cp multi_rules.yml /etc/prometheus/
   sudo chown prometheus:prometheus /etc/prometheus/multi_rules.yml
   promtool check rules /etc/prometheus/multi_rules.yml
   ```
   Ensure `/etc/prometheus/prometheus.yml` includes:
   ```yaml
   alerting:
     alertmanagers:
       - static_configs:
           - targets:
               - localhost:9093

   rule_files:
     - "/etc/prometheus/multi_rules.yml"
   ```
   Restart Prometheus:
   ```bash
   sudo systemctl restart prometheus
   ```

---

### Generating & Verifying Test Alerts

All three rules in [`multi_rules.yml`](./multi_rules.yml) can be tested directly from the **App Server**:

| Alert Name | Condition | Test Command (on App Server) | Recovery |
| :--- | :--- | :--- | :--- |
| **`InstanceDown`** | `up == 0` for `1m` | `pkill node_exporter` | `cd ~/node_exporter && nohup ./node_exporter &` |
| **`HighCPULoad`** | `node_load1 > 1` for `45s` | `sudo apt install stress -y && stress --cpu 2 --timeout 120s` | Auto-resolves after timeout |
| **`HighMemoryUsage`** | `node_memory_MemAvailable_bytes / 1e6 < 200` for `45s` | `stress --vm 1 --vm-bytes 600M --vm-keep --timeout 150s` | Auto-resolves after timeout |

Verify each alert transitions from **INACTIVE → PENDING → FIRING** in the Prometheus **Alerts** tab, and confirm both **Firing** and **Resolved** emails arrive in your inbox.

---

### Setting Up the Grafana Server

1. **Install and start Grafana** (on the Grafana EC2 instance with inbound TCP port `3000` open in `grafana-sg`):
   ```bash
   sudo mkdir -p /etc/apt/keyrings
   sudo wget -O /etc/apt/keyrings/grafana.asc https://apt.grafana.com/gpg-full.key
   sudo chmod 644 /etc/apt/keyrings/grafana.asc
   echo "deb [signed-by=/etc/apt/keyrings/grafana.asc] https://apt.grafana.com stable main" | sudo tee -a /etc/apt/sources.list.d/grafana.list

   sudo apt-get update
   sudo apt-get install grafana -y

   sudo systemctl daemon-reload
   sudo systemctl enable --now grafana-server
   ```

2. **Log in to Grafana:**
   Open `http://<GRAFANA_PUBLIC_IP>:3000` (default credentials: `admin` / `admin`, then set a new password).

3. **Connect Prometheus as a Data Source:**
   * Go to **Connections → Data sources → Add data source → Prometheus**.
   * Set **Prometheus server URL** to `http://<PROMETHEUS_PUBLIC_IP>:9090/`.
   * Click **Save & test**.

4. **Import the Node Exporter Full Dashboard:**
   * Go to **Dashboards → New → Import**.
   * Enter Dashboard ID **`1860`** ([Node Exporter Full](https://grafana.com/grafana/dashboards/1860-node-exporter-full/)) and click **Load**.
   * Select your **Prometheus** data source and click **Import** to view live CPU, Memory, Network, and Disk metrics.

---

### Repository Files

* [`prometheus.yml`](./prometheus.yml) — Prometheus scrape config, Alertmanager target, and rule file path
* [`alertmanager.yml`](./alertmanager.yml) — Gmail SMTP notification routing and email template
* [`multi_rules.yml`](./multi_rules.yml) — Alert rules for `InstanceDown`, `HighCPULoad`, and `HighMemoryUsage`
* [`msmtprc`](./msmtprc) — MSMTP configuration for testing Gmail SMTP delivery
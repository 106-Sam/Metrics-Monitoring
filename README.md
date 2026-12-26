*Task: Prometheus, Grafana and Alertmanager*

🔹 Install and configure Prometheus for monitoring.
🔹 Connect Grafana and create a monitoring dashboard.
🔹 Configure Alertmanager for alert notifications.
🔹 Generate a test alert and verify the notification.

*Expected Outcome:* Successfully monitor system metrics and configure alerts.


### Setting Up the Prometheus Server

```bash
wget https://github.com/prometheus/prometheus/releases/download/v3.17.0/prometheus-3.17.0.linux-amd64.tar.gz 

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
```

### Setting Up the App Server (Node Exporter Service)


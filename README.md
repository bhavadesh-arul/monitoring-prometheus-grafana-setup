
---

# **Monitoring Task – Prometheus + Grafana Setup**

## **Project Description**

Install **Prometheus**, **Node Exporter**, and **Grafana** on an AWS EC2 Linux instance, connect Prometheus to Grafana, and build a monitoring dashboard.

---

# **🚀 Tech Stack**

* AWS EC2 (Ubuntu)
* Prometheus
* Node Exporter
* Grafana

---

# **📌 1. Launch EC2 Instance**

1. Choose **Ubuntu 22.04**
2. Instance Type → **t2.micro**
3. Add inbound rules:

   * **9090** → Prometheus
   * **9100** → Node Exporter
   * **3000** → Grafana
   * **22** → SSH
4. SSH into EC2:

```bash
ssh -i yourkey.pem ubuntu@<EC2-Public-IP>
```

---

# **📌 2. Install using setup script (Recommended)**

This project contains a complete automation script:

```
setup-scripts/install_monitoring_stack.sh
```

### ▶️ Run the script

```bash
chmod +x setup-scripts/install_monitoring_stack.sh
sudo ./setup-scripts/install_monitoring_stack.sh
```

This single script installs:

* Prometheus
* Node Exporter
* Grafana
* Systemd services
* Prometheus scrape configs

After installation, access:

| Service       | URL                          |
| ------------- | ---------------------------- |
| Prometheus    | http://<EC2-IP>:9090         |
| Node Exporter | http://<EC2-IP>:9100/metrics |
| Grafana       | http://<EC2-IP>:3000         |

Grafana default login → **admin / admin**

---

# **📁 3. setup-scripts Folder**

## `setup-scripts/install_monitoring_stack.sh`

```bash
#!/bin/bash
set -e

echo "==== Updating system and installing dependencies ===="
sudo apt-get update -y
sudo apt-get install -y wget tar apt-transport-https software-properties-common

echo "==== Creating Prometheus user and directories ===="
if ! id prometheus &>/dev/null; then
  sudo useradd --no-create-home --shell /usr/sbin/nologin prometheus
fi

sudo mkdir -p /etc/prometheus
sudo mkdir -p /var/lib/prometheus

echo "==== Downloading Prometheus ===="
cd /tmp
PROM_VERSION="2.51.1"
wget -q https://github.com/prometheus/prometheus/releases/download/v${PROM_VERSION}/prometheus-${PROM_VERSION}.linux-amd64.tar.gz
tar -xvf prometheus-${PROM_VERSION}.linux-amd64.tar.gz >/dev/null

echo "==== Installing Prometheus binaries ===="
sudo cp prometheus-${PROM_VERSION}.linux-amd64/prometheus /usr/local/bin/
sudo cp prometheus-${PROM_VERSION}.linux-amd64/promtool /usr/local/bin/
sudo cp -r prometheus-${PROM_VERSION}.linux-amd64/consoles /etc/prometheus/
sudo cp -r prometheus-${PROM_VERSION}.linux-amd64/console_libraries /etc/prometheus/

echo "==== Creating Prometheus config (prometheus.yml) ===="
cat << 'EOF' | sudo tee /etc/prometheus/prometheus.yml > /dev/null
global:
  scrape_interval: 15s
  evaluation_interval: 15s

scrape_configs:
  - job_name: "prometheus"
    static_configs:
      - targets: ["localhost:9090"]

  - job_name: "node_exporter"
    static_configs:
      - targets: ["localhost:9100"]
EOF

echo "==== Setting permissions for Prometheus ===="
sudo chown -R prometheus:prometheus /etc/prometheus /var/lib/prometheus
sudo chown prometheus:prometheus /usr/local/bin/prometheus /usr/local/bin/promtool

echo "==== Creating Prometheus systemd service ===="
cat << 'EOF' | sudo tee /etc/systemd/system/prometheus.service > /dev/null
[Unit]
Description=Prometheus Monitoring
Wants=network-online.target
After=network-online.target

[Service]
User=prometheus
Group=prometheus
Type=simple
ExecStart=/usr/local/bin/prometheus \
  --config.file=/etc/prometheus/prometheus.yml \
  --storage.tsdb.path=/var/lib/prometheus/ \
  --web.console.templates=/etc/prometheus/consoles \
  --web.console.libraries=/etc/prometheus/console_libraries

[Install]
WantedBy=multi-user.target
EOF

echo "==== Downloading Node Exporter ===="
cd /tmp
NODE_EXPORTER_VERSION="1.7.0"
wget -q https://github.com/prometheus/node_exporter/releases/download/v${NODE_EXPORTER_VERSION}/node_exporter-${NODE_EXPORTER_VERSION}.linux-amd64.tar.gz
tar -xvf node_exporter-${NODE_EXPORTER_VERSION}.linux-amd64.tar.gz >/dev/null
sudo cp node_exporter-${NODE_EXPORTER_VERSION}.linux-amd64/node_exporter /usr/local/bin/

echo "==== Creating Node Exporter systemd service ===="
cat << 'EOF' | sudo tee /etc/systemd/system/node_exporter.service > /dev/null
[Unit]
Description=Node Exporter
After=network.target

[Service]
User=root
ExecStart=/usr/local/bin/node_exporter

[Install]
WantedBy=multi-user.target
EOF

echo "==== Reloading systemd and starting services ===="
sudo systemctl daemon-reload
sudo systemctl enable prometheus
sudo systemctl enable node_exporter
sudo systemctl start prometheus
sudo systemctl start node_exporter

echo "==== Installing Grafana OSS ===="
wget -q -O - https://packages.grafana.com/gpg.key | sudo apt-key add -
echo "deb https://packages.grafana.com/oss/deb stable main" | sudo tee /etc/apt/sources.list.d/grafana.list > /dev/null

sudo apt-get update -y
sudo apt-get install -y grafana

sudo systemctl enable grafana-server
sudo systemctl start grafana-server

echo "======== INSTALLATION COMPLETE ========"
echo "Prometheus   → http://<EC2-IP>:9090"
echo "NodeExporter → http://<EC2-IP>:9100/metrics"
echo "Grafana      → http://<EC2-IP>:3000"
echo "=========================================="
```

---

# **📸 4. Screenshots Folder**

Add a folder:

```
screenshots/
```

Include:

* EC2 instance running
* Prometheus UI (9090)
* Node Exporter (9100)
* Grafana login
* Prometheus datasource added
* Grafana dashboard

---

# **🎯 5. Grafana Setup**

1. Open Grafana → `http://<EC2-IP>:3000`
2. Login → admin / admin
3. Add Data Source → Prometheus
4. URL:

```
http://<EC2-IP>:9090
```

5. Import Dashboard ID:

```
1860
```

---


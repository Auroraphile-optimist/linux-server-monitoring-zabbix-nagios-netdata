# Linux Server Monitoring using Zabbix, Nagios & Netdata

## 📌 Overview
This project demonstrates a complete Linux server monitoring setup using:
- **Zabbix** for metrics, triggers, and alerts
- **Nagios Core** for service availability monitoring
- **Netdata** for real-time observability

The setup was implemented on **RHEL 9** and validated using real load simulations.

linux-server-monitoring-zabbix-nagios-netdata/
│
├── docs/
│   ├── architecture.md
│   ├── monitoring-flow.md
│   ├── alerts-and-triggers.md
│
├── zabbix/
│   ├── installation.md
│   ├── agent-setup.md
│   ├── database-setup.md
│   ├── triggers.md
│   └── commands.md
│
├── nagios/
│   ├── installation.md
│   ├── services-monitored.md
│   └── commands.md
│
├── netdata/
│   ├── installation.md
│   ├── dashboards.md
│   └── troubleshooting.md
│
├── commands/
│   ├── cpu-monitoring.md
│   ├── memory-swap.md
│   ├── disk-monitoring.md
│   └── load-testing.md
│
├── server&client monitoring report
---

## 🏗️ Architecture
- OS: RHEL 9 (VMware)
- Monitoring Tools:
  - Zabbix Server + Agent
  - Nagios Core
  - Netdata
- Database: MariaDB (Zabbix backend)

---

## 🔍 What Is Monitored

### Server Metrics
- CPU usage & load
- Memory & swap usage
- Disk usage
- Process count

### Services
- SSH
- HTTP
- Network (Ping)
- System load

---

## 🧪 Load Testing & Validation
Monitoring accuracy was verified using:
- CPU stress via `yes > /dev/null`
- Disk usage via `dd if=/dev/zero`
- Manual verification using `top`, `free`, and `df`

---

## 🚨 Alerts & Triggers
- High swap usage
- Disk space thresholds
- CPU load thresholds
- Service availability

Known lab VM alerts were acknowledged in Zabbix for proper incident handling.

---

## 📊 Dashboards
- Zabbix dashboards for historical metrics
- Netdata dashboards for real-time performance
- Nagios status pages for service health

---

## 📂 Repository Structure
See folder layout for:
- Tool-specific documentation
- Monitoring commands
- Screenshots and evidence

---

## 🎯 Skills Demonstrated
- Linux system administration
- Monitoring architecture
- Alert handling
- Troubleshooting
- Tool comparison (Zabbix vs Nagios vs Netdata)

---

## 📸 Screenshots
All screenshots proving execution are available under `/screenshots`.

---

## 👤 Author
**Anandu**  
Linux | DevOps | Cloud Enthusiast

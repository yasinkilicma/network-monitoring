# Network Monitoring with Zabbix, Prometheus & Grafana

A comprehensive network monitoring project combining traditional SNMP-based monitoring (Zabbix) with modern metrics collection (Prometheus + Grafana) and traffic analysis (Wireshark) for proactive network management.

## Overview

This project provides a complete monitoring stack for data center and enterprise networks:
- **Zabbix**: SNMP-based device monitoring, threshold alerting, and availability tracking
- **Prometheus**: Time-series metrics collection with service discovery
- **Grafana**: Unified dashboards with visualization and alerting
- **Wireshark**: Deep packet inspection and traffic analysis

## Project Structure

```
network-monitoring/
├── zabbix/
│   ├── templates/
│   │   └── network_device_template.xml   # Zabbix monitoring template
│   └── zabbix_agent_config.md            # Agent configuration guide
├── prometheus/
│   ├── prometheus.yml                     # Prometheus server config
│   └── snmp_exporter/
│       └── snmp.yml                       # SNMP exporter configuration
├── grafana/
│   └── dashboards/
│       └── network_overview.json          # Grafana network dashboard
├── wireshark/
│   └── analysis-guide.md                  # Traffic analysis methodology
├── docs/
│   └── project-overview.md                # Detailed architecture
└── README.md
```

## Quick Start

### Zabbix Setup
```bash
# Install Zabbix server
apt-get install zabbix-server-mysql zabbix-frontend-php zabbix-agent

# Import network device template
zabbix-cli template-import --file zabbix/templates/network_device_template.xml
```

### Prometheus Setup
```bash
# Install Prometheus
wget https://github.com/prometheus/prometheus/releases/latest/download/prometheus-*.tar.gz
tar xvf prometheus-*.tar.gz

# Copy configuration
cp prometheus/prometheus.yml /etc/prometheus/
cp prometheus/snmp_exporter/snmp.yml /etc/prometheus/
```

### Grafana Setup
```bash
# Install Grafana
apt-get install grafana

# Import dashboard
grafana-cli dashboards import grafana/dashboards/network_overview.json
```

## Features

- **Real-time monitoring**: CPU, memory, interface utilization, temperature
- **SNMP polling**: Standard MIB-2, private enterprise MIBs
- **Threshold alerting**: Configurable triggers with multiple severity levels
- **Traffic analysis**: Wireshark-based deep packet inspection
- **Historical data**: Long-term metrics retention for capacity planning
- **Multi-vendor support**: Cisco, Juniper, HP, Dell, and generic SNMP devices

## Technologies Used

| Tool       | Purpose                                  |
|------------|------------------------------------------|
| Zabbix     | SNMP monitoring & alerting               |
| Prometheus | Time-series metrics collection           |
| Grafana    | Visualization & dashboarding             |
| SNMP       | Network device data collection           |
| Wireshark  | Packet analysis & troubleshooting        |
| Linux      | Monitoring server infrastructure         |

## Author

**Yasin Kilic** — Network Specialist & Data Center Engineer

[LinkedIn](https://www.linkedin.com/in/yasin-kilic-cyber-security/?locale=en)

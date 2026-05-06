# Network Monitoring Project — Architecture Overview

## Objective

Build a comprehensive network monitoring infrastructure for data center environments that provides real-time visibility, proactive alerting, and historical capacity planning using open-source tools.

## Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                    Monitoring Server                         │
│                                                             │
│  ┌─────────────────────────────────────────────────┐        │
│  │                 Grafana (UI)                     │        │
│  │          Dashboards & Alerting                   │        │
│  └──────────┬──────────────────┬───────────────────┘        │
│             │                  │                             │
│  ┌──────────▼────┐     ┌──────▼──────────────┐              │
│  │   Prometheus   │     │   Zabbix Server      │              │
│  │  (Metrics DB)  │     │  (SNMP Monitoring)   │              │
│  └───┬───────┬────┘     └───┬────────────┬─────┘              │
│      │       │              │            │                    │
│  ┌───▼───┐ ┌─▼───┐     ┌───▼───┐   ┌────▼────┐              │
│  │ SNMP  │ │Node │     │ SNMP  │   │  Zabbix  │              │
│  │Exportr│ │Exp. │     │ Traps │   │  Agent   │              │
│  └───┬───┘ └─┬───┘     └───┬───┘   └────┬────┘              │
│      │       │              │            │                    │
└──────┼───────┼──────────────┼────────────┼───────────────────┘
       │       │              │            │
┌──────▼───┐ ┌▼────────┐ ┌───▼────┐ ┌────▼────────┐
│ Network  │ │  Linux  │ │Network │ │ Linux        │
│ Devices  │ │ Servers │ │Devices │ │ Servers      │
│ (SNMP)   │ │ (Node)  │ │(Traps) │ │ (Agent)      │
└──────────┘ └─────────┘ └────────┘ └──────────────┘
```

## Key Components

### 1. Zabbix (SNMP Monitoring)
- **Device Discovery**: Automatic network device discovery via SNMP
- **Template-based Monitoring**: Reusable templates for different device types
- **Threshold Alerting**: Multi-level triggers (Warning/Average/High/Disaster)
- **Availability Tracking**: SLA reporting and downtime calculation
- **Escalation Rules**: Automated notification routing (Email, Slack, SMS)

### 2. Prometheus (Metrics Collection)
- **Time-series Database**: High-performance metrics storage
- **Service Discovery**: Automatic target discovery
- **SNMP Exporter**: Bridging SNMP devices to Prometheus
- **Blackbox Exporter**: External connectivity and ICMP monitoring
- **Alertmanager**: Centralized alert routing and deduplication

### 3. Grafana (Visualization)
- **Unified Dashboards**: Single pane of glass for all metrics
- **Alerting**: Visual alert rule configuration
- **Annotations**: Event correlation (maintenance windows, incidents)
- **Templating**: Dynamic dashboard variables for device/interface selection
- **Reporting**: Scheduled PDF report generation

### 4. Wireshark (Traffic Analysis)
- **Deep Packet Inspection**: Protocol-level traffic analysis
- **Performance Baseline**: Bandwidth utilization patterns
- **Troubleshooting**: Packet loss, latency, retransmission analysis
- **Security Analysis**: Anomaly detection and threat hunting

## Monitoring Metrics

| Category          | Metrics                                   | Source         |
|-------------------|-------------------------------------------|----------------|
| Availability      | ICMP response, SNMP reachability          | Blackbox/Zabbix|
| CPU               | Utilization, temperature                  | SNMP           |
| Memory            | Used/Free/Buffer, Pool utilization        | SNMP           |
| Interfaces        | Bandwidth, errors, discards, CRC          | SNMP           |
| Environment       | Temperature, fan speed, power supply      | SNMP           |
| Latency           | RTT, jitter                               | Blackbox       |
| Traffic           | Throughput, top talkers, protocol dist.   | Wireshark      |

## Alerting Strategy

| Severity | Response Time | Notification       | Example                          |
|----------|--------------|--------------------|----------------------------------|
| Critical | 5 minutes    | Phone + Slack      | Device unreachable, CPU > 95%   |
| High     | 15 minutes   | Slack + Email      | Interface down, Memory > 90%    |
| Average  | 1 hour       | Email              | High error rate, Temperature > 40C |
| Warning  | 24 hours     | Dashboard only     | Interface utilization > 70%     |

## Future Enhancements

- Elastic Stack (ELK) integration for log correlation
- NetFlow/sFlow collection for flow analysis
- Machine learning-based anomaly detection
- Automated remediation via Ansible integration
- Service mapping and business impact visualization

## Author

**Yasin Kilic** — Network Specialist & Data Center Engineer

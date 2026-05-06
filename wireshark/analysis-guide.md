# Network Traffic Analysis with Wireshark

A practical guide for analyzing network traffic using Wireshark in data center environments.

## Capture Methodology

### Capture Filters (BPF Syntax)
```bash
# All traffic on interface
tcpdump -i eth0 -w capture.pcap

# Specific host traffic
host 192.168.10.1

# Specific protocol
port 80 or port 443

# VLAN traffic
vlan 100

# Subnet traffic
net 192.168.0.0/16

# Exclude monitoring traffic
not host 192.168.100.100
```

### Wireshark Display Filters
```wireshark
# Common analysis filters
ip.addr == 192.168.10.1
tcp.port == 443
http.response.code >= 400
dns.qry.name contains "example.com"
icmp
arp
tcp.analysis.flags
```

## Data Center Analysis Scenarios

### 1. Latency & Packet Loss Investigation
```wireshark
# TCP retransmissions (packet loss indicator)
tcp.analysis.retransmission

# TCP duplicate ACKs
tcp.analysis.duplicate_ack

# TCP window full (flow control)
tcp.analysis.window_full

# Round trip time
tcp.analysis.ack_rtt
```

### 2. Bandwidth Utilization Analysis
```bash
# Top talkers by bytes
tshark -r capture.pcap -T fields -e ip.src -e ip.dst -e frame.len | \
  awk '{bytes[$1"->"$2]+=$3} END {for (k in bytes) print bytes[k], k}' | \
  sort -rn | head -10

# Protocol distribution
tshark -r capture.pcap -T fields -e frame.protocols | \
  tr ':' '\n' | sort | uniq -c | sort -rn | head -20
```

### 3. Security Analysis
```wireshark
# Suspicious traffic patterns
tcp.port == 22 && !(ip.addr == 192.168.0.0/16)  # SSH from outside
dns.flags.response == 0 && dns.qry.name.len > 50  # DNS exfiltration
http.request && !(ip.dst == 10.0.0.0/8)  # HTTP to internet
ssl.handshake.type == 1 && ssl.handshake.extensions_server_name  # SNI analysis
```

### 4. Application Performance Monitoring
```bash
# HTTP response times
tshark -r capture.pcap -Y "http.response" -T fields \
  -e http.time -e http.request.uri -e ip.src

# SQL queries
tshark -r capture.pcap -Y "mysql.query" -T fields \
  -e mysql.query -e ip.src

# DNS resolution times
tshark -r capture.pcap -Y "dns.flags.response == 1" -T fields \
  -e dns.qry.name -e dns.time
```

## Performance Baseline Collection

### Automated capture script
```bash
#!/bin/bash
# Network performance baseline capture
INTERFACE="eth0"
DURATION=3600  # 1 hour
OUTPUT_DIR="/data/captures/$(date +%Y-%m-%d)"

mkdir -p "$OUTPUT_DIR"

# 1. Full packet capture (sampled)
tcpdump -i $INTERFACE -G 300 -w "$OUTPUT_DIR/capture_%H%M.pcap" \
  -Z root -s 0 not port 22 &

# 2. Flow statistics
tshark -i $INTERFACE -a duration:$DURATION \
  -T fields -e frame.time_epoch -e ip.src -e ip.dst -e frame.len \
  > "$OUTPUT_DIR/flows.csv" &

# 3. Protocol statistics
tshark -i $INTERFACE -a duration:$DURATION \
  -z io,phs \
  > "$OUTPUT_DIR/protocol_stats.txt"

wait
echo "Baseline capture completed"
```

## Report Template

```markdown
# Network Analysis Report
Date: YYYY-MM-DD
Duration: 1 hour
Interface: eth0 (1Gbps)

## Summary
- Total packets: X
- Avg throughput: X Mbps
- Peak throughput: X Mbps
- Packet loss: X%
- Avg latency: X ms

## Top Talkers
| Source | Destination | Volume | % of Total |
|--------|------------|--------|------------|
| IP     | IP         | X GB   | X%         |

## Protocol Distribution
| Protocol | % of Traffic |
|----------|-------------|
| TCP      | X%          |
| UDP      | X%          |
| ICMP     | X%          |

## Issues Found
- [Severity] Description
- [Medium] TCP retransmissions on interface X

## Recommendations
- Recommendation 1
- Recommendation 2
```

## Tools Integration

| Tool       | Purpose                      | Integration Point              |
|------------|------------------------------|--------------------------------|
| Wireshark  | Deep packet inspection       | Manual analysis                |
| tshark     | CLI packet analysis          | Automated capture scripts      |
| tcpdump    | Packet capture               | Remote device captures         |
| ntopng     | Flow analysis                | Web-based monitoring           |
| Zeek (Bro) | Network security monitoring  | Log correlation                |

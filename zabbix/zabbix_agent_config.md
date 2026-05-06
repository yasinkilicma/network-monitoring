# Zabbix Agent & SNMP Configuration Guide

## Prerequisites

- Zabbix Server 6.0+ installed and running
- Network devices with SNMP v2c or v3 enabled
- Zabbix Agent installed on monitored Linux servers

## SNMP Configuration on Network Devices

### Cisco IOS
```cisco
! Enable SNMP v2c
snmp-server community public RO
snmp-server community private RW
snmp-server location DataCenter-Frankfurt
snmp-server contact NOC <noc@example.com>

! Enable SNMP traps
snmp-server enable traps snmp
snmp-server enable traps syslog
snmp-server host 192.168.100.100 public

! SNMP v3 configuration
snmp-server group MONITOR v3 priv
snmp-server user monitor MONITOR v3 auth sha AuthPass123 priv aes 256 PrivPass123
```

### Juniper JunOS
```junos
set snmp community public authorization read-only
set snmp community public clients 192.168.100.0/24
set snmp location "DataCenter-Frankfurt"
set snmp contact "noc@example.com"
set snmp trap-group MONITOR targets 192.168.100.100
```

## Zabbix Server Configuration

### Add Network Device to Monitoring

```bash
# Create host via Zabbix API
curl -s -X POST \
  -H "Content-Type: application/json" \
  -d '{
    "jsonrpc": "2.0",
    "method": "host.create",
    "params": {
      "host": "core-router-01",
      "interfaces": [{
        "type": 2,
        "main": 1,
        "useip": 1,
        "ip": "192.168.10.1",
        "dns": "",
        "port": "161",
        "details": {
          "version": 2,
          "bulk": 1,
          "community": "{$SNMP_COMMUNITY}"
        }
      }],
      "groups": [{"groupid": "1"}],
      "templates": [{"templateid": "10001"}]
    },
    "auth": "ZABBIX_API_TOKEN",
    "id": 1
  }' \
  https://zabbix.example.com/api_jsonrpc.php
```

### Zabbix Agent Configuration (Linux Servers)

```ini
# /etc/zabbix/zabbix_agentd.conf
Server=192.168.100.100
ServerActive=192.168.100.100
Hostname=monitoring-server
RefreshActiveChecks=120
Timeout=30
LogFile=/var/log/zabbix/zabbix_agentd.log

# UserParameter for custom metrics
UserParameter=custom.interface.errors[*],/usr/bin/snmpget -v2c -c public $1 IF-MIB::ifInErrors.$2
```

## Macros & Templates

Create the following macros in your Zabbix template:

| Macro                | Default Value | Description              |
|----------------------|---------------|--------------------------|
| {$SNMP_COMMUNITY}    | public        | SNMP read community      |
| {$SNMP_VERSION}      | 2c            | SNMP protocol version    |
| {$CPU_CRIT}          | 90            | CPU critical threshold   |
| {$MEM_CRIT}          | 90            | Memory critical threshold|
| {$IF_UTIL_WARN}      | 80            | Interface usage warning  |

## Testing

### Test SNMP Connectivity
```bash
# Walk OID
snmpwalk -v2c -c public 192.168.10.1 .1.3.6.1.2.1.1

# Get specific OID
snmpget -v2c -c public 192.168.10.1 .1.3.6.1.2.1.1.5.0

# SNMP v3
snmpwalk -v3 -l authPriv -u monitor -a SHA -A AuthPass123 -x AES -X PrivPass123 192.168.10.1
```

### Test Zabbix Agent
```bash
zabbix_get -s 192.168.100.100 -p 10050 -k "system.cpu.load"
zabbix_get -s 192.168.100.100 -p 10050 -k "net.if.in[eth0]"
```

# Ippon UPS by SNMP

## Overview

Template for Ippon online UPS with a Network Management Card (NMC), monitored over SNMP.
It uses the standard UPS-MIB (RFC 1628, `1.3.6.1.2.1.33`) and the Ippon enterprise branch (`1.3.6.1.4.1.935.10.1.1`).

The template was built from real `snmpwalk` output (mib-2 and enterprises) of an  Ippon Smart Winner 3000 , 3000 VA, `ON-LINE` model with NMC firmware 3.1.0.0.
The meaning of the enterprise OIDs was inferred from the returned values and has not been checked against vendor documentation.

## Requirements

Zabbix version: 8.0 and higher.

## Tested versions

This template has been tested on:
- Ippon 45xx (ON-LINE, 3000 VA), NMC firmware 3.1.0.0

## Configuration

> Zabbix should be configured according to the instructions in the [Templates out of the box](https://www.zabbix.com/documentation/current/manual/config/templates_out_of_the_box) section.

## Setup

1. Enable SNMP on the NMC and allow the Zabbix server/proxy to read it (SNMPv3 `authPriv` was used for testing).
2. Create a host for the UPS with an SNMP interface.
3. Link the template **Ippon UPS by SNMP** to the host.
4. Adjust the macros below if needed.

## Zabbix configuration

No specific Zabbix configuration is required.

### Macros used

|Name|Description|Default|
|----|-----------|-------|
|{$UPS.CAPACITY.WARN}|Battery charge, %: warning below|`50`|
|{$UPS.CAPACITY.CRIT}|Battery charge, %: critical below|`20`|
|{$UPS.LOAD.MAX}|Output load, %: warning above|`80`|
|{$UPS.TEMP.MAX}|UPS temperature, °C: warning above|`40`|
|{$UPS.INPUT.VOLTAGE.MIN}|Input voltage, V: warning below|`187`|
|{$UPS.INPUT.VOLTAGE.MAX}|Input voltage, V: warning above|`253`|
|{$UPS.NODATA.TIMEOUT}|Time without SNMP data before alerting|`5m`|

### Template links

|Name|
|----|
|ICMP Ping|

### Discovery rules

There are no discovery rules in this template.

### Items collected

|Name|Description|Type|Key and additional info|
|----|-----------|----|-----------------------|
|UPS: Manufacturer|OID `1.3.6.1.2.1.33.1.1.1.0`|`SNMP agent`|ups.manufacturer<p>Update: 1h</p>|
|UPS: Model|OID `1.3.6.1.2.1.33.1.1.2.0`|`SNMP agent`|ups.model<p>Update: 1h</p>|
|UPS: Software version|OID `1.3.6.1.2.1.33.1.1.3.0`|`SNMP agent`|ups.software.version<p>Update: 1h</p>|
|UPS: NMC agent version|OID `1.3.6.1.2.1.33.1.1.4.0`|`SNMP agent`|ups.agent.version<p>Update: 1h</p>|
|UPS: Name|OID `1.3.6.1.2.1.33.1.1.5.0`|`SNMP agent`|ups.name<p>Update: 1h</p>|
|NMC: Description|OID `1.3.6.1.2.1.1.1.0`|`SNMP agent`|nmc.descr<p>Update: 1h</p>|
|NMC: Location|OID `1.3.6.1.2.1.1.6.0`|`SNMP agent`|nmc.location<p>Update: 1h</p>|
|NMC: Uptime|OID `1.3.6.1.2.1.1.3.0`|`SNMP agent`|nmc.uptime<p>Preprocessing: Multiplier: 0.01</p>|
|UPS: Output source|OID `1.3.6.1.2.1.33.1.4.1.0`|`SNMP agent`|ups.output.source|
|UPS: Active alarms|OID `1.3.6.1.2.1.33.1.6.1.0`|`SNMP agent`|ups.alarms|
|UPS: Last self-test result|OID `1.3.6.1.2.1.33.1.7.3.0`|`SNMP agent`|ups.test.result|
|UPS: Battery status|OID `1.3.6.1.2.1.33.1.2.1.0`|`SNMP agent`|ups.battery.status|
|UPS: Time on battery|OID `1.3.6.1.2.1.33.1.2.2.0`|`SNMP agent`|ups.battery.time.on.battery|
|UPS: Estimated runtime remaining|OID `1.3.6.1.2.1.33.1.2.3.0`|`SNMP agent`|ups.battery.minutes.remaining<p>Preprocessing: Discard `-1`</p>|
|UPS: Battery capacity|OID `1.3.6.1.2.1.33.1.2.4.0`|`SNMP agent`|ups.battery.capacity|
|UPS: Battery voltage|OID `1.3.6.1.2.1.33.1.2.5.0`|`SNMP agent`|ups.battery.voltage<p>Preprocessing: Multiplier: 0.1</p>|
|UPS: Temperature|OID `1.3.6.1.4.1.935.10.1.1.2.2.0`|`SNMP agent`|ups.temperature<p>Preprocessing: Discard `-1`, Multiplier: 0.1</p>|
|UPS: Input lines|OID `1.3.6.1.2.1.33.1.3.2.0`|`SNMP agent`|ups.input.lines<p>Update: 1h</p>|
|UPS: Input bad-line events|OID `1.3.6.1.2.1.33.1.3.1.0`|`SNMP agent`|ups.input.bads|
|UPS: Input frequency|OID `1.3.6.1.2.1.33.1.3.3.1.2.1`|`SNMP agent`|ups.input.frequency<p>Preprocessing: Multiplier: 0.1</p>|
|UPS: Input voltage|OID `1.3.6.1.4.1.935.10.1.1.2.16.1.3.1`|`SNMP agent`|ups.input.voltage<p>Preprocessing: Multiplier: 0.1</p>|
|UPS: Output frequency|OID `1.3.6.1.2.1.33.1.4.2.0`|`SNMP agent`|ups.output.frequency<p>Preprocessing: Multiplier: 0.1</p>|
|UPS: Output voltage|OID `1.3.6.1.4.1.935.10.1.1.2.18.1.3.1`|`SNMP agent`|ups.output.voltage<p>Preprocessing: Multiplier: 0.1</p>|
|UPS: Output load|OID `1.3.6.1.2.1.33.1.4.4.1.5.1`|`SNMP agent`|ups.output.load|
|UPS: Rated power|OID `1.3.6.1.2.1.33.1.9.5.0`|`SNMP agent`|ups.rating.va<p>Update: 1h</p>|
|UPS: Nominal output voltage|OID `1.3.6.1.2.1.33.1.9.3.0`|`SNMP agent`|ups.config.output.voltage<p>Update: 1h</p>|
|UPS: Nominal output frequency|OID `1.3.6.1.2.1.33.1.9.4.0`|`SNMP agent`|ups.config.output.frequency<p>Update: 1h</p><p>Preprocessing: Multiplier: 0.1</p>|
|UPS: Low battery time setting|OID `1.3.6.1.2.1.33.1.9.7.0`|`SNMP agent`|ups.config.low.battery.time<p>Update: 1h</p>|
|UPS: Audible alarm|OID `1.3.6.1.2.1.33.1.9.8.0`|`SNMP agent`|ups.config.audible<p>Update: 1h</p>|
|UPS: Operating mode|OID `1.3.6.1.4.1.935.10.1.1.2.1.0`|`SNMP agent`|ups.status|
|UPS: Load segment 1|OID `1.3.6.1.4.1.935.10.1.1.5.5.0`|`SNMP agent`|ups.load.segment.1|
|UPS: Load segment 2|OID `1.3.6.1.4.1.935.10.1.1.5.10.0`|`SNMP agent`|ups.load.segment.2|
|UPS: Overload threshold|OID `1.3.6.1.4.1.935.10.1.1.2.11.0`|`SNMP agent`|ups.output.over.load.set<p>Update: 1h</p>|
|UPS: Over-temperature threshold|OID `1.3.6.1.4.1.935.10.1.1.2.12.0`|`SNMP agent`|ups.battery.over.temperature.set<p>Update: 1h</p><p>Preprocessing: Multiplier: 0.1</p>|
|UPS: Battery cells|OID `1.3.6.1.4.1.935.10.1.1.3.7.0`|`SNMP agent`|ups.battery.cell<p>Update: 1h</p>|
|UPS: Battery modules|OID `1.3.6.1.4.1.935.10.1.1.3.11.0`|`SNMP agent`|ups.battery.modules<p>Update: 1h</p>|
|UPS: Battery last replaced|OID `1.3.6.1.4.1.935.10.1.1.3.9.0`|`SNMP agent`|ups.battery.replaced<p>Update: 1h</p>|
|UPS: Last self-test date|OID `1.3.6.1.4.1.935.10.1.1.7.4.0`|`SNMP agent`|ups.test.date<p>Update: 1h</p>|

### Triggers

|Name|Description|Expression|Severity|
|----|-----------|----------|--------|
|NMC on {HOST.NAME} has been restarted||`last(/Ippon UPS by SNMP/nmc.uptime)<10m`|Info|
|UPS is running on battery on {HOST.NAME}|Mains power is lost, the load is powered from the battery.|`last(/Ippon UPS by SNMP/ups.output.source)=5`|High|
|UPS is on bypass on {HOST.NAME}|The load is not protected by the inverter.|`last(/Ippon UPS by SNMP/ups.output.source)=4`|Average|
|UPS output is off on {HOST.NAME}||`last(/Ippon UPS by SNMP/ups.output.source)=2`|Disaster|
|No SNMP data from UPS on {HOST.NAME}||`nodata(/Ippon UPS by SNMP/ups.output.source,{$UPS.NODATA.TIMEOUT})=1`|Average|
|UPS has active alarms on {HOST.NAME} ({ITEM.LASTVALUE})|See the alarm table 1.3.6.1.2.1.33.1.6.2 on the device.|`last(/Ippon UPS by SNMP/ups.alarms)>0`|Warning|
|UPS self-test failed on {HOST.NAME}||`last(/Ippon UPS by SNMP/ups.test.result)=2 or last(/Ippon UPS by SNMP/ups.test.result)=3`|Average|
|Battery is low on {HOST.NAME}||`last(/Ippon UPS by SNMP/ups.battery.status)=3`|High|
|Battery is depleted on {HOST.NAME}||`last(/Ippon UPS by SNMP/ups.battery.status)=4`|Disaster|
|Battery charge is critical on {HOST.NAME} ({ITEM.LASTVALUE})||`last(/Ippon UPS by SNMP/ups.battery.capacity)<{$UPS.CAPACITY.CRIT}`|High|
|Battery charge is low on {HOST.NAME} ({ITEM.LASTVALUE})||`last(/Ippon UPS by SNMP/ups.battery.capacity)<{$UPS.CAPACITY.WARN}`|Average|
|High UPS temperature on {HOST.NAME} ({ITEM.LASTVALUE})||`min(/Ippon UPS by SNMP/ups.temperature,5m)>{$UPS.TEMP.MAX}`|Warning|
|UPS input voltage is out of range on {HOST.NAME} ({ITEM.LASTVALUE})||`min(/Ippon UPS by SNMP/ups.input.voltage,2m)<{$UPS.INPUT.VOLTAGE.MIN} or max(/Ippon UPS by SNMP/ups.input.voltage,2m)>{$UPS.INPUT.VOLTAGE.MAX}`|Warning|
|High UPS load on {HOST.NAME} ({ITEM.LASTVALUE})||`min(/Ippon UPS by SNMP/ups.output.load,5m)>{$UPS.LOAD.MAX}`|Warning|
|UPS fault on {HOST.NAME}||`last(/Ippon UPS by SNMP/ups.status)=7`|High|
|UPS operating mode changed on {HOST.NAME}||`change(/Ippon UPS by SNMP/ups.status)<>0`|Info|
|UPS load above device threshold on {HOST.NAME} ({ITEM.LASTVALUE})||`min(/Ippon UPS by SNMP/ups.output.load,2m)>last(/Ippon UPS by SNMP/ups.output.over.load.set)`|High|

## Feedback

Please report any issues with the template, ideally with the output of `snmpwalk` for your UPS model.

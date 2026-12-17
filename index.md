---
layout: default
---

This project demonstrates **how to detect and investigate brute force and malware attacks** using a cloud-based environment. The project was hosted on **Vultr**, where I set up an `ELK stack (Elasticsearch, Logstash, Kibana)`, performed _attacks_, and configured automated _alerts_ and _dashboards_ to monitor activity.

### Overview

*   **Platform: Vultr (Cloud)**
*   **Tools Used: ELK (Elasticsearch, Logstash, Kibana), Mythic C2, Sysmon, Ticketing System**
*   **Key Skills: SIEM setup, log ingestion, threat detection, incident response, dashboard creation, alert configuration**

# 1. ELK Setup and Sysmon Log Ingestion

## ELK Stack Installation Confirmation
To set up the ELK stack, we installed Elasticsearch, Logstash, and Kibana on a Vultr server. These tools allow us to centralize, analyze, and visualize logs from multiple endpoints. Sysmon logs were collected to detect security incidents.

**Commands for ELK Installation:**

```bash
# Install Elasticsearch
sudo apt-get update
sudo apt-get install elasticsearch

# Install Logstash
sudo apt-get install logstash

# Install Kibana
sudo apt-get install kibana

# Start services
sudo systemctl start elasticsearch
sudo systemctl start logstash
sudo systemctl start kibana
```

## Sysmon Logs in Kibana

Sysmon (System Monitor) was deployed on endpoints to collect detailed system logs, which were then sent to Logstash for processing and forwarded to Elasticsearch for storage. Logs were visualized in Kibana dashboards.

**Sysmon Installation:**
```powershell
# Install Sysmon
Sysmon -accepteula -i sysmonconfig.xml

# Confirm Sysmon is running
Get-Service -Name Sysmon
```

**Logstash Configuration for Sysmon Logs:**
```bash
# /etc/logstash/conf.d/sysmon.conf
input {
  beats {
    port => 5044
  }
}
filter {
  xml {
    source => "message"
    target => "parsed"
  }
}
output {
  elasticsearch {
    hosts => ["localhost:9200"]
    index => "sysmon-%{+YYYY.MM.dd}"
  }
}
```
## Logical Diagram
Data flows from the endpoints to the ELK stack, where it is processed, stored and visualized:

```text
Windows endpoint (Sysmon) --Winlogbeat--> Logstash :5044 --> Elasticsearch (sysmon-*) --> Kibana
                                                                     |
                                                     detection rules --> email + ticket
```

# 2. Brute Force Attack Detection

## Kibana Alerts for Brute Force Attacks

To detect brute force attacks, we set up alerts in Kibana to monitor failed login attempts over a certain threshold. The detection was based on log patterns from SSH or RDP brute force attempts.

**Detection logic (Kibana threshold rule):**

The rule groups failed authentications by source IP and fires when one IP
crosses the threshold inside the look-back window.

```text
Rule type:   Threshold
Index:       sysmon-*, auth-*
Query (KQL): event.category : "authentication" and event.outcome : "failure"
Group by:    source.ip
Threshold:   >= 10 events
Look-back:   5 minutes
Action:      email the analyst + open a ticket (see section 4)
```

The same rule covers SSH failures on the Linux host and RDP failures on the
Windows endpoint (Windows Security event ID 4625).

## Brute Force Activity Dashboard in Kibana
A custom dashboard was created in Kibana to visualize failed login attempts. This dashboard showed attack frequency, IP addresses involved, and success/failure rates.

# 3. Command and Control (C2) Attack Detection

## Mythic C2 Server Setup
For the Command and Control (C2) simulation, a Mythic C2 server was deployed to simulate communication between the attacker’s machine and compromised endpoints. This allowed us to generate malicious traffic for detection.

**Mythic C2 Installation:**
```bash
git clone https://github.com/its-a-feature/Mythic.git
cd Mythic
sudo ./start_mythic.sh
```
## C2 Attack Logs in Kibana
The ELK stack was configured to collect and monitor logs related to C2 communications. The data was processed and indexed into Elasticsearch, and alerts were set up to monitor suspicious outbound traffic patterns.

## Kibana Dashboard Visualizing C2 Activity
A dashboard was set up to visualize C2 activity by tracking unusual outbound connections, DNS requests, and data exfiltration attempts. This dashboard provided a detailed view of all suspicious C2-related activities.

# 4. Ticketing System Integration

## Ticket Creation from Kibana Alerts
When a security alert was triggered (e.g., brute force or C2 activity), the system automatically created a ticket in the ticketing system to ensure the incident was tracked and handled by the security team.

**Alert action (webhook to the ticketing system):**

Each detection rule has a webhook connector action that posts the alert
context to the ticketing system's API, so every alert becomes a tracked ticket.

```json
{
  "method": "POST",
  "url": "https://ticketing.example.com/api/tickets",
  "body": {
    "ticket_type": "security_alert",
    "rule": "{{rule.name}}",
    "host": "{{context.alerts.0.host.name}}",
    "message": "{{context.reason}}",
    "detected_at": "{{date}}"
  }
}
```
## Ticketing System Interface with Active Incident Tickets
The ticketing system displayed a list of active tickets, categorized by priority, type, and status. Each ticket contained detailed information about the alert, along with suggested investigation steps.

# Cloud Threat Hunter

**Real-time detection of brute-force and C2 attacks in a cloud SOC lab.**

An ELK stack (Elasticsearch, Logstash, Kibana) on a Vultr server, fed by Sysmon
from Windows endpoints. Attacks were simulated (SSH/RDP brute force, Mythic C2),
detected with Kibana rules and dashboards, and turned into tickets automatically.

**[Read the full write-up](https://jeremiaheze.github.io/CloudThreatHunter.github.io/)**

| | |
|---|---|
| **Platform** | Vultr (cloud) |
| **Tools** | Elasticsearch, Logstash, Kibana, Sysmon, Mythic C2, ticketing system |
| **Skills** | SIEM setup, log ingestion, detection engineering, dashboards, alerting, incident response |

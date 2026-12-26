# Wazuh-SIEM-Home-SOC-Lab
Endpoint Security Monitoring and Failed Login Detection Using Wazuh SIEM
Endpoint Security Monitoring Using Wazuh SIEM

Project Overview:

A Home SOC Lab built to monitor Windows endpoint security events and investigate authentication failures using Wazuh SIEM.

Lab Architecture:
- Windows endpoint with Wazuh Agent
- Ubuntu Server running Wazuh Manager
- Wazuh Indexer
- Wazuh Dashboard
- Filebeat for alert forwarding in this lab setup

Key Implementations:
- Wazuh Agent installation and registration
- Windows security event monitoring
- Failed login detection (Event ID 4625)
- Repeated authentication failure investigation
- Successful login event correlation (Event ID 4624)
- Basic SOC incident investigation

Investigation Findings:
- Target account: "soc_test"
- Failed login events observed: 3
- Failure status: "0xc000006a" (incorrect password)
- Source address: "127.0.0.1"

Tools Used:

Wazuh SIEM, Ubuntu Linux, Windows, Filebeat, VirtualBox.

Learning Outcomes:
- SIEM monitoring
- Windows event log analysis
- Authentication investigation
- Alert correlation
- Basic incident documentation

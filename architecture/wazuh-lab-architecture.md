Wazuh SIEM Home Lab Architecture

Lab Components

1. Windows Endpoint: Generates Windows Security Events.
2. Wazuh Agent: Collects and forwards endpoint security events.
3. Ubuntu Server: Hosts Wazuh Manager, Wazuh Indexer and Wazuh Dashboard.
4. Filebeat: Forwards Wazuh alerts to the indexer in this lab setup.
5. Wazuh Dashboard: Provides security monitoring, Threat Hunting and event investigation.

Monitoring Workflow

Windows Endpoint → Wazuh Agent → Wazuh Manager → Filebeat → Wazuh Indexer → Wazuh Dashboard

Security Monitoring Use Case

Windows Event ID 4625 is monitored to identify failed login attempts. Event ID 4624 is used to investigate successful logins.

Lab Environment

- Virtualization: Oracle VirtualBox
- Endpoint OS: Windows
- Server OS: Ubuntu Linux
- SIEM: Wazuh

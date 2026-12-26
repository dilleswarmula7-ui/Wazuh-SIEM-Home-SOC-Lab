Wazuh Setup and Monitoring Documentation

1. Project Objective

Build a home SOC lab to monitor Windows endpoint security events and investigate authentication failures using Wazuh SIEM.

2. Environment

- Windows endpoint VM
- Ubuntu Wazuh server VM
- Oracle VirtualBox
- Wazuh Agent
- Wazuh Manager
- Wazuh Indexer
- Wazuh Dashboard
- Filebeat

3. Implementation

- Installed and configured Wazuh components.
- Registered the Windows endpoint agent.
- Verified agent connectivity.
- Enabled Windows security event monitoring.
- Verified Filebeat alert forwarding.
- Viewed endpoint events in Wazuh Threat Hunting.

4. Detection and Investigation

Used the following Windows Security Event IDs:

- 4625: Failed logon.
- 4624: Successful logon.

Investigated failed logins for the test account "soc_test".

5. Skills Demonstrated

- SIEM monitoring
- Windows event log analysis
- Linux service management
- Endpoint monitoring
- Authentication investigation
- Basic SOC documentation

SOC Incident Investigation Report

1. Incident Title

Windows Failed Login Detection Using Wazuh SIEM

2. Investigation Summary

A controlled security test was performed on a Windows endpoint to generate failed authentication events. Wazuh SIEM was used to monitor and investigate the events.

3. Lab Environment

- SIEM: Wazuh
- Endpoint: Windows
- Server: Ubuntu Linux
- Agent: windows-endpoints
- Agent ID: 001

4. Observed Events

Field| Finding
Event ID| 4625
Target account| soc_test
Failed attempts observed| 3
Failure reason| Incorrect password
SubStatus| 0xc000006a
Source address| 127.0.0.1

5. Investigation

Three failed login events associated with the test account were identified. The events were reviewed in Wazuh Threat Hunting.

A successful login event (4624) for the test account was also located in Windows Event Viewer, and the correlation exercise was completed.

6. Security Impact

Repeated authentication failures can indicate password-entry mistakes or potentially suspicious login activity. Further investigation is required before classifying activity as an attack.

7. Recommendations

- Monitor repeated authentication failures.
- Investigate unusual login patterns.
- Review successful logins after suspicious failures.
- Apply account lockout policies where appropriate.
- Maintain regular security event monitoring.

8. Conclusion

The lab demonstrated Windows authentication event collection, SIEM monitoring, failed login investigation and basic event correlation using Wazuh.

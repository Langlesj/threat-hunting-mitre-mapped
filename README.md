Overview

This repository demonstrates proactive cybersecurity threat hunting aligned with real Security Operations Center (SOC) practices.

Rather than relying only on alerts, threat hunting investigates hidden or stealthy attacker behavior using:

SIEM log analysis

Hypothesis-driven investigation

MITRE ATT&CK technique mapping

Historical event correlation

The objective is to showcase analyst-level defensive thinking used in enterprise security environments.

Threat Hunting Methodology

Each hunt follows a structured workflow:

Form a Hypothesis
Example: An attacker may be using PowerShell for stealthy execution.

Collect Relevant Logs
Windows Event Logs, Sysmon telemetry, authentication activity, and network connections.

Search for Suspicious Patterns
Use SIEM queries to detect anomalies or known attacker behaviors.

Correlate Events Across Systems
Reconstruct attacker timelines and movement between hosts.

Map Findings to MITRE ATT&CK
Identify techniques such as:

T1059 – Command and Scripting Interpreter

T1078 – Valid Accounts

T1021 – Remote Services

Document Evidence and Risk Level
Determine whether activity indicates compromise or benign behavior.

Recommend Defensive Improvements
Detection rules, logging changes, or security hardening actions.

Planned Threat Hunts

This repository will include investigations such as:

Suspicious PowerShell execution patterns

Credential misuse or abnormal login behavior

Persistence through scheduled tasks or registry changes

Lateral movement between Windows hosts

Indicators of ransomware staging activity

Each hunt documents:

Hypothesis

Data sources

Query logic

Findings

MITRE mapping

Defensive recommendations

Skills Demonstrated

Proactive threat hunting strategy

Advanced SIEM log querying and correlation

MITRE ATT&CK analytical mapping

Attacker behavior reconstruction

Security risk evaluation and reporting

Defensive detection improvement planning

Future Enhancements

Planned expansions include:

Automated hunt queries using Python

Sigma rule creation for detections

Visualization dashboards for hunt results

Cross-host timeline reconstruction

Integration with incident response workflows

Author

Stephen Langley
SOC Analyst | Cybersecurity Detection & Incident Response

LinkedIn:
https://www.linkedin.com/in/stephenlangley1

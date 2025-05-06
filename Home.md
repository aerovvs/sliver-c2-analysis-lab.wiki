# Sliver C2 Analysis Lab

## Introduction

This wiki documents my analysis of the Sliver command and control (C2) framework, an open-source adversary emulation platform developed by BishopFox. The Sliver framework is used by both red teams for legitimate security testing and by threat actors for malicious purposes.

This lab was conducted in a controlled environment to analyze the behavior, capabilities, and detection methods for this C2 framework.

## Lab Environment

- **Target System**: Windows Server 2016 (VM)
- **Monitoring Solution**: LimaCharlie EDR
- **Malware Analysis Tools**: YARA rules, PowerShell, Process and network monitoring tools
- **C2 Infrastructure**: Sliver implant ("QUICK_GRASSHOPPER") connecting to 10.0.29.82

## Purpose

This lab demonstrates:
- How to detect and analyze C2 communication
- Techniques for creating custom detection rules
- Behavioral analysis of command execution
- Common post-exploitation activities
- Proper incident response procedures

## Lab Documentation

This Wiki contains detailed analysis across the following sections:

1. [Technical Analysis](./Technical-Analysis) - Detailed analysis of the Sliver implant
2. [Network Analysis](./Network-Analysis) - Analysis of C2 communications
3. [Detection Strategy](./Detection-Strategy) - YARA rules and detection methods
4. [IOCs](./IOCs) - Indicators of Compromise
5. [Remediation Guide](./Remediation-Guide) - Response procedures
6. [Hands-on Walkthrough](./HandsOn-Walkthrough) - Personal walkthrough

## Skills Demonstrated

- Malware behavioral analysis
- YARA rule creation and implementation
- EDR platform configuration
- Memory forensics
- Network traffic analysis
- Incident response procedures

## MITRE ATT&CK Techniques Observed

- T1059: Command and Scripting Interpreter
- T1057: Process Discovery
- T1082: System Information Discovery
- T1033: System Owner/User Discovery
- T1003: OS Credential Dumping
- T1071: Application Layer Protocol
- T1105: Ingress Tool Transfer
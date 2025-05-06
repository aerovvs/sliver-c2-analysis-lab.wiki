# Sliver C2 Framework Analysis: My Step-by-Step Lab Walkthrough
## Introduction
This document provides a detailed analysis of the Sliver command and control (C2) framework conducted in a controlled lab environment. As I prepare to graduate with my Computer Science degree and enter the cybersecurity field, I created this lab to gain hands-on experience with malware analysis, detection engineering, and incident response. Despite not having formal internships during my studies, this practical experience demonstrates my ability to analyze sophisticated threat tools and implement effective detection strategies.

## Lab Preparation
Before beginning the analysis shown in the screenshots, I created an account on the LimaCharlie EDR platform and established an organization. I configured the platform to monitor my lab environment, which consisted of a Windows Server 2016 virtual machine.
The LimaCharlie platform provided capabilities for artifact collection and PCAP capture, allowing for comprehensive monitoring of system activities. I configured the retention settings to maintain data for 10 days, ensuring sufficient time for analysis.

![](https://github.com/aerovvs/sliver-c2-analysis-lab/blob/main/screenshots/image48.png)
![](https://github.com/aerovvs/sliver-c2-analysis-lab/blob/main/screenshots/image34.png)
![](https://github.com/aerovvs/sliver-c2-analysis-lab/blob/main/screenshots/image49.png)

## Sliver C2 Framework Implementation
The Sliver framework is an open-source adversary emulation/red team platform developed by BishopFox. In my lab, I observed the framework running on a Linux system with its distinctive ASCII art logo displayed during initialization. The framework provides operators with powerful capabilities for command and control operations.
I examined the framework's status and update information, noting that it was running on a Linux system with Ubuntu Pro. The system displayed information about available updates, with the last update performed on March 5, 2025. The Sliver server was properly initialized and ready to accept connections.

![](https://github.com/aerovvs/sliver-c2-analysis-lab/blob/main/screenshots/image8.jpg)
![](https://github.com/aerovvs/sliver-c2-analysis-lab/blob/main/screenshots/image13.png)

## Implant Deployment and Execution
After preparing the environment, I obtained the Sliver implant executable named "QUICK_GRASSHOPPER.exe" through a browser download. The browser displayed security warnings about the file, indicating it wasn't commonly downloaded - a typical behavior for potential malware.
Upon successful download, I executed the implant, which established a connection to its command and control server. The Sliver framework console displayed information about the newly established session, including a unique session ID and connection details.

![](https://github.com/aerovvs/sliver-c2-analysis-lab/blob/main/screenshots/image15.jpg)
![](https://github.com/aerovvs/sliver-c2-analysis-lab/blob/main/screenshots/image16.jpg)
![](https://github.com/aerovvs/sliver-c2-analysis-lab/blob/main/screenshots/image18.jpg)
![](https://github.com/aerovvs/sliver-c2-analysis-lab/blob/main/screenshots/image5.jpg)

## Session Information, System Reconnaissance, and Network Communications Analysis
Once the connection was established, I examined the session details through the Sliver console. The session information revealed that the implant was operating on a Windows Server 2016 system (build 20348) with x86_64 architecture. The implant had connected from hostname EC2AMAZ-2BUU2T2 to the C2 server at 10.0.29.82.
I used various commands to gather system information, including:

info - Retrieved detailed session information
whoami - Confirmed the implant was running as "NT AUTHORITY\SYSTEM"
pwd - Determined the current working directory (C:\Users\Administrator\Downloads)

The high-privilege context (SYSTEM) indicated that the implant had obtained administrative access to the target system, allowing for unrestricted operations.

To understand the implant's communication patterns, I executed the netstat command to examine active network connections. The output revealed multiple TCP connections between the compromised system and the C2 server at 10.0.29.82, primarily using port 80.
The connections displayed various states, with many in TIME_WAIT status, indicating frequent communication attempts. This pattern is characteristic of C2 beaconing behavior, where the implant regularly checks in with its control server for new commands.
Additional connections to external resources were observed, including communications with googleusercontent.com and other destinations, which could indicate attempts to blend the malicious traffic with legitimate web browsing activities.

![](https://github.com/aerovvs/sliver-c2-analysis-lab/blob/main/screenshots/image1.jpg)
![](https://github.com/aerovvs/sliver-c2-analysis-lab/blob/main/screenshots/image10.png)
![](https://github.com/aerovvs/sliver-c2-analysis-lab/blob/main/screenshots/image9.png)
![](https://github.com/aerovvs/sliver-c2-analysis-lab/blob/main/screenshots/image26.png)

## Process Analysis and System Enumeration
I examined the process structure of the system to understand how the implant integrated with the operating environment. The process tree revealed various Windows system processes, including services.exe with multiple child processes.
The smartscreen.exe highlighted in red showcases what a potential attacker might see when trying to identify any defenses that might defend against their attacks or malware. The QUICK_GRASSHOPPER.exe process was identified within the msedge.exe process hierarchy, suggesting potential process injection or masquerading techniques to evade detection. The process was running with PID 3420 and consuming approximately 32.19% CPU resources. We can also see by looking at the network activity some suspicious activity. Additionally, using VirusTotal, we can also see that, since we made a brand new malware on the attacker end, it is not a recognized malware in their system. This is an important lesson for SOC analysts because, although it may not be found, that doesn't necessarily mean it is not malicious.  

![](https://github.com/aerovvs/sliver-c2-analysis-lab/blob/main/screenshots/image25.png)
![](https://github.com/aerovvs/sliver-c2-analysis-lab/blob/main/screenshots/image42.png)
![](https://github.com/aerovvs/sliver-c2-analysis-lab/blob/main/screenshots/image20.png)
![](https://github.com/aerovvs/sliver-c2-analysis-lab/blob/main/screenshots/image2.png)
![](https://github.com/aerovvs/sliver-c2-analysis-lab/blob/main/screenshots/image19.png)
![](https://github.com/aerovvs/sliver-c2-analysis-lab/blob/main/screenshots/image6.png)
![](https://github.com/aerovvs/sliver-c2-analysis-lab/blob/main/screenshots/image51.png)
![](https://github.com/aerovvs/sliver-c2-analysis-lab/blob/main/screenshots/image17.png)
![](https://github.com/aerovvs/sliver-c2-analysis-lab/blob/main/screenshots/image37.png)
![](https://github.com/aerovvs/sliver-c2-analysis-lab/blob/main/screenshots/image30.png)

## Malicious Activity Simulation
To understand the implant's capabilities, I observed several actions that simulated malicious activities:

Command Execution: Remote commands were executed through the implant, demonstrating its ability to control the system.
Credential Access Attempt: The command vssadmin delete shadows /all was executed, which is a common technique used by attackers to delete Volume Shadow Copies that might contain backup credentials or allow for system recovery.
LSASS Access: The command execute runll32.exe C:\\Windows\\System32\\comsvcs.dll, MiniDump 636 C:\\Windows\\Temp\\lsass.dmp full was used to attempt credential dumping from the LSASS process.

These activities represent typical post-exploitation actions that threat actors might perform after gaining access to a system.

## Detection Engineering
Based on the observed behaviors, I implemented several detection strategies in LimaCharlie:

YARA Rules: I created and implemented YARA rules specifically designed to detect the Sliver implant. These included:

sliver_github_file_paths_function_names - A rule created by NCSC UK to detect specific strings and function names associated with Sliver
sliver_strings - A simpler rule focusing on obvious string patterns like "/sliver/" and "sliverpb"


Behavior-Based Detection:

LSASS Access Monitoring: Rules to detect attempts to access the LSASS process memory
VSS Deletion Detection: A rule named "vss_deletion_kill.it" to identify attempts to delete Volume Shadow Copies
Process Execution Monitoring: Rules to detect suspicious processes launched from unusual locations like the Downloads directory

These detection mechanisms provided comprehensive coverage for identifying the Sliver implant and its activities, demonstrating effective security monitoring practices.

## Testing and Verification
To verify the effectiveness of the detection rules, I monitored the system for alerts triggered by the implant's activities. The LimaCharlie platform successfully detected several suspicious behaviors:

YARA Detection in Memory: The YARA rules successfully identified the Sliver patterns in the running process memory.
VSS Deletion Detection: The attempt to delete Volume Shadow Copies was detected by the custom rule.
Execution from Downloads: The execution of the implant from the Downloads directory was flagged as suspicious.
LSASS Access: Attempts to access the LSASS process were detected and alerted.

These detections confirmed that the implemented rules were effective in identifying the various stages of the attack, from initial execution to post-exploitation activities.

## Conclusion
This comprehensive analysis of the Sliver C2 framework provided valuable hands-on experience in several critical cybersecurity domains:

Malware Analysis: Understanding the behavior and capabilities of a sophisticated command and control framework.
Detection Engineering: Creating effective detection rules using YARA and behavior-based monitoring.
Network Analysis: Identifying suspicious communication patterns characteristic of C2 beaconing.
Incident Response: Documenting indicators of compromise and malicious activities.

![](https://github.com/aerovvs/sliver-c2-analysis-lab/blob/main/screenshots/image53.jpg)
![](https://github.com/aerovvs/sliver-c2-analysis-lab/blob/main/screenshots/image7.jpg)
![](https://github.com/aerovvs/sliver-c2-analysis-lab/blob/main/screenshots/image33.png)
![](https://github.com/aerovvs/sliver-c2-analysis-lab/blob/main/screenshots/image40.png)
![](https://github.com/aerovvs/sliver-c2-analysis-lab/blob/main/screenshots/image43.png)
![](https://github.com/aerovvs/sliver-c2-analysis-lab/blob/main/screenshots/image46.png)
![](https://github.com/aerovvs/sliver-c2-analysis-lab/blob/main/screenshots/image28.png)
![](https://github.com/aerovvs/sliver-c2-analysis-lab/blob/main/screenshots/image11.png)
![](https://github.com/aerovvs/sliver-c2-analysis-lab/blob/main/screenshots/image29.png)
![](https://github.com/aerovvs/sliver-c2-analysis-lab/blob/main/screenshots/image31.png)
![](https://github.com/aerovvs/sliver-c2-analysis-lab/blob/main/screenshots/image50.png)
![](https://github.com/aerovvs/sliver-c2-analysis-lab/blob/main/screenshots/image36.png)
![](https://github.com/aerovvs/sliver-c2-analysis-lab/blob/main/screenshots/image47.png)
![](https://github.com/aerovvs/sliver-c2-analysis-lab/blob/main/screenshots/image4.png)
![](https://github.com/aerovvs/sliver-c2-analysis-lab/blob/main/screenshots/image27.png)
![](https://github.com/aerovvs/sliver-c2-analysis-lab/blob/main/screenshots/image32.png)
![](https://github.com/aerovvs/sliver-c2-analysis-lab/blob/main/screenshots/image35.png)
![](https://github.com/aerovvs/sliver-c2-analysis-lab/blob/main/screenshots/image39.png)

[Gist #1](https://gist.githubusercontent.com/ecapuano/2c59ff1ea354f1aae905d6e12dc8e25b/raw/831d7b7b6c748f05123c6ac1a5144490985a7fe6/sliver.yara)

![](https://github.com/aerovvs/sliver-c2-analysis-lab/blob/main/screenshots/image24.png)

[Gist #2](https://gist.githubusercontent.com/ecapuano/f40d5a99d19500538984bd88996cfe68/raw/12587427383def9586580647de13b4a89b9d4130/sliver%5Fbroad.yara)

![](https://github.com/aerovvs/sliver-c2-analysis-lab/blob/main/screenshots/image22.png)
![](https://github.com/aerovvs/sliver-c2-analysis-lab/blob/main/screenshots/image21.png)
![](https://github.com/aerovvs/sliver-c2-analysis-lab/blob/main/screenshots/image38.png)
![](https://github.com/aerovvs/sliver-c2-analysis-lab/blob/main/screenshots/image3.png)
![](https://github.com/aerovvs/sliver-c2-analysis-lab/blob/main/screenshots/image54.png)
![](https://github.com/aerovvs/sliver-c2-analysis-lab/blob/main/screenshots/image52.png)
![](https://github.com/aerovvs/sliver-c2-analysis-lab/blob/main/screenshots/image12.png)
![](https://github.com/aerovvs/sliver-c2-analysis-lab/blob/main/screenshots/image14.png)
![](https://github.com/aerovvs/sliver-c2-analysis-lab/blob/main/screenshots/image23.png)
![](https://github.com/aerovvs/sliver-c2-analysis-lab/blob/main/screenshots/image41.png)
![](https://github.com/aerovvs/sliver-c2-analysis-lab/blob/main/screenshots/image45.png)




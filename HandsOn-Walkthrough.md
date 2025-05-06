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




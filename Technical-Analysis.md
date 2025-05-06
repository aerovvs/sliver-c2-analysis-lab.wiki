# Technical Analysis of Sliver C2 Framework

## Initial Detection and Execution

The lab begins with the installation of a Sliver sensor on a Windows endpoint. Based on the screenshots, the executable "QUICK_GRASSHOPPER.exe" was identified as the Sliver implant. When executed, it initiated a beacon to the C2 server at IP address 10.0.29.82.

![Sliver Installation Process](../screenshots/1-sliver-installation.png)

The initial execution of the implant was flagged in the LimaCharlie EDR platform, showing:
- Process ID: 3420
- Implant name: QUICK_GRASSHOPPER
- Command & Control server: 10.0.29.82 over HTTPS (port 443)
- Initial execution timestamp: May 5, 2025 at 22:51:53 UTC

## Implant Analysis

The Sliver implant demonstrated several key capabilities typical of advanced C2 frameworks:

### Command Execution
The operator demonstrated the ability to execute various system commands including:
- `whoami` - to determine user context (revealed to be Administrator)
- `pwd` - to identify the current working directory (C:\Users\Administrator\Downloads)
- `netstat` - to enumerate network connections
- `ps` - to list running processes

![Command Execution](../screenshots/2-command-execution.png)

### Privilege Escalation
The implant operated with SYSTEM privileges, as evidenced by the token information displayed in the "info" command output. This indicates successful privilege escalation or direct execution with elevated privileges.

![Privilege Information](../screenshots/3-privilege-escalation.png)

### Process and System Enumeration
Multiple enumeration commands were executed to gather intelligence about the compromised system:
- Process listing
- Network connection discovery
- File system enumeration
- System information gathering

![System Enumeration](../screenshots/4-system-enumeration.png)

### Session Information
The detailed session information reveals:
- Session ID: 7afdf0e4-9a3d-43b3-adff-25734ef0d346
- Name: QUICK_GRASSHOPPER
- Hostname: EC2AMAZ-2BUU2T2
- Username: EC2AMAZ-2BUU2T2\Administrator
- UID: ec223f48-1318-2359-a72f-aea79e58eed2
- OS: Windows
- Version: Server 2016 build 20348 x86_64
- Arch: amd64
- Locale: en-US

### Credential Access Attempt
The operator attempted to access credential information using shadow copy manipulation:
- Executed VSS commands: `vssadmin delete shadows /all`
- Attempted to leverage Windows authentication mechanisms for credential dumping
- Used Sliver's built-in process control to interact with LSASS (Local Security Authority Subsystem Service)

![Credential Access](../screenshots/5-credential-access.png)

## Memory Analysis

The memory inspection revealed:
- Sliver process consuming approximately 32.19% CPU
- 47MB of private memory usage
- 46.6KB working set
- Running as PID 3420

![Memory Analysis](../screenshots/6-memory-analysis.png)

## Conclusions

The Sliver implant demonstrated sophisticated capabilities including:
1. Establishing encrypted C2 communications
2. Operating with elevated privileges
3. Conducting system reconnaissance
4. Attempting credential access
5. Providing interactive shell access

These capabilities align with typical post-exploitation activities conducted by both red teams and threat actors.
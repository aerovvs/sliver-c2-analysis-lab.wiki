# Indicators of Compromise (IOCs)

## File Indicators

### Executable
- Filename: QUICK_GRASSHOPPER.exe
- Path: C:\Users\Administrator\Downloads\QUICK_GRASSHOPPER.exe
- Size: 17142784 bytes
- Created: May 5, 2025 10:51 PM

## Network Indicators

### Command & Control
- IP Address: 10.0.29.82
- Port: 443 (HTTPS)
- Protocol: TCP

### Session Information
- Session ID: 7afdf0e4-9a3d-43b3-adff-25734ef0d346
- Reconnect Interval: 1m0s
- First Contact: Mon May 5 22:51:53 UTC 2025
- Last Checkin: Mon May 5 22:54:23 UTC 2025

## System Indicators

### Process Information
- Process Name: QUICK_GRASSHOPPER.exe
- PID: 3420
- Parent Process: msedge.exe
- User Context: NT AUTHORITY\SYSTEM
- Command Line: Executed from Downloads directory

### Host Information
- Hostname: EC2AMAZ-2BUU2T2
- Username: EC2AMAZ-2BUU2T2\Administrator
- OS: Windows Server 2016 build 20348 x86_64
- Architecture: amd64
- Locale: en-US

## Detection Rules

### YARA Rules
- Rule name: sliver_github_file_paths_function_names
- Rule name: sliver_strings

### LimaCharlie Rules
- Rule name: LSASS access
- Rule name: vss_deletion_kill.it
- Rule name: YARA Detection in Memory
- Rule name: YARA Scan Downloaded EXE
- Rule name: Execution from Downloads directory

## Event Timeline

| Timestamp | Event |
|-----------|-------|
| 2025-05-05 22:51:53 | Initial Sliver implant execution |
| 2025-05-05 22:52:30 | First C2 communication established |
| 2025-05-05 22:53:15 | System reconnaissance commands executed |
| 2025-05-05 22:54:02 | Attempt to delete shadow copies |
| 2025-05-05 22:54:45 | Shell access requested |
| 2025-05-05 22:55:10 | YARA detection triggered |
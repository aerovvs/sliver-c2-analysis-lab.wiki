# Detection Strategy and YARA Rules

## YARA Rules Implemented

Multiple YARA rules were implemented to detect the Sliver implant based on different characteristics:

### Rule 1: sliver_github_file_paths_function_names
Created by the NCSC UK, this rule detects Sliver Windows and Linux implants based on paths and function names within the binary. The rule matches specific strings like "/sliver/" and "sliverpb" as well as function names including:
- RevToSelfReq
- ScreenshotReq
- IfconfigReq
- SideloadReq
- InvokeMigrateReq
- KillSessionReq
- ImpersonateReq
- NamedPipesReq

rule sliver_github_file_paths_function_names {
    meta:
        author = "NCSC UK"
        description = "Detects Sliver Windows and Linux implants based on paths and function names within the binary"
    strings:
        $p1 = "/sliver/"
        $p2 = "sliverpb"
        $fn1 = "RevToSelfReq"
        $fn2 = "ScreenshotReq"
        $fn3 = "IfconfigReq"
        $fn4 = "SideloadReq"
        $fn5 = "InvokeMigrateReq"
        $fn6 = "KillSessionReq"
        $fn7 = "ImpersonateReq"
        $fn8 = "NamedPipesReq"
    condition:
        (uint32(0) == 0x464C457F or uint16(0) == 0x5A4D and uint16(uint32(0x3c)) ==
        0x4550) and (all of (p∗)or3of(p*) or 3 of (
p∗)or3of(fn*))
}

### Rule 2: sliver_strings
A simpler rule focused on obvious strings within the Sliver implant:
rule sliver_strings {
meta:
author = "Eric Capuano, inspired by NCSC UK"
description = "Detects Sliver Windows and Linux implants based on obvious strings within - not tested at scale, but it's probably good :)"
strings:
$p1 = "/sliver/"
$p2 = "sliverpb"
condition:
all of ($p*)
}

### LimaCharlie Detection Rules

In addition to YARA rules, several LimaCharlie detection rules were created:

1. **LSASS Access Rule**: Detects attempts to access the LSASS process memory, which is a common technique for credential dumping.

2. **VSS Deletion Kill Rule**: Detects attempts to delete Volume Shadow Copies, which is often done to prevent recovery and remove evidence.

event: NEW_PROCESS
op: and
rules:

op: exists
path: event/FILE_PATH
value: C:\Windows\system32\vssadmin.exe
op: is
path: event/COMMAND_LINE
value: "C:\Windows\system32\vssadmin.exe" delete shadows /all

3. **YARA Detection in Memory**: Rule to detect the Sliver patterns in running process memory.

4. **YARA Scan Downloaded EXE**: Rule to scan new executable files downloaded to the system.

5. **YARA Scan Process Launched from Downloads directory**: Rule to monitor for suspicious processes launched from the Downloads folder.

## Detected Behaviors

The detection rules successfully identified several suspicious behaviors:
- LSASS access attempts
- Shadow copy deletion
- System file enumeration
- Network connection establishment to unusual destinations
- Command line execution of suspicious processes

## Effective Detection Strategies

The most effective detection strategies for Sliver C2 included:
1. YARA scanning of files and memory
2. Behavioral monitoring for suspicious command execution
3. Network traffic analysis
4. Credential access monitoring
5. Process execution monitoring in suspicious directories

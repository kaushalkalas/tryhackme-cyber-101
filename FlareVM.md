# FLARE-VM

## Introduction

**FLARE-VM (FireEye Labs Advanced Reverse Engineering Virtual Machine)** is a Windows-based collection of security tools developed by the FLARE team to provide a comprehensive environment for malware analysis, reverse engineering, digital forensics, and incident response.

### Key Applications

- Malware Analysis
- Reverse Engineering
- Digital Forensics
- Incident Response
- Binary Analysis
- Threat Research
- Threat Hunting

---

## Tools Included in the FLARE-VM Ecosystem

### 1. Reverse Engineering & Debugging

| Tool | Description |
| :--- | :--- |
| Ghidra | NSA-developed open-source reverse engineering framework. |
| x64dbg | Open-source debugger for 32-bit and 64-bit Windows executables. |
| OllyDbg | Assembly-level debugger for 32-bit Windows applications. |
| Radare2 | Open-source framework for binary analysis and reverse engineering. |
| Binary Ninja | Binary analysis, disassembly, and decompilation platform. |

### 2. Disassemblers & Decompilers

| Tool | Description |
| :--- | :--- |
| IDA Free | Disassembler used to examine executable instructions. |
| Hopper | Binary disassembler, debugger, and decompiler. |
| RetDec | Open-source machine-code decompiler. |

### 3. Static Analysis

Static analysis involves examining a suspicious file without executing it.

| Tool | Description |
| :--- | :--- |
| PEiD | Detects executable packers, cryptors, and compilers. |
| PEview | Examines Portable Executable (PE) file structures. |
| CFF Explorer | Analyzes and edits PE file structures. |
| Dependency Walker | Identifies DLL dependencies of executables. |
| DIE (Detect It Easy) | Identifies file types, packers, and compilers. |
| FLOSS | Extracts ordinary and obfuscated strings from binaries. |
| capa | Identifies capabilities present in executable files. |
| HxD | Hexadecimal editor for examining binary data. |

### 4. Dynamic Analysis

Dynamic analysis involves observing the behaviour of a suspicious file during execution in an isolated environment.

| Tool | Description |
| :--- | :--- |
| Process Hacker / System Informer | Monitors processes, memory, and system resources. |
| Process Monitor | Monitors filesystem, registry, process, and thread activity. |
| Process Explorer | Examines running processes, handles, and loaded DLLs. |
| Regshot | Compares registry snapshots to identify modifications. |
| Autoruns | Identifies programs configured to execute automatically. |
| FakeNet-NG | Simulates network services for controlled malware analysis. |

### 5. Digital Forensics & Incident Response (DFIR)

| Tool | Description |
| :--- | :--- |
| Volatility | Memory forensics framework for analyzing RAM dumps. |
| Rekall | Legacy memory forensics framework. |
| FTK Imager | Acquires and examines forensic disk images. |
| YARA | Identifies and classifies files using pattern-based rules. |

### 6. Network Analysis

| Tool | Description |
| :--- | :--- |
| Wireshark | Captures and analyzes network packets. |
| Nmap | Performs network discovery, port scanning, and service identification. |
| Netcat | Reads and writes data over network connections. |
| TCPView | Displays active TCP and UDP endpoints. |
| FakeNet-NG | Simulates network services to observe suspicious network behaviour. |

### 7. File Analysis

| Tool | Description |
| :--- | :--- |
| FileInsight | Examines and edits binary files. |
| HxD | Hexadecimal editor for inspecting binary data. |
| Strings | Extracts readable strings from binary files. |
| ExifTool | Extracts and examines file metadata. |

### 8. Scripting & Automation

| Tool | Description |
| :--- | :--- |
| Python | Automates malware analysis and forensic tasks. |
| PowerShell | Windows administration, scripting, and investigation. |
| CyberChef | Performs data encoding, decoding, extraction, and transformation. |

### 9. Sysinternals Suite

| Tool | Description |
| :--- | :--- |
| Autoruns | Identifies applications configured to run automatically. |
| Process Explorer | Provides detailed information about running processes. |
| Process Monitor | Monitors real-time filesystem, registry, and process activity. |
| TCPView | Displays active network connections and associated processes. |
| Sigcheck | Examines digital signatures and file version information. |
| Sysmon | Records detailed system activity for security monitoring. |
| AccessChk | Examines access permissions for Windows resources. |

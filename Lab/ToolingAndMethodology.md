# Tooling and Methodology

This page covers the tools used in this lab and the method I follow in each investigation. Read it before the investigations so the reasoning behind the tool choices and the workflow is clear.

## Approach

Every investigation starts from a question or an observed condition, not from an answer I already have in mind. The work goes from broad to narrow. I establish what normal looks like for the system, find what deviates from it, and explain the deviation with evidence instead of assumption.

Analysis tooling stays off the victim. Evidence is collected there and moved to the analyst machine for examination. Collection tools such as KAPE are the exception: they are copied to the victim for the length of the investigation and recorded in that investigation's notes. This holds however simple or complex the scenario is.

## Tooling

### WinDbg

WinDbg is used for process and memory inspection at the internals level. In this lab it runs in user mode. I use it to inspect memory regions, walk process environment blocks and analyze crash dumps. It is the main tool for seeing what Windows is doing underneath the standard event telemetry.

Common uses in this lab:

- Inspecting the PEB and TEB of a process under investigation
- Examining loaded modules and their base addresses
- Walking the VAD tree to understand memory region permissions and types
- Analyzing minidumps and full memory dumps collected during an investigation

### Volatility 3

Volatility is used for offline memory image analysis. When I take a memory image from the victim, Volatility is the main way I examine its processes, network connections, loaded drivers, registry hives and injected regions.

It runs on the analyst machine against images moved over from the victim. It never runs on the victim.

### MemProcFS

MemProcFS mounts a memory image as a file system. That lets me browse processes, modules, handles and registry artifacts without writing a plugin command for each one. I use it alongside Volatility for first-pass triage of an image before narrowing in on specific areas.

### KAPE

KAPE handles structured artifact collection from the victim. I define the collection targets before each relevant investigation and document them in `ArtifactCollection/`. KAPE is copied to the victim, run there to collect the defined targets, and the output is moved to the analyst machine.

KAPE is a collection tool only. Its output is analyzed on the analyst machine with whatever tool fits each artifact type.

### Windows Event Viewer and wevtutil

I read event logs in the Event Viewer GUI during live work on the victim, and export them with wevtutil for offline analysis. The main channels across investigations are:

- Security
- System
- Application
- Microsoft-Windows-PowerShell/Operational
- Microsoft-Windows-TaskScheduler/Operational
- Microsoft-Windows-WMI-Activity/Operational

Exported logs are moved to the analyst machine and examined there.

### logman and WPR

logman and the Windows Performance Recorder (WPR) configure and capture ETW traces on the victim. Both are built into Windows, so nothing extra is installed there. I define the ETW session for each investigation based on the providers that matter for the question. Traces are moved to the analyst machine and opened with Windows Performance Analyzer from the ADK.

Provider selection and session configuration are documented in `ETW/`.

### Native Windows Utilities

I use native utilities to get quick system state and to check what the forensic tools show. The main ones are:

| Utility | Primary Use |
|---|---|
| tasklist | Process enumeration with PID and session information |
| sc | Service configuration and state inspection |
| reg | Registry key and value querying |
| whoami | Token and privilege inspection |
| netstat | Active connection and listening port enumeration |
| Get-CimInstance | Process, service and system object querying from PowerShell |
| schtasks | Scheduled task enumeration |
| icacls | Permission inspection on files and directories |

wmic is deprecated and is not enabled by default on recent Windows 11 releases, so I use `Get-CimInstance` for the same queries.

## Investigation Workflow

Each investigation follows the same general workflow, whatever the scenario:

1. Define the question or observed condition that drives the investigation
2. Revert the victim machine to the appropriate baseline snapshot
3. Establish a normal system baseline before introducing any condition
4. Introduce the condition or reproduce the observed behavior
5. Collect relevant artifacts using KAPE, event log export and ETW traces as appropriate
6. Acquire a memory image if the investigation requires memory analysis
7. Transfer all collected artifacts to the analyst machine
8. Examine the artifacts on the analyst machine and document the findings
9. Write the analysis with references to the supporting evidence
10. Document takeaways and areas for further investigation

The structure of each investigation folder follows this workflow. If an investigation departs from it, the departure is noted in that investigation's `InvestigationNotes.md`.

## Evidence Handling

Evidence from an investigation lives in that investigation's `Evidence/` folder. Raw captures, memory images, event logs and ETW traces are kept out of version control by `.gitignore` because of their size, and anything under `Evidence/Raw/` or `Evidence/Exports/` stays local. In their place the `Evidence/` folder holds a manifest that lists what was collected, where it is stored locally and the hash of each artifact.

Screenshots are committed to the repository. They are the easiest evidence for a reader to follow.

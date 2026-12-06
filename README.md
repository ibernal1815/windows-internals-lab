# Windows Internals Investigation Lab

![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)
![Platform: Windows 11](https://img.shields.io/badge/platform-Windows%2011-0078D4)

A Windows DFIR lab for practicing investigation work at the L2/L3 SOC and forensics level. Each investigation runs on an isolated pair of VMs and is written up from the first observation through to what I took away from it.

The lab is for investigation only. It does not include malware development or red team work.

## Contents

- [What this covers](#what-this-covers)
- [Lab environment](#lab-environment)
- [Tooling](#tooling)
- [Repository structure](#repository-structure)
- [Investigation structure](#investigation-structure)
- [Status](#status)
- [Start here](#start-here)
- [License](#license)

## What this covers

- **Windows internals:** how processes, memory and the registry behave during ordinary activity
- **Event logs:** reading and correlating Windows event logs with native tools
- **ETW:** capturing and reading Event Tracing for Windows traces
- **Memory forensics:** acquiring memory and analyzing it with Volatility and MemProcFS
- **Artifact collection:** triage collection with KAPE
- **Playbooks:** written triage workflows that another analyst can follow
- **Native tooling:** answering questions with built-in Windows tools before adding third-party ones

## Lab environment

Two Windows 11 Pro VMs run in VirtualBox on a host-only network with no external routing. The Victim VM has no third-party monitoring agents installed. All analysis tools stay on the Analyst VM, so the Victim remains close to a stock install.

```mermaid
flowchart LR
    subgraph HOST["Host-only network, no external access"]
        V["Victim VM<br/>Windows 11 Pro<br/>8 GB RAM, 4 cores<br/>No third-party agents"]
        A["Analyst VM<br/>Windows 11 Pro<br/>8 GB RAM, 4 cores<br/>Forensic tools"]
    end
    V -- "memory image, logs,<br/>collected artifacts" --> A
```

| Machine | OS | RAM | Cores | Role |
|---|---|---|---|---|
| Victim | Windows 11 Pro | 8 GB | 4 | System under investigation |
| Analyst | Windows 11 Pro | 8 GB | 4 | Acquisition and analysis |

Full specs and build steps are in [Lab/LabEnvironment.md](Lab/LabEnvironment.md) and [Lab/VMSetup.md](Lab/VMSetup.md).

## Tooling

| Tool | Purpose |
|---|---|
| WinDbg | Debugging and inspecting kernel and user mode structures |
| Volatility | Memory image analysis |
| MemProcFS | Browsing a memory image as a mounted file system |
| KAPE | Targeted artifact collection and parsing |
| Event Viewer and `wevtutil` | Reviewing and exporting event logs |
| `logman` and WPR | Configuring and capturing ETW traces |
| Native utilities | PowerShell (`Get-CimInstance`, `Get-WinEvent`), `tasklist`, `netstat` |

The reasoning behind these choices is in [Lab/ToolingAndMethodology.md](Lab/ToolingAndMethodology.md).

## Repository structure

```text
.
├── Lab/                  Environment specs, VM configuration, tooling methodology, changelog
├── Investigations/       Write-ups with background, notes, analysis and evidence
├── Playbooks/            Repeatable triage workflows
├── ETW/                  ETW provider reference and trace configuration notes
├── MemoryForensics/      Memory acquisition procedures and Volatility documentation
├── ArtifactCollection/   KAPE targets, collection methodology and artifact handling
└── References/           Windows internals concepts, event log field reference, native tool docs
```

## Investigation structure

Every investigation uses the same layout, so they can be read and compared quickly.

| File | Contents |
|---|---|
| `Background.md` | The question being investigated and why it matters |
| `InvestigationNotes.md` | Working notes: what I did, in order, with commands |
| `Analysis.md` | Findings, timeline and interpretation |
| `Takeaways.md` | A short summary of what I learned and what to check next time |
| `Evidence/` | Screenshots, exported logs and hashes of collected artifacts |

## Status

| # | Investigation | Status |
|---|---|---|
| 01 | [Application Startup](Investigations/Investigation01_ApplicationStartup/) | Complete |
| 02 | To be decided | Planned |

<!-- Update this table as investigations are added. Confirm the status of 01 before publishing. -->

## Start here

1. [Lab/LabEnvironment.md](Lab/LabEnvironment.md) describes the environment and how it is isolated.
2. [Lab/ToolingAndMethodology.md](Lab/ToolingAndMethodology.md) covers the tools and why I chose them.
3. [Playbooks/TriageWorkflow.md](Playbooks/TriageWorkflow.md) is the baseline triage process.
4. [Investigations/Investigation01_ApplicationStartup/](Investigations/Investigation01_ApplicationStartup/) is a full worked investigation.

## License

Released under the [MIT License](LICENSE).

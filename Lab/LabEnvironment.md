# Lab Environment

This page describes the host and the two virtual machines used for every investigation in this repository. If an investigation differs from this setup, it says so in its own notes.

## Host Workstation

| Component | Specification |
|---|---|
| Operating System | Windows 11 Pro |
| CPU | Intel Core i5-14400F |
| RAM | 48GB DDR4 |
| GPU | AMD Radeon RX 7600 |
| Hypervisor | VirtualBox |

## Virtual Machines

Both VMs run on the host under VirtualBox and are attached only to a host-only network adapter. While investigations are running, neither machine can reach the internet or any external network, so everything that happens stays inside the lab. A NAT adapter is attached briefly while the machines are built and removed before the baseline snapshots. See `VMSetup.md` for the build steps.

| Machine | OS | RAM | Cores | Role |
|---|---|---|---|---|
| Victim | Windows 11 Pro | 8GB | 4 | Target for investigation scenarios |
| Analyst | Windows 11 Pro | 8GB | 4 | Workstation for triage and analysis |

## Network Configuration

Both VMs use a VirtualBox host-only adapter. There is no NAT, no bridged networking and no external routing once the build is finished. The VMs can reach each other and the host, and that link is used only to move files.

The layout keeps the analysis machine clean and keeps anything from the victim from leaving the lab.

## Snapshot Strategy

Each VM has two baseline snapshots. Neither is ever overwritten.

| Snapshot | Victim | Analyst |
|---|---|---|
| `baseline-clean` | Windows 11 Pro installed and fully updated, nothing else | Windows 11 Pro installed and fully updated, nothing else |
| `baseline-configured` | Guest Additions installed and display configured | All analysis tooling installed and verified working |

Before each scenario I revert the victim to the baseline that fits. That way every investigation starts from the same state. The analyst is not reverted between scenarios unless I suspect contamination.

## Design Decisions

The analyst and victim stay strictly separate. Analysis tooling lives on the analyst, and the victim is the subject of the investigation. This follows how an investigator works on a real endpoint: collect artifacts from the target, then analyze them on a dedicated workstation instead of on the endpoint itself.

Full VM configuration is in `VMSetup.md`. Tool choices and the investigation workflow are in `ToolingAndMethodology.md`.

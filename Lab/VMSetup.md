# VM Setup

This page records how both VMs are configured, so the lab can be rebuilt from scratch, and gives the reason behind each choice.

## Hypervisor

VirtualBox on a Windows 11 Pro host. Both VMs are built by hand in the VirtualBox GUI. I do not use Vagrant or any automated provisioning, so every step is written down here.

## Build Process

Both machines start the same way.

1. Create the VM with type Windows 11 (64-bit), 8GB RAM, 4 CPUs and a new 80GB VDI set to dynamically allocated.
2. Under Settings > System, enable EFI and set the TPM to version 2.0. Windows 11 will not install without them.
3. Attach a NAT adapter as Adapter 1. This is for the build only. Windows setup, Windows Update and the analyst tool downloads all need internet access.
4. Install Windows 11 Pro from the ISO with a local account. Each VM is installed separately instead of cloned, so the two do not share a machine SID or machine GUID. Give them different hostnames.
5. Run Windows Update until nothing is left.
6. Shut down and change Adapter 1 to Host-only. Apply the clipboard and drag and drop settings listed for that machine below, then boot once to confirm there is no internet access.
7. Take the `baseline-clean` snapshot. A snapshot stores the VM settings as well as the disk state, so taking it after step 6 means every revert comes back isolated.

The remaining steps differ by machine and are listed under each one. The NAT adapter is removed again before each `baseline-configured` snapshot and is not used once investigations start.

## Victim Machine

The victim is a clean Windows 11 Pro installation meant to look like an enterprise workstation. It gets no hardening beyond the standard out-of-box configuration. The goal is a realistic target, not a locked-down one.

### Virtual Hardware

| Setting | Value |
|---|---|
| OS | Windows 11 Pro |
| RAM | 8GB |
| CPU Cores | 4 |
| Storage | 80GB dynamically allocated VDI |
| Network Adapter | Host-only adapter only |
| Clipboard | Disabled |
| Drag and Drop | Disabled |

### Software Installed

| Software | Purpose |
|---|---|
| VirtualBox Guest Additions | Display resolution and host integration |
| Windows Updates | Applied to the current patch level when the baseline snapshot is taken |

No investigation tooling is installed on the victim. If a tool has to run there during an investigation, I copy it over from the analyst through the host-only network and record it in that investigation's notes.

### Snapshots

After the build process above, take the snapshots in this order:

1. `baseline-clean`: OS and updates only, taken at the end of the build process.
2. `baseline-configured`: taken after Guest Additions are installed and the display is configured. Guest Additions install from the VirtualBox menu and need no internet access.

Each scenario starts by reverting to one of these two.

## Analyst Machine

The analyst is a Windows 11 Pro installation used only for triage and analysis. It is never a target. All analysis tooling is installed here.

### Virtual Hardware

| Setting | Value |
|---|---|
| OS | Windows 11 Pro |
| RAM | 8GB |
| CPU Cores | 4 |
| Storage | 80GB dynamically allocated VDI |
| Network Adapter | Host-only adapter only |
| Clipboard | Host to Guest |
| Drag and Drop | Disabled |

### Software Installed

| Software | Purpose |
|---|---|
| VirtualBox Guest Additions | Display resolution and host integration |
| WinDbg | Process inspection, memory analysis, crash dump examination |
| Volatility 3 | Memory image analysis and artifact extraction |
| MemProcFS | File system based memory forensics interface |
| KAPE | Artifact collection and triage from live and offline targets |
| Windows Assessment and Deployment Kit (ADK) | Windows Performance Analyzer, for reading ETW traces |
| Python 3 | Required for Volatility 3 and supporting scripts |
| Visual Studio Code | Documentation and script editing |
| Windows Updates | Applied to the current patch level when the baseline snapshot is taken |

### Snapshots

1. `baseline-clean`: OS and updates only, taken at the end of the build process.
2. `baseline-configured`: all tooling installed and verified working.

To get to `baseline-configured`, put the NAT adapter back and install the tools. Then:

- Open WinDbg once and run Volatility 3 against a test image. Both download Windows symbols from the internet, and the lab has no internet afterward.
- Check that each tool launches and runs.
- Remove the NAT adapter and take the snapshot.

## Network Configuration

Both machines use a single VirtualBox host-only adapter, and the host-only network uses the address range VirtualBox assigns. Neither machine has a NAT or bridged adapter once the build is finished.

| Machine | Adapter | Network |
|---|---|---|
| Victim | Host-only | VirtualBox host-only network |
| Analyst | Host-only | VirtualBox host-only network |

Files move between the two machines over the host-only network, using a shared folder or a direct SMB share set up at investigation time. No shares are kept between scenarios.

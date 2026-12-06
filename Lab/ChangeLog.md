# Change Log

Changes to the lab environment and its documentation, newest first.

## 2026-12-05

- Started rebuilding both VMs from the steps in `VMSetup.md`. Snapshot dates will be added here as each baseline is taken.
- Added a build process to `VMSetup.md`. A NAT adapter is used during the build for installation, updates and tool downloads, then removed before the baseline snapshots.
- Changed the analyst clipboard setting to Host to Guest. The old entry said bidirectional while describing a one-way setting.
- Aligned the `baseline-clean` and `baseline-configured` definitions across `LabEnvironment.md` and `VMSetup.md`, with separate victim and analyst entries.
- Replaced wmic with `Get-CimInstance` in `ToolingAndMethodology.md`, since wmic is deprecated.
- Updated the evidence handling section to match `.gitignore`.
- Reworded the victim description. It is the target for scenarios and has no investigation tooling installed.

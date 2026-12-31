# Changelog

## v1.0.0

- Initial tagged release of Bridge Antigravity Patch.
- Includes PowerShell launcher (`bridge.ps1`), PowerShell GUI script (`gui.ps1`), .NET 8 Windows launcher (`src/BridgeAntigravityPatch`), smoke tests (`tests/smoke.ps1`), and automated Windows build/release workflow (`.github/workflows/windows-build.yml`).
- Enforces loopback-only, credential-free HTTP proxy URLs with process-scoped launch flags.

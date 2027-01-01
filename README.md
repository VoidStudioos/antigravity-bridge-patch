# Bridge Antigravity Patch

[نسخه فارسی (Persian README)](README.fa.md)

A transparent Windows launcher (PowerShell scripts and .NET 8 single-file executable) for starting Google Antigravity through a **local HTTP proxy**. This is an experimental network troubleshooting utility, not a region/account unlock or a modification of Gemini services.

## What It Does

Bridge Antigravity Patch detects your local Antigravity installation, verifies that your local loopback HTTP proxy TCP port is reachable, and launches Antigravity with a Chromium proxy flag and process-scoped proxy environment variables — without DLL injection, token interception, global proxy edits, or persistent configuration changes.

## Install and Run

### Prebuilt Windows Release (Non-Developers)

1. Download `BridgeAntigravityPatch-win-x64.zip` from [GitHub Releases](https://github.com/VoidStudioos/antigravity-bridge-patch/releases).
2. Extract the archive to a folder.
3. Run `BridgeAntigravityPatch.exe`, `bridge.ps1`, or `gui.ps1` with your local HTTP proxy running.

### Run from Source

Open PowerShell in the repository directory with your local HTTP proxy running:

```powershell
.\bridge.ps1 -Action status -Proxy http://127.0.0.1:10809
.\bridge.ps1 -Action launch -Proxy http://127.0.0.1:10809
```

If the executable is not auto-detected, pass `-Exe 'C:\Path\To\Antigravity.exe'`.

To build the .NET 8 executable locally (see [BUILD.md](BUILD.md)):

```powershell
dotnet publish src/BridgeAntigravityPatch/BridgeAntigravityPatch.csproj -c Release -r win-x64 --self-contained true -p:PublishSingleFile=true -o dist
```

## Implemented Features

- Auto-detection of common Windows installation paths or explicit `-Exe` override.
- Loopback HTTP proxy TCP port reachability check (rejects proxy URLs with credentials and non-loopback endpoints).
- Process-scoped Chromium proxy flag and environment variables.
- PowerShell CLI (`bridge.ps1`), PowerShell GUI helper (`gui.ps1`), and .NET 8 Windows launcher (`src/BridgeAntigravityPatch`).
- PowerShell parser checks and smoke tests (`tests/smoke.ps1`).

## Usage and Limitations

See [USAGE.md](USAGE.md) for detailed command-line options.

- Not tested against every Antigravity release or Windows installation.
- Proxy settings may not affect every helper process or login flow.
- TCP reachability does not guarantee upstream proxy connectivity.
- SOCKS5, automatic installation, and account region unlock are not implemented.

## Security

Read scripts before running. Avoid elevated PowerShell and never commit secrets. Use only a local proxy you control or trust.

## Contributing

1. Fork the repository and create a feature branch.
2. Verify PowerShell scripts parse cleanly and run `tests/smoke.ps1`.
3. Open a pull request describing your changes.

## License

MIT — see [LICENSE](LICENSE).

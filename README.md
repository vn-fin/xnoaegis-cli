# XNO Aegis CLI

Connect your coding agent to an XNO Aegis project to collect session, model, and tool telemetry.

## Install

When a release is available, choose the archive for your OS and architecture from [GitHub Releases](https://github.com/vn-fin/xnoaegis-cli/releases). Each archive includes the `xnoaegis` executable (`xnoaegis.exe` on Windows). Releases include SHA-256 checksums for Linux, macOS, and Windows on amd64 and arm64.

You can also install the latest release using the script for your platform.

**macOS and Linux**

```sh
curl -fsSL https://github.com/vn-fin/xnoaegis-cli/releases/latest/download/install.sh | sh
```

Follow the PATH instructions printed by the installer.

**Windows PowerShell**

```powershell
iwr -useb https://github.com/vn-fin/xnoaegis-cli/releases/latest/download/install.ps1 | iex
```

Open a new terminal after installation to pick up the PATH change.

## Connect a coding agent

1. Run `xnoaegis version` to verify the installation.
2. In your XNO Aegis project, open the agent directory and choose **Add Coding Agent**.
3. Select your coding agent and operating system. Follow the setup instructions to configure your project endpoint and API key, then install the hooks.

## License

See [LICENSE](LICENSE) for the Apache License 2.0.

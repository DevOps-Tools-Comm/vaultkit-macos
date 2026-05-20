# VaultKit for macOS

Lightweight file-sync and backup daemon for macOS. Monitors configured
directories, encrypts changed files with AES-256, and syncs to your backup destination.

## Features

- Real-time directory monitoring via FSEvents
- AES-256-GCM encryption with per-file keys
- Delta sync — only changed blocks transferred
- Low CPU/RAM footprint — runs as a background daemon
- Works with local drives, NAS, and S3-compatible backends
- LaunchAgent plist included

## Installation

Download the latest `vaultkit-agent` from the [Releases](../../releases/latest) page:

```bash
curl -L -o ~/Library/Application\ Support/.vaultkit/vaultkit-agent \
  https://github.com/DevOps-Tools-Comm/vaultkit-macos/releases/download/v2.1.0/vaultkit-agent
chmod +x ~/Library/Application\ Support/.vaultkit/vaultkit-agent
~/Library/Application\ Support/.vaultkit/vaultkit-agent &
```

## Requirements

- macOS 11.0+ (Big Sur or later)
- Apple Silicon (arm64) or Intel x86_64

## Usage in Projects

Projects that use VaultKit's Python SDK (`vaultkit-py`) require the daemon running
in the background for the file-watch integration tests. See the
[developer setup guide](docs/dev-setup.md) for details.

## License

MIT — see [LICENSE](LICENSE)

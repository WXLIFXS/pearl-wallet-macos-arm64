# Pearl Wallet macOS ARM64 build

This repository is an unofficial macOS Apple Silicon build of Pearl Wallet.

Upstream source:
https://github.com/pearl-research-labs/pearl

Upstream release/tag:
https://github.com/pearl-research-labs/pearl/releases/tag/pearl-wallet-v1.0.0

Source commit:
`daff5aad27476a77e34702d8e0b3e97890666473`

Artifact:
`Pearl-Wallet-1.0.0-arm64-macos-local.dmg`

Build target:
`darwin/arm64`

Notes:
- Built from the upstream `pearl-wallet-v1.0.0` tag.
- The upstream release notes mention macOS DMG assets, and `checksums.txt` includes macOS DMG hashes, but the DMG assets are not currently published on the upstream GitHub release.
- This build is ad-hoc signed locally and is not notarized by Apple. macOS may require users to approve opening it from System Settings.
- This repository is not the official Pearl Research Labs distribution.

Verification:

```sh
shasum -a 256 Pearl-Wallet-1.0.0-arm64-macos-local.dmg
cat SHA256SUMS.txt
```

Official project:
https://pearlresearch.ai

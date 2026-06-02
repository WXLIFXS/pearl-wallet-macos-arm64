# Pearl Wallet macOS ARM64 build

This repository is an unofficial, temporary macOS Apple Silicon build of Pearl
Wallet.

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
- The upstream maintainers have identified this as the same underlying issue as `pearl-research-labs/pearl#126` and `pearl-research-labs/pearl#127`.
- Upstream PR `pearl-research-labs/pearl#133` changes the Intel macOS CI runner to `macos-13`, which should allow the official DMG assets to be rebuilt and published in a future release.
- This build is ad-hoc signed locally and is not notarized by Apple. macOS may require users to approve opening it from System Settings.
- This repository is not the official Pearl Research Labs distribution.
- Prefer the official upstream macOS DMG once Pearl publishes a new release with the fixed CI workflow.

Verification:

```sh
shasum -a 256 Pearl-Wallet-1.0.0-arm64-macos-local.dmg
cat SHA256SUMS.txt
```

Official project:
https://pearlresearch.ai

# Pearl Wallet v1.0.0 macOS ARM64 local build

This is an unofficial temporary Apple Silicon macOS build of Pearl Wallet from the upstream Pearl Research Labs source.

Upstream source:
https://github.com/pearl-research-labs/pearl

Upstream release/tag:
https://github.com/pearl-research-labs/pearl/releases/tag/pearl-wallet-v1.0.0

Built from source commit:
`daff5aad27476a77e34702d8e0b3e97890666473`

Included assets:
- `Pearl-Wallet-1.0.0-arm64-macos-local.dmg`
- `SHA256SUMS.txt`

Checksum:
`b9abb63df962e1cddbc334182a7b910b6c5a171f6b37a36bfea82f1afee2fa05`

Important trust note:
This build is ad-hoc signed locally and is not notarized by Apple or Pearl Research Labs. macOS may require manual approval to open it. Prefer the official upstream release if Pearl publishes the missing macOS DMG assets.

Upstream status:
The Pearl maintainers have identified the missing macOS DMG assets as the same underlying issue as:

- https://github.com/pearl-research-labs/pearl/issues/126
- https://github.com/pearl-research-labs/pearl/issues/127
- https://github.com/pearl-research-labs/pearl/pull/133

PR #133 changes the Intel macOS CI runner to `macos-13`. Once merged and released upstream, users should prefer the official signed/notarized Pearl release artifacts.

# Verifying a release

Every release ships three artefacts alongside the binary. They prove different things, and it is worth knowing which, because the effort is not the same.

| Layer | Proves | Cost |
| --- | --- | --- |
| **SHA-256 sidecar** | The file arrived intact | One command, no tools |
| **Sigstore cosign bundle** | It was built by *this* repository's release workflow, not by someone who compromised a download | One command, needs `cosign` |
| **CycloneDX SBOM** | What is inside it, so you can scan for known vulnerable dependencies | Needs `grype` or `trivy` |

The checksum alone protects against a corrupt download. It does not protect against a malicious one: whoever replaces the tarball can replace the checksum next to it. That is what the signature is for.

## The full sequence

```bash
TARGET=x86_64-unknown-linux-musl     # or aarch64-apple-darwin
VERSION=$(gh release view --repo fabriziosalmi/proxxx --json tagName -q .tagName | sed 's/^v//')

gh release download v${VERSION} --repo fabriziosalmi/proxxx \
  --pattern "*-${TARGET}.tar.gz" \
  --pattern "*-${TARGET}.tar.gz.sha256" \
  --pattern "*-${TARGET}.tar.gz.cosign.bundle"

# 1. Integrity
shasum -a 256 -c proxxx-${VERSION}-${TARGET}.tar.gz.sha256

# 2. Provenance, offline: the certificate is pinned to the release workflow
cosign verify-blob \
  --bundle proxxx-${VERSION}-${TARGET}.tar.gz.cosign.bundle \
  --certificate-identity-regexp 'https://github.com/fabriziosalmi/proxxx/.github/workflows/release.yml@.*' \
  --certificate-oidc-issuer 'https://token.actions.githubusercontent.com' \
  proxxx-${VERSION}-${TARGET}.tar.gz

# 3. Contents
gh release download v${VERSION} --repo fabriziosalmi/proxxx \
  --pattern "*.cdx.json" --pattern "*.cdx.json.sha256"
shasum -a 256 -c proxxx-${VERSION}.cdx.json.sha256
grype sbom:proxxx-${VERSION}.cdx.json

tar xzf proxxx-${VERSION}-${TARGET}.tar.gz
./proxxx-${VERSION}-${TARGET}/proxxx --version
```

**Do not skip the two `--certificate-*` flags.** Without them you are checking that the file was signed by somebody, which is nearly worthless. With them you are checking it was signed by this repository's `release.yml`. The bundle embeds the transparency-log inclusion proof, so step 2 works offline.

## Which layers to run

- **Trying it on a laptop**: step 1 is enough
- **Installing on a Proxmox node**: steps 1 and 2. This binary will hold credentials for your cluster
- **Production, or an environment with a supply-chain policy**: all three, and keep the SBOM. It is what lets you answer "are we affected" when the next dependency advisory lands, without rebuilding anything

## Packages

Homebrew on a workstation:

```bash
brew install fabriziosalmi/proxxx/proxxx
```

A `.deb` for amd64 and arm64, signed with the same sigstore bundle, and with no runtime dependencies because the binary is static musl, so it drops straight onto a Proxmox VE node:

```bash
gh release download v${VERSION} --repo fabriziosalmi/proxxx \
  --pattern "proxxx_${VERSION}-1_amd64.deb"
sudo apt install ./proxxx_${VERSION}-1_amd64.deb
```

Verify it exactly like the tarball, with the same two certificate flags.

## Building from source

```bash
git clone https://github.com/fabriziosalmi/proxxx.git
cd proxxx && cargo build --release
```

Needs Rust 1.95 or newer. Building from source replaces the signature check with your own trust in the checkout, which is a fair trade only if you verify what you checked out.

## After installing

```bash
proxxx doctor
```

Validates config, cluster connectivity, auth, Telegram HITL, PBS, the SSH key and the audit-log integrity in one pass, exiting 0 when the critical checks pass. It is the right first command on a new install, and a reasonable one to run from a cron job afterwards.

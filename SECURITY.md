# Security Policy

## Reporting a Vulnerability

Do not open a public GitHub issue for a security vulnerability in `homebrew-tap` or the Trace formula.

Please report vulnerabilities privately through [GitHub Security Advisories](https://github.com/UseTrace-SI/trace-cli/security/advisories/new) with:

- A description of the vulnerability and potential impact.
- Minimal steps to reproduce.
- The affected formula version (from `Formula/trace.rb`), Homebrew version, and OS / architecture.

## Scope & Guarantees

- Every archive URL in `Formula/trace.rb` points strictly to `https://usetrace.si/downloads/v<version>/` over HTTPS and is paired with a 64-character lowercase SHA-256 digest matching the release's published `checksums.txt`.
- `script/generate-formula` generates formulas from `trace-cli`'s generator and verifies the generated formula with `script/verify-checksums` against the release `checksums.txt` before atomically installing the output.
- CI runs `script/verify-checksums Formula/trace.rb` on all pushes and pull requests (including fork pull requests) to ensure every expected platform archive (`darwin_arm64`, `darwin_amd64`, `linux_arm64`, `linux_amd64`) matches the published `checksums.txt`.
- Supported versions: the latest published release on `main`.

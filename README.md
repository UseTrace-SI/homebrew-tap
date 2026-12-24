# Homebrew Tap for UseTrace

Official Homebrew tap for [Trace](https://usetrace.si) (`trace`, `trc`, `trace-brain`, and `trace-graph`).

## Install

```sh
brew tap UseTrace-SI/tap
brew install trace
```

Or in one command:

```sh
brew install UseTrace-SI/tap/trace
```

This installs:

- `trace` (and the `trc` alias)
- `trace-brain` (persistent local memory companion)
- `trace-graph` (local code structure & impact graph companion)
- Shell completions for `bash`, `zsh`, and `fish` for `trace`, `trace-brain`, and `trace-graph` (not the `trc` symlink)

## Upgrade

```sh
brew update
brew upgrade UseTrace-SI/tap/trace
```

## Verify

```sh
trace version
trace-brain version
trace-graph version
```

## Maintainers

Regenerate `Formula/trace.rb` from a published release's `checksums.txt`:

```sh
script/generate-formula \
  --version 0.0.3 \
  --checksums /path/to/checksums.txt \
  --generator /path/to/trace-cli \
  --out Formula/trace.rb
```

Verify that every archive URL and SHA-256 in `Formula/trace.rb` matches the published checksums:

```sh
script/verify-checksums Formula/trace.rb
```

Turn on the Git hooks once per clone with `git config core.hooksPath .githooks`.
AI tools are not credited as co-authors: the hooks remove such lines and CI
refuses them.

## Security

Do not open a public issue for a vulnerability. Report it privately as described in [SECURITY.md](SECURITY.md).

## License

[Apache-2.0](LICENSE)

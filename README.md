# OneClickVirt Homebrew Tap

Install [GoECS](https://github.com/oneclickvirt/ecs) on macOS or Linux (ARM64 or x86-64).

```bash
brew tap oneclickvirt/tap
brew trust --formula oneclickvirt/tap/goecs
brew install oneclickvirt/tap/goecs
goecs
```

On older Homebrew versions that have no `brew trust` command, use `brew install oneclickvirt/tap/goecs` directly.

```bash
brew update
brew upgrade oneclickvirt/tap/goecs
```

The tap checks for stable GoECS releases hourly and uses the official archives and SHA-256 checksums.

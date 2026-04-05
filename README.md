# Mendral CLI

Command-line interface for [Mendral](https://mendral.com) — AI-powered software delivery insights.

Browse, triage, and implement fixes for CI/CD issues detected by Mendral, directly from your terminal or coding agent (Claude Code, Cursor, etc.).

## Install

### Homebrew (macOS / Linux)

```bash
brew install mendral-ai/tap/mendral
```

### Download binary

Download the latest release for your platform from the [releases page](https://github.com/mendral-ai/mendral-cli/releases).

| Platform | Architecture | Download |
|---|---|---|
| macOS | Apple Silicon (arm64) | `mendral-darwin-arm64.tar.gz` |
| macOS | Intel (amd64) | `mendral-darwin-amd64.tar.gz` |
| Linux | x86_64 (amd64) | `mendral-linux-amd64.tar.gz` |
| Linux | arm64 | `mendral-linux-arm64.tar.gz` |
| Windows | x86_64 (amd64) | `mendral-windows-amd64.zip` |

Extract and move the binary to a directory in your `PATH`:

```bash
tar -xzf mendral-*.tar.gz
sudo mv mendral-*/mendral /usr/local/bin/
```

## Getting started

```bash
# Authenticate with your Mendral account
mendral auth login

# List open insights
mendral insight list --status open

# View details of an insight
mendral insight view <insight-id>

# Search insights
mendral insight search "flaky test"
```

## Coding agent integration

The CLI includes a built-in skill for Claude Code and Cursor:

```bash
# Auto-detects your editor and installs the /mendral skill
mendral skill install
```

Once installed, use `/mendral` in your editor to browse insights and implement fixes locally.

## Output formats

- **Human-readable** tables (default in terminal)
- **JSON** output (`--json` flag, auto-enabled when piped)
- **jq filtering** (`--jq` flag, built-in)
- **Field selection** (`--fields` flag)

## License

Apache-2.0

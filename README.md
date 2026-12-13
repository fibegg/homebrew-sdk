# fibegg/homebrew-sdk

Homebrew tap for the official [Fibe](https://whats.fibe.gg) CLI and MCP server (`fibe`) — control self-hosted Docker Compose Playgrounds and 24/7 Cloud Agents from your terminal, CI pipelines, or AI assistants.

**Links:** [What's Fibe](https://whats.fibe.gg) · [Install guide](https://whats.fibe.gg/sdk/install/) · [Early Access](https://whats.fibe.gg/early-access/) · [SDK & CLI source](https://github.com/fibegg/sdk)

## Install

```bash
brew install --cask fibegg/sdk/fibe
```

Or:

```bash
brew tap fibegg/sdk
brew install --cask fibe
```

## Maintenance

This repository does not store the actual binaries.

On each tagged release in `fibegg/sdk`, GoReleaser:

1. uploads the release archives to GitHub Releases in `fibegg/sdk`
2. commits `Casks/fibe.rb` into this tap repository

If this repository only contains the README, no tagged release has published the cask yet.

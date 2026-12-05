# Crux Marketplace

A Claude Code plugin marketplace by The Crux Digital Team.

## Plugins

| Plugin | Description |
|--------|-------------|
| **glados** | GLaDOS — agentic development framework with structured workflows, modules, and personas |
| **relay-ds** | Relay DS — 8-agent Figma-to-React pipeline with pluggable design-system adapters and structured human gates |
| **crux-agent-builder** | Crux Agent Builder — build agent workspaces where the folder structure does the orchestration (ICM), with lint, status and a stage gate |

## Installation

### 1. Add the marketplace

In Claude Code, run:

```
/plugin marketplace add cruxdigital-llc/crux-marketplace
```

Or add it manually to your `~/.claude/settings.json`:

```json
{
  "extraKnownMarketplaces": {
    "crux-marketplace": {
      "source": {
        "source": "github",
        "repo": "cruxdigital-llc/crux-marketplace"
      }
    }
  }
}
```

### 2. Install a plugin

```
/plugin install glados@crux-marketplace
```

### Team setup

To automatically prompt all team members to add this marketplace, add the `extraKnownMarketplaces` config above to your project's `.claude/settings.json` instead of the user-level file.

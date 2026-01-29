# Quome CLI Wiki

Build and deploy apps with AI. Use `quome agent` to generate a full application, get a GitHub repo and live URL, then iterate locally with your favorite AI coding tool.

## Guides

- **[Claude Code Guide](https://github.com/quome-cloud/quome-cli/wiki/Claude-Code-Guide)** - Build and iterate on Quome apps using Claude Code
- **[Cursor Guide](https://github.com/quome-cloud/quome-cli/wiki/Cursor-Guide)** - Build and iterate on Quome apps using Cursor
- **[CLI Commands](https://github.com/quome-cloud/quome-cli/wiki/Quome-CLI-Commands)** - Reference for all Quome CLI commands


## Quick Start

```bash
# Install
brew install quome-cloud/quome/quome

# Login
quome login

# Build an app with AI (creates GitHub repo + deploys)
quome agent start "Build a todo app with user auth" --github

# Clone and iterate locally
git clone <github-url>
cd <project>

# Push to deploy
git push
```

## The Workflow

```mermaid
flowchart TD
    A[quome agent start --github] --> B[GitHub repo created<br/>App deployed to live URL]
    B --> C[git clone]
    C --> D[Iterate locally<br/>Claude Code, Cursor, etc.]
    D --> E[git push]
    E --> F[Auto-deploys]
    F -.-> D
```

## Key Commands

| Command | Description |
|---------|-------------|
| `quome login` | Authenticate with Quome |
| `quome agent start "prompt" --github` | Build an app with AI |
| `quome agent prompt <id> "changes"` | Ask AI to modify your app |
| `quome agent state <id>` | Check build progress |
| `quome logs` | View application logs |

## Links

- [Quome Platform](https://quome.cloud)
- [GitHub Repository](https://github.com/quome-cloud/quome-cli)


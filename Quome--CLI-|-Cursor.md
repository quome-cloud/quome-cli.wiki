# Using Cursor with Quome CLI

This guide covers best practices for using Cursor to build and maintain applications on the Quome platform.

## Getting Started

### Initial Setup

1. **Install Quome CLI**
   ```bash
   brew install quome-cloud/quome/quome
   ```

2. **Authenticate**
   ```bash
   quome login
   ```

3. **Open your project in Cursor and link it**
   ```bash
   quome link
   ```
   This creates a `.quome.json` file that provides context for your project.

4. **Verify your setup**
   ```bash
   quome whoami
   ```

## Using Cursor's Features with Quome

### Terminal Integration

Cursor has a built-in terminal. Use Cmd+` (Mac) or Ctrl+` (Windows/Linux) to open it and run quome commands directly.

### Chat (Cmd+L)

Use Cursor's chat to ask questions about quome commands:
```
How do I deploy my app with quome?
```

### Composer (Cmd+I)

Use Composer for multi-step tasks:
```
Create a Dockerfile for this Node.js app and deploy it to quome
```

### Inline Edit (Cmd+K)

Select code and use Cmd+K for quick edits, then deploy:
```bash
quome deployments create
```

## Common Workflows

### Creating a New Application

In Cursor chat or Composer:
```
Create a new quome app called "my-api" and link this directory to it
```

Then run in terminal:
```bash
quome apps create my-api
quome link
```

### Deploying Your Application

In terminal:
```bash
quome deployments create
```

Or ask Cursor:
```
What command deploys my app to quome?
```

### Managing Secrets

In terminal:
```bash
# List secrets
quome secrets list

# Add a secret
quome secrets set DATABASE_URL "postgres://..."

# Remove a secret
quome secrets delete OLD_SECRET
```

### Viewing Logs

```bash
# Recent logs
quome logs

# Stream logs in real-time
quome logs --follow
```

### Database Management

```bash
# Create a database
quome db create --type postgres

# List databases
quome db list
```

## Best Practices for Cursor

### 1. Add Quome to Your Cursor Rules

Create a `.cursorrules` file in your project root:

```
# Quome Deployment Context

This project deploys to Quome. Key commands:
- `quome link` - Link directory to org/app
- `quome deployments create` - Deploy the app
- `quome logs --follow` - Stream logs
- `quome secrets set KEY VALUE` - Set environment variables
- `quome db create` - Create a database

When suggesting deployment steps, use quome CLI commands.
When the user asks about environment variables, suggest using `quome secrets`.
```

### 2. Include .quome.json Context

The `.quome.json` file contains your org and app context. When asking Cursor about deployment, reference it:
```
Based on my .quome.json, deploy this app
```

### 3. Use Terminal for Quome Commands

While Cursor can explain commands, run them in the integrated terminal for real-time feedback:
- Cmd+` to open terminal
- Run `quome logs --follow` in a split terminal while developing

### 4. Multi-File Edits with Deployment

Use Composer for workflows like:
```
Add health check endpoint to my Express app, update the Dockerfile, and show me the deploy command
```

### 5. Debug with Logs in Split View

1. Open terminal with Cmd+`
2. Split the terminal (click split icon)
3. Run `quome logs --follow` in one pane
4. Use the other for commands

## Command Reference

| Task | Command |
|------|---------|
| Login | `quome login` |
| Check auth status | `quome whoami` |
| Link directory | `quome link` |
| Unlink directory | `quome unlink` |
| List orgs | `quome orgs list` |
| List apps | `quome apps list` |
| Create app | `quome apps create <name>` |
| Delete app | `quome apps delete <name>` |
| Deploy | `quome deployments create` |
| List deployments | `quome deployments list` |
| View logs | `quome logs` |
| Stream logs | `quome logs --follow` |
| List secrets | `quome secrets list` |
| Set secret | `quome secrets set <key> <value>` |
| Delete secret | `quome secrets delete <key>` |
| List databases | `quome db list` |
| Create database | `quome db create` |
| List API keys | `quome keys list` |
| View events | `quome events` |
| Upgrade CLI | `quome upgrade` |

## Example Prompts for Cursor

### In Chat (Cmd+L)
- "What quome command shows my current linked app?"
- "How do I add environment variables in quome?"
- "Explain what `quome deployments create` does"

### In Composer (Cmd+I)
- "Create a Dockerfile for this Python app optimized for quome deployment"
- "Add a /health endpoint and create a deployment script"
- "Set up a docker-compose.yml for local development that mirrors my quome setup"

### Inline Edit (Cmd+K)
- Select your Dockerfile: "Optimize this for faster builds on quome"
- Select package.json: "Add a start script for quome deployment"

## Recommended Cursor Extensions

- **Docker** - Syntax highlighting for Dockerfiles
- **YAML** - For docker-compose and config files
- **GitLens** - Track changes before deployment

## Workflow: From Code to Deploy

1. **Write code** in Cursor with AI assistance
2. **Test locally** using integrated terminal
3. **Commit changes** with Cursor's git integration
4. **Deploy** with `quome deployments create`
5. **Monitor** with `quome logs --follow` in split terminal
6. **Debug** by asking Cursor to analyze logs

## Troubleshooting

### "Not linked" errors
Run `quome link` in the integrated terminal.

### Authentication issues
```bash
quome login
quome whoami
```

### Deployment failures
1. Check logs: `quome logs`
2. Check events: `quome events`
3. Copy error to Cursor chat: "Help me debug this deployment error: [paste error]"

### Cursor not recognizing quome commands
Ensure quome is in your PATH. Add to your shell profile:
```bash
export PATH="/opt/homebrew/bin:$PATH"
```
Then restart Cursor.

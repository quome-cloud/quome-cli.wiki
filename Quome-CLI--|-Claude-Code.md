# Using Claude Code with Quome CLI

This guide covers best practices for using Claude Code to build and maintain applications on the Quome platform.

## Getting Started

### Initial Setup

1. **Install and authenticate with Quome CLI**
   ```bash
   quome login
   ```

2. **Link your project directory**
   ```bash
   quome link
   ```
   This creates a `.quome.json` file that tells Claude Code which org and app you're working with.

3. **Verify your setup**
   ```bash
   quome whoami
   ```

## Common Workflows

### Creating a New Application

Ask Claude Code:
```
Create a new app called "my-api" in my current org using quome
```

Claude Code will run:
```bash
quome apps create my-api
```

### Deploying Your Application

Ask Claude Code:
```
Deploy my app to quome
```

Claude Code will:
1. Check your current link status with `quome link`
2. Trigger a deployment with `quome deployments create`
3. Monitor the deployment with `quome deployments list`

### Managing Secrets

Ask Claude Code:
```
Add a DATABASE_URL secret to my quome app
```

Claude Code will run:
```bash
quome secrets set DATABASE_URL "your-value"
```

To list existing secrets:
```bash
quome secrets list
```

### Viewing Logs

Ask Claude Code:
```
Show me the logs for my quome app
```

Claude Code will run:
```bash
quome logs
```

For real-time logs:
```bash
quome logs --follow
```

### Database Management

Ask Claude Code:
```
Create a postgres database for my app
```

Claude Code will:
```bash
quome db create --type postgres
quome db list
```

## Best Practices for Claude Code

### 1. Always Link First

Before asking Claude Code to perform any quome operations, ensure your directory is linked:
```bash
quome link
```

This allows Claude Code to know which org and app context to use.

### 2. Use Descriptive Requests

Instead of:
```
deploy it
```

Be specific:
```
Deploy the current app to quome and show me the deployment status
```

### 3. Let Claude Code Handle Multi-Step Workflows

Claude Code excels at chaining commands. For example:
```
Create a new app called "worker", add a REDIS_URL secret, and deploy it
```

Claude Code will execute the full workflow:
```bash
quome apps create worker
quome link  # if needed
quome secrets set REDIS_URL "redis://..."
quome deployments create
```

### 4. Debugging Deployments

Ask Claude Code:
```
My deployment failed, help me debug it
```

Claude Code will:
1. Check recent deployments: `quome deployments list`
2. View logs: `quome logs`
3. Check events: `quome events`
4. Review secrets: `quome secrets list`

### 5. Managing Multiple Apps

When working with multiple apps, always specify the app:
```
Show logs for the "api" app in my org
```

Or re-link to switch context:
```
Link this directory to the "worker" app
```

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

## Example Prompts for Claude Code

### App Lifecycle
- "Create a new quome app called 'api' and link this directory to it"
- "Deploy my app and watch the logs"
- "Delete the 'old-worker' app from quome"

### Configuration
- "Add these environment variables to my quome app: NODE_ENV=production, LOG_LEVEL=info"
- "Show me all secrets configured for this app"
- "Remove the DEBUG secret from my app"

### Monitoring
- "Show me the last 100 lines of logs"
- "Stream logs and filter for errors"
- "What events happened in my org today?"

### Database
- "Create a postgres database and add its URL as a secret"
- "List all databases in my org"

### Team Management
- "Add user@example.com to my org"
- "List all members in my organization"

## Troubleshooting

### "Not linked" errors
Run `quome link` to associate your directory with an org and app.

### Authentication issues
Run `quome login` to re-authenticate. Use `quome whoami` to verify.

### Deployment failures
Ask Claude Code: "Help me debug why my deployment failed" - it will check deployments, logs, and events.

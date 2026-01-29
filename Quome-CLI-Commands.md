# Quome CLI Commands

Complete reference for all Quome CLI commands.

## Authentication

### `quome login`
Authenticate with Quome. Opens browser for OAuth flow.

```bash
quome login
```

### `quome logout`
Log out and clear stored credentials.

```bash
quome logout
```

### `quome whoami`
Show current authenticated user.

```bash
quome whoami
```

---

## Agent (AI App Builder)

The primary way to build apps on Quome.

### `quome agent start`
Start a new AI app building workflow.

```bash
quome agent start "Build a blog with markdown support" --github
```

**Flags:**
| Flag | Description |
|------|-------------|
| `--github` | Create a GitHub repository (recommended) |
| `--name <name>` | Project name (auto-generated if not provided) |
| `--parallel` | Run build stages in parallel for faster completion |
| `--backend <stack>` | Backend framework: `fastapi`, `express`, `django`, `flask` |
| `--backend-lang <lang>` | Backend language: `python`, `javascript`, `typescript` |
| `--frontend <stack>` | Frontend framework: `react`, `vue`, `nextjs`, `svelte` |
| `--frontend-lang <lang>` | Frontend language: `javascript`, `typescript` |
| `--database <type>` | Database: `postgresql`, `sqlite`, `mongodb` |
| `--primary-color <hex>` | Primary color, e.g., `#3B82F6` |
| `--secondary-color <hex>` | Secondary color |
| `--accessibility <level>` | WCAG level: `A`, `AA` (default), `AAA` |
| `--no-watch` | Don't watch progress, just return thread ID |
| `--json` | Output as JSON |

**Examples:**
```bash
# Basic app
quome agent start "Build a task manager" --github

# Full stack with specific tech
quome agent start "Build an e-commerce API" \
  --github \
  --backend fastapi \
  --database postgresql

# Frontend with custom colors
quome agent start "Build a portfolio site" \
  --github \
  --frontend nextjs \
  --primary-color "#6366F1"
```

### `quome agent prompt`
Send a follow-up prompt to modify an existing app.

```bash
quome agent prompt <thread-id> "Add dark mode support"
```

**Flags:**
| Flag | Description |
|------|-------------|
| `--watch`, `-w` | Watch progress after sending |
| `--json` | Output as JSON |

### `quome agent state`
Check the current state of a workflow.

```bash
quome agent state <thread-id>
```

**Flags:**
| Flag | Description |
|------|-------------|
| `--watch`, `-w` | Continuously watch progress |
| `--json` | Output as JSON |

### `quome agent pull`
Pull the latest changes from a workflow.

```bash
quome agent pull <thread-id>
```

### `quome agent stop`
Stop an active workflow.

```bash
quome agent stop <thread-id>
```

**Flags:**
| Flag | Description |
|------|-------------|
| `--force`, `-f` | Skip confirmation prompt |

---

## Project Linking

Link your local directory to a Quome org and app.

### `quome link`
Link current directory to an org and app. Interactive selection.

```bash
quome link
```

Creates a `.quome.json` file in your project.

### `quome unlink`
Remove the link from current directory.

```bash
quome unlink
```

---

## Organizations

### `quome orgs list`
List all organizations you belong to.

```bash
quome orgs list
```

### `quome orgs create`
Create a new organization.

```bash
quome orgs create <name>
```

### `quome orgs delete`
Delete an organization.

```bash
quome orgs delete <name>
```

---

## Applications

### `quome apps list`
List all apps in the linked organization.

```bash
quome apps list
```

### `quome apps create`
Create a new application.

```bash
quome apps create <name>
```

### `quome apps delete`
Delete an application.

```bash
quome apps delete <name>
```

---

## Deployments

### `quome deployments list`
List deployments for the linked app.

```bash
quome deployments list
```

### `quome deployments create`
Trigger a new deployment.

```bash
quome deployments create
```

---

## Logs

### `quome logs`
View application logs.

```bash
quome logs
```

**Flags:**
| Flag | Description |
|------|-------------|
| `--follow`, `-f` | Stream logs in real-time |

---

## Secrets

Environment variables for your application.

### `quome secrets list`
List all secrets (names only, values hidden).

```bash
quome secrets list
```

### `quome secrets set`
Set a secret.

```bash
quome secrets set DATABASE_URL "postgres://..."
```

### `quome secrets delete`
Delete a secret.

```bash
quome secrets delete <key>
```

---

## Databases

### `quome db list`
List databases in the linked organization.

```bash
quome db list
```

### `quome db create`
Create a new database.

```bash
quome db create --type postgres
```

---

## API Keys

### `quome keys list`
List API keys.

```bash
quome keys list
```

### `quome keys create`
Create a new API key.

```bash
quome keys create <name>
```

### `quome keys delete`
Delete an API key.

```bash
quome keys delete <name>
```

---

## Members

Manage organization members.

### `quome members list`
List members in the linked organization.

```bash
quome members list
```

### `quome members add`
Add a member to the organization.

```bash
quome members add <email>
```

### `quome members remove`
Remove a member from the organization.

```bash
quome members remove <email>
```

---

## Events

### `quome events`
View recent events in the organization.

```bash
quome events
```

---

## Utility

### `quome upgrade`
Upgrade Quome CLI to the latest version.

```bash
quome upgrade
```

---

## Global Flags

These flags work with most commands:

| Flag | Description |
|------|-------------|
| `--help`, `-h` | Show help for a command |
| `--version`, `-V` | Show CLI version |

---

## Common Workflows

### Build and iterate on an app

```bash
# 1. Build with AI
quome agent start "your app idea" --github

# 2. Clone locally
git clone <github-url>
cd <project>

# 3. Make changes, then push to deploy
git push
```

### Check on a running build

```bash
quome agent state <thread-id> --watch
```

### Ask AI to make changes

```bash
quome agent prompt <thread-id> "Add user authentication"
git pull  # Get the changes locally
```

### View logs for debugging

```bash
quome logs --follow
```

### Manage secrets

```bash
quome secrets list
quome secrets set API_KEY "sk-..."
quome secrets delete OLD_KEY
```

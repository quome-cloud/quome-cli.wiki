# Using Cursor with Quome CLI

Build apps with AI, clone to your machine, iterate locally with Cursor, and auto-deploy on push.

## The Workflow

```mermaid
flowchart LR
    A[quome agent start] --> B[GitHub repo +<br/>live URL]
    B --> C[git clone]
    C --> D[Cursor]
    D --> E[git push]
    E --> F[Auto-deploy]
    F -.-> D
```

## Getting Started

### 1. Build Your App with Quome Agent

Open terminal and run:

```bash
quome login
quome agent start "Build a task management app with user auth" --github
```

The `--github` flag is key - it creates a GitHub repository connected to auto-deploy.

When complete, you'll get:
- A **live deployment URL** (e.g., `https://your-app.quome.cloud`)
- A **GitHub repository URL** (e.g., `https://github.com/you/your-app`)

### 2. Clone and Open in Cursor

```bash
git clone https://github.com/you/your-app
cd your-app
cursor .
```

### 3. Iterate with Cursor

Make changes with Cursor. When you push to GitHub, Quome auto-deploys.

Use the integrated terminal (Cmd+`) to push:
```bash
git add . && git commit -m "Add dark mode" && git push
```

Your changes go live automatically.

## Common Workflows

### Starting a New Project

In any terminal:

```bash
# Basic app
quome agent start "Build a blog with markdown support" --github

# With specific tech stack
quome agent start "Build a REST API for inventory management" \
  --github \
  --backend fastapi \
  --database postgresql

# With custom styling
quome agent start "Build a landing page for a SaaS product" \
  --github \
  --frontend nextjs \
  --primary-color "#6366F1"
```

### Iterating with the Agent (Remote)

If you want Quome's AI to make changes directly:

```bash
# Send a follow-up prompt to your app
quome agent prompt <thread-id> "Add a dark mode toggle"

# Watch the progress
quome agent state <thread-id> --watch
```

### Iterating with Cursor (Local)

Use Cursor's AI features to make local changes:

**Chat (Cmd+L):**
```
Add a search feature to the tasks page
```

**Composer (Cmd+I):**
```
Add user profile page with avatar upload and settings
```

**Inline Edit (Cmd+K):**
Select code and describe changes.

Then push to deploy:
```bash
git add . && git commit -m "feat: add task search" && git push
```

### Pulling Agent Changes Locally

If you used `quome agent prompt` to make remote changes:

```bash
quome agent pull <thread-id>  # Sync state
git pull                       # Get the code changes
```

## Best Practices

### 1. Always Use --github

This enables the full workflow:
```bash
quome agent start "your idea" --github
```

Without `--github`, you won't have a repo to clone and iterate on.

### 2. Clone and Open in Cursor Immediately

```bash
git clone <github-url>
cd <project>
cursor .
```

### 3. Use Split Terminal for Logs

1. Open terminal: Cmd+`
2. Split terminal (click the split icon)
3. Run in one pane: `quome logs --follow` (if linked)
4. Use the other for git commands

### 4. Add Quome Context to Cursor Rules

Create `.cursorrules` in your project:

```
This project auto-deploys to Quome when pushed to GitHub.

Workflow:
- Make changes locally
- Commit and push to deploy
- Changes go live automatically

Commands:
- quome agent prompt <thread-id> "changes" - Ask AI to make changes
- quome agent state <thread-id> - Check status
- quome logs --follow - Stream logs (if linked)
```

### 5. Keep Thread ID in Project

Save your thread ID for future agent prompts. Add to README or a `.quome-thread` file:

```bash
echo "550e8400-e29b-41d4-a716-446655440000" > .quome-thread
```

## Example Session

```bash
# 1. Create app with Quome agent
$ quome agent start "Build a habit tracker with streaks and charts" --github

Building: habit-tracker
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 100%  Stage 8/8

🎉 Your app is live!
   https://habit-tracker-abc123.quome.cloud

App Name: habit-tracker
GitHub: https://github.com/youruser/habit-tracker
Thread ID: 550e8400-e29b-41d4-a716-446655440000

# 2. Clone and open in Cursor
$ git clone https://github.com/youruser/habit-tracker
$ cd habit-tracker
$ cursor .
```

Then in Cursor:

1. **Cmd+I** (Composer): "Add a weekly view showing habit completion by day"
2. Review changes in the diff view
3. Accept changes
4. **Cmd+`** (Terminal): `git add . && git commit -m "feat: add weekly view" && git push`
5. Auto-deploys to `https://habit-tracker-abc123.quome.cloud`

## Cursor Keyboard Shortcuts

| Action | Shortcut |
|--------|----------|
| Open Chat | Cmd+L |
| Open Composer | Cmd+I |
| Inline Edit | Cmd+K |
| Open Terminal | Cmd+` |
| Toggle Sidebar | Cmd+B |
| Quick Open File | Cmd+P |
| Command Palette | Cmd+Shift+P |

## Command Reference

| Task | Command |
|------|---------|
| Start new app | `quome agent start "prompt" --github` |
| Check progress | `quome agent state <thread-id>` |
| Watch progress | `quome agent state <thread-id> --watch` |
| Remote changes | `quome agent prompt <thread-id> "changes"` |
| Pull state | `quome agent pull <thread-id>` |
| Stop workflow | `quome agent stop <thread-id>` |

## Tech Stack Options

```bash
--backend       # fastapi, express, django, flask
--backend-lang  # python, javascript, typescript
--frontend      # react, vue, nextjs, svelte
--frontend-lang # javascript, typescript
--database      # postgresql, sqlite, mongodb
--primary-color # hex color like "#3B82F6"
```

## Troubleshooting

### No GitHub repo created
Make sure you used `--github`:
```bash
quome agent start "your app" --github
```

### Changes not deploying
Push to the main branch:
```bash
git push origin main
```

### quome command not found in Cursor terminal
Add to your shell profile (`~/.zshrc` or `~/.bashrc`):
```bash
export PATH="/opt/homebrew/bin:$PATH"
```
Then restart Cursor.

### Need to check deployment status
```bash
quome agent state <thread-id>
```

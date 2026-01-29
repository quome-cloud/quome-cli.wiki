# Using Claude Code with Quome CLI

Build apps with AI, clone to your machine, iterate locally with Claude Code, and auto-deploy on push.

## The Workflow

```mermaid
flowchart LR
    A[quome agent start] --> B[GitHub repo +<br/>live URL]
    B --> C[git clone]
    C --> D[Claude Code]
    D --> E[git push]
    E --> F[Auto-deploy]
    F -.-> D
```

## Getting Started

### 1. Build Your App with Quome Agent

```bash
quome login
quome agent start "Build a task management app with user auth" --github
```

The `--github` flag is key - it creates a GitHub repository connected to auto-deploy.

When complete, you'll get:
- A **live deployment URL** (e.g., `https://your-app.quome.cloud`)
- A **GitHub repository URL** (e.g., `https://github.com/you/your-app`)

### 2. Clone and Open in Claude Code

```bash
git clone https://github.com/you/your-app
cd your-app
claude
```

### 3. Iterate with Claude Code

Make changes with Claude Code. When you push to GitHub, Quome auto-deploys:

```bash
git add . && git commit -m "Add dark mode" && git push
```

Your changes go live automatically.

## Common Workflows

### Starting a New Project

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

### Iterating with Claude Code (Local)

For local development with Claude Code:

```
You: Add a search feature to the tasks page
Claude Code: [makes changes locally]
You: Looks good, commit and push
Claude Code: git add . && git commit -m "feat: add task search" && git push
```

Changes auto-deploy to your live URL.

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

### 2. Clone Immediately After Creation

```bash
# After agent completes, clone right away
git clone <github-url>
cd <project>
```

### 3. Use Claude Code for Local Iteration

Once cloned, Claude Code is your local development environment:
- Make feature changes
- Fix bugs
- Add tests
- Refactor code

Push to deploy:
```bash
git push
```

### 4. Use Agent Prompts for Major Features

For bigger changes, you can use the Quome agent:
```bash
quome agent prompt <thread-id> "Add Stripe payment integration"
```

Then pull the changes:
```bash
git pull
```

### 5. Keep Thread ID Handy

Save your thread ID for future agent prompts:
```bash
# Store it somewhere or check state
quome agent state <thread-id>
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

# 2. Clone locally
$ git clone https://github.com/youruser/habit-tracker
$ cd habit-tracker

# 3. Open Claude Code
$ claude

# 4. Make changes
You: Add a weekly view to the habit tracker
Claude Code: [implements weekly view]

# 5. Deploy
You: commit and push this
Claude Code: git add . && git commit -m "feat: add weekly view" && git push

# Auto-deploys to https://habit-tracker-abc123.quome.cloud
```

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

### Need to check deployment status
```bash
quome agent state <thread-id>
quome logs  # if linked
```

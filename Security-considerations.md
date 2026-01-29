# Security Guidance for GitHub Repos

Best practices for securing your Quome application repositories.

## Overview

```mermaid
flowchart TD
    A[Security Layers] --> B[Secrets Management]
    A --> C[Branch Protection]
    A --> D[Dependency Security]
    A --> E[Access Control]
    A --> F[Code Scanning]
```

## Secrets Management

### Never Commit Secrets

Secrets should never be in your repository. Use Quome's secrets management instead.

```bash
# Set secrets via CLI
quome secrets set DATABASE_URL "postgres://..."
quome secrets set API_KEY "sk-..."
```

### Use .gitignore

Ensure sensitive files are ignored:

```gitignore
# Environment files
.env
.env.local
.env.production

# Credentials
*.pem
*.key
credentials.json
service-account.json

# Local config
.quome.json
```

### Rotate Compromised Secrets

If a secret is accidentally committed:

1. **Immediately rotate the secret** - Generate a new API key/password
2. **Update in Quome** - `quome secrets set KEY "new-value"`
3. **Revoke the old secret** - In the service that issued it
4. **Scrub from history** - Use `git filter-branch` or BFG Repo-Cleaner

```bash
# Remove file from entire git history
git filter-branch --force --index-filter \
  "git rm --cached --ignore-unmatch .env" \
  --prune-empty --tag-name-filter cat -- --all
```

## Branch Protection

### Protect the Main Branch

In GitHub: Settings → Branches → Add rule

Recommended settings for `main`:

| Setting | Recommendation |
|---------|----------------|
| Require pull request before merging | Yes |
| Require approvals | 1+ for teams |
| Dismiss stale PR approvals | Yes |
| Require status checks to pass | Yes |
| Require branches to be up to date | Yes |
| Include administrators | Yes |

### Use Branch Naming Conventions

```mermaid
flowchart LR
    A[feature/*] --> B[Pull Request]
    C[fix/*] --> B
    D[hotfix/*] --> B
    B --> E[main]
    E --> F[Auto-deploy]
```

## Dependency Security

### Enable Dependabot

In GitHub: Settings → Security → Code security and analysis

Enable:
- **Dependency graph** - Track dependencies
- **Dependabot alerts** - Get notified of vulnerabilities
- **Dependabot security updates** - Auto-create PRs for fixes

### Review Dependencies

Before adding new packages:

```bash
# Check for known vulnerabilities (Node.js)
npm audit

# Check for known vulnerabilities (Python)
pip-audit

# Check for known vulnerabilities (Rust)
cargo audit
```

### Pin Dependency Versions

Avoid unpinned dependencies in production:

```json
// package.json - Good
"dependencies": {
  "express": "4.18.2"
}

// package.json - Risky
"dependencies": {
  "express": "*"
}
```

### Keep Dependencies Updated

```bash
# Check for outdated packages (Node.js)
npm outdated

# Update packages
npm update
```

## Access Control

### Repository Visibility

| Type | Use Case |
|------|----------|
| Private | Production apps, proprietary code |
| Public | Open source, portfolios |

### Collaborator Permissions

| Role | Capabilities |
|------|--------------|
| Read | View code, clone |
| Triage | Manage issues/PRs |
| Write | Push to non-protected branches |
| Maintain | Manage repo settings |
| Admin | Full access including deletion |

**Principle of least privilege**: Grant minimum necessary access.

### Use Teams for Organizations

Instead of individual access:
1. Create teams (e.g., `developers`, `reviewers`)
2. Assign team permissions to repos
3. Add/remove people from teams

### Audit Access Regularly

Review who has access quarterly:
- Settings → Collaborators and teams
- Remove former team members
- Downgrade excessive permissions

## Code Scanning

### Enable GitHub Code Scanning

Settings → Security → Code security and analysis → Code scanning

Uses CodeQL to find vulnerabilities in your code.

### Secret Scanning

GitHub automatically scans for:
- API keys
- Tokens
- Passwords
- Private keys

Enable push protection to block commits containing secrets.

## Workflow Security

### GitHub Actions

Secure your CI/CD workflows:

```yaml
# Use specific versions, not @master
- uses: actions/checkout@v4

# Pin to SHA for critical actions
- uses: actions/setup-node@8f152de45cc393bb48ce5d89d36b731f54556e65

# Limit permissions
permissions:
  contents: read
  pull-requests: write
```

### Secrets in Actions

Never echo secrets:

```yaml
# Bad - exposes secret in logs
- run: echo ${{ secrets.API_KEY }}

# Good - use environment variable
- run: ./deploy.sh
  env:
    API_KEY: ${{ secrets.API_KEY }}
```

### Untrusted Input

Never use PR titles/bodies directly in shell commands:

```yaml
# Bad - command injection risk
- run: echo "${{ github.event.pull_request.title }}"

# Good - use environment variable
- run: echo "$TITLE"
  env:
    TITLE: ${{ github.event.pull_request.title }}
```

## Security Checklist

### Initial Setup

- [ ] Repository is private (if needed)
- [ ] `.gitignore` includes sensitive files
- [ ] Branch protection enabled on `main`
- [ ] Dependabot alerts enabled
- [ ] Secret scanning enabled

### Ongoing

- [ ] Dependencies updated regularly
- [ ] Access reviewed quarterly
- [ ] Secrets rotated periodically
- [ ] Security alerts addressed promptly

### Before Going Public

- [ ] Audit entire git history for secrets
- [ ] Review all files for sensitive data
- [ ] Check hardcoded URLs/IPs
- [ ] Remove internal documentation

## Incident Response

### If Secrets Are Exposed

```mermaid
flowchart TD
    A[Secret Exposed] --> B[Rotate Immediately]
    B --> C[Update in Quome]
    C --> D[Revoke Old Secret]
    D --> E[Scrub Git History]
    E --> F[Force Push]
    F --> G[Notify Team]
```

1. **Don't panic** - Act quickly but methodically
2. **Rotate the secret** - Generate new credentials
3. **Update Quome** - `quome secrets set KEY "new-value"`
4. **Revoke old credentials** - In the issuing service
5. **Clean git history** - Remove from all commits
6. **Force push** - `git push --force` (coordinate with team)
7. **Check for abuse** - Review logs for unauthorized access

### If Repository Is Compromised

1. **Revoke all deploy keys and tokens**
2. **Rotate all secrets** in Quome
3. **Audit recent commits** for malicious code
4. **Review GitHub audit log** for suspicious activity
5. **Enable 2FA** for all collaborators

## Resources

- [GitHub Security Best Practices](https://docs.github.com/en/code-security)
- [OWASP Top 10](https://owasp.org/www-project-top-ten/)
- [Quome Secrets Management](commands.md#secrets)

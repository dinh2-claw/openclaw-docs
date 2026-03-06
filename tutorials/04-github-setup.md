---
layout: page
title: GitHub Integration
permalink: /tutorials/04-github-setup/
---

# GitHub Integration

Connect OpenClaw to GitHub to enable repository management, issue tracking, and code-related tasks.

## Step 1: Install GitHub CLI

Install the official GitHub CLI (`gh`):

### Ubuntu/Debian

```bash
# Using apt (if available)
sudo apt install gh

# Or using the official installer
curl -fsSL https://cli.github.com/packages/githubcli-archive-keyring.gpg | sudo dd of=/usr/share/keyrings/githubcli-archive-keyring.gpg
sudo chmod go+r /usr/share/keyrings/githubcli-archive-keyring.gpg
echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/githubcli-archive-keyring.gpg] https://cli.github.com/packages stable main" | sudo tee /etc/apt/sources.list.d/github-cli.list > /dev/null
sudo apt update
sudo apt install gh
```

### Verify Installation

```bash
gh --version
```

## Step 2: Download GitHub Skill

Download the GitHub skill from ClawHub:

```bash
openclaw skills install github
# or
openclaw skills download github
```

## Step 3: Authenticate GitHub CLI

Run the authentication command:

```bash
gh auth login
```

Follow the prompts:
1. Select account type (GitHub.com or Enterprise Server)
2. Preferred protocol (HTTPS or SSH)
3. Authenticate via browser

Your browser will open to complete the OAuth flow.

## Step 4: Verify OpenClaw Connection

Test GitHub integration through OpenClaw:

```
"List my GitHub repositories"
"Check the issues on my openclaw-docs repo"
```

## Common GitHub Tasks

### Repository Management
```
"Create a new repository called my-project"
"Clone the openclaw repository"
```

### Issues & PRs
```
"Show open issues in repository X"
"Create an issue for bug Y"
```

### Actions & Workflows
```
"Check the status of recent GitHub Actions"
```

## Pro Tips

### Default Repository

Set a default repository in your OpenClaw config to avoid specifying it every time.

### GitHub Pages

OpenClaw can help you manage GitHub Pages sites (like this documentation!).

## Troubleshooting

| Issue | Solution |
|-------|----------|
| `gh auth login` fails | Check browser popup blockers |
| Token expires | Run `gh auth refresh` |
| Permission denied | Ensure correct scopes are granted |
| Skill not found | Install from ClawHub |

## Next Steps

→ **[Set up Local LLMs →](./05-local-llm)**

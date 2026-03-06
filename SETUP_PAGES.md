# Enable GitHub Pages

To activate the site, follow these steps:

## Option 1: GitHub Web Interface

1. Go to: https://github.com/dinh2-claw/openclaw-docs/settings/pages
2. Under "Build and deployment" → Source: Select "GitHub Actions"
3. The site will be available at: https://dinh2-claw.github.io/openclaw-docs

## Option 2: GitHub CLI

```bash
gh api repos/dinh2-claw/openclaw-docs/pages -X POST -F build_type='workflow'
```

## After Enablement

Once enabled, the GitHub Actions workflow will automatically:
1. Build the Jekyll site
2. Deploy to GitHub Pages
3. The site will be live at: https://dinh2-claw.github.io/openclaw-docs

## Manual Build

To manually trigger a rebuild:
```bash
cd /home/dinh2/.openclaw/workspace/openclaw-docs
gh workflow run pages.yml
```
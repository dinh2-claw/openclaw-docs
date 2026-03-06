---
layout: page
title: Connecting Gmail to OpenClaw
permalink: /tutorials/02-gmail-setup/
---

# Connecting Gmail to OpenClaw

This tutorial walks you through connecting Gmail using `gogcli` (Google OAuth Gateway). This was successfully completed on Day 5 of the Clawy Journal.

## What is gogcli?

`gogcli` is the Google OAuth Gateway CLI tool that enables OpenClaw to securely connect to Google services including:
- Gmail
- Google Calendar
- Google Drive
- Google Contacts
- Google Sheets
- Google Docs

## Step 1: Download gogcli

### Option A: Download Latest Release

```bash
# List the release download URLs and pick the linux_amd64 tarball
curl -fsSL https://api.github.com/repos/steipete/gogcli/releases/latest \
  | grep browser_download_url \
  | grep linux_amd64
```

You should see something like `gogcli_<ver>_linux_amd64.tar.gz`.

### Option B: Download and Install

Replace `<URL>` with the actual download URL from step above:

```bash
cd /tmp
curl -fsSL -o gogcli.tgz "<URL>"
tar -xzf gogcli.tgz
sudo install -m 0755 gog /usr/local/bin/gog
```

## Step 2: Verify Installation

Check that OpenClaw can see the gog skill:

```bash
openclaw skills list | grep -n "gog" -A2
```

You should see the gog skill listed.

## Step 3: Set Up Google Cloud Console

### Create OAuth Credentials

1. Go to [Google Cloud Console](https://console.cloud.google.com/)
2. Create a new project (or select existing)
3. Navigate to "APIs & Services" → "Credentials"
4. Click "Create Credentials" → "OAuth client ID"
5. Select "Desktop app" as application type
6. Download the client secret JSON file

For more details, see the [DigitalOcean tutorial](https://www.digitalocean.com/community/tutorials/connect-google-to-openclaw).

## Step 4: Authenticate with gog

### 4a. Add Credentials

```bash
gog auth credentials /path/to/client_secret.json
```

### 4b. Add Account with Services

Enable the services you want (gmail, calendar, drive, contacts, sheets, docs):

```bash
gog auth add your.email@gmail.com --services gmail,calendar,drive,contacts,sheets,docs
```

### 4c. Verify Authentication

```bash
gog auth list
```

You should see your account listed with the enabled services.

## Step 5: Set Default Account

Set your default Google account (or ask OpenClaw to do this through chat):

```bash
export GOG_ACCOUNT=your.email@gmail.com
```

Add this to your `~/.bashrc` or `~/.zshrc` for persistence:

```bash
echo 'export GOG_ACCOUNT=your.email@gmail.com' >> ~/.bashrc
```

## Step 6: Start Using!

Your OpenClaw agent can now:
- Read emails
- Send emails (if configured)
- Access your calendar
- Read/write Google Drive files
- Access Sheets and Docs

## Testing

Test the connection by asking your OpenClaw agent:

```
"Check my Gmail for unread messages"
"What's on my calendar today?"
```

## Troubleshooting

| Issue | Solution |
|-------|----------|
| OAuth redirect fails | Ensure you're using "Desktop app" OAuth type |
| Token expires | Re-run `gog auth add` to refresh |
| Skills not found | Download gog skill from ClawHub |

## Next Steps

→ **[Connect Calendar →](./03-calendar-setup)** (Optional, already included!)
→ **[Connect GitHub →](./04-github-setup)**

---

**Note:** Keep your client secret JSON file secure. Never commit it to version control!
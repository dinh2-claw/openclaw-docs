---
layout: page
title: Installing OpenClaw on Ubuntu
permalink: /tutorials/01-installation/
---

# Installing OpenClaw on Ubuntu

This guide covers installing OpenClaw on Ubuntu. The process is documented from real setup experiences (Days 1-2).

## Prerequisites

Before starting, ensure you have:
- Ubuntu (recent version recommended)
- Internet connection
- Administrator (`sudo`) privileges

## Step 1: Install OpenClaw

OpenClaw installation varies depending on your distribution. Follow the official installation instructions for your platform.

### Quick Install (Ubuntu/Debian)

```bash
# Download and install OpenClaw
# (Specific commands depend on latest release - check official docs)
```

## Step 2: Verify Installation

After installation, verify OpenClaw is working:

```bash
openclaw --version
```

You should see version information printed.

## Step 3: Start OpenClaw

Start the OpenClaw daemon:

```bash
openclaw gateway start
```

Check the status:

```bash
openclaw gateway status
```

## Step 4: Access the Dashboard

Once running, OpenClaw provides a dashboard interface where you can:
- View running agents
- Manage connections
- Monitor activity

## Configuration File

OpenClaw uses a configuration file typically located at:

```
~/.config/openclaw/openclaw.json
```

You'll edit this file frequently when adding services.

## Sample Configuration Structure

```json
{
  "agents": {
    "defaults": {
      "model": {
        "primary": "your-model"
      }
    }
  },
  "channels": {
    "discord": {
      "enabled": false
    }
  }
}
```

## Next Steps

Now that OpenClaw is installed, proceed to connect your first service:

→ **[Connect Gmail →](./02-gmail-setup)**

## Troubleshooting

| Issue | Solution |
|-------|----------|
| Gateway won't start | Check if port is in use: `lsof -i :<port>` |
| Permission denied | Ensure you have sudo access or proper user permissions |
| Config not found | Create config directory: `mkdir -p ~/.config/openclaw` |

---

**Pro Tip:** Keep a journal of your setup process! Document what works (and what doesn't) for future reference.
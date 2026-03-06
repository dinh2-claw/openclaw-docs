---
layout: page
title: Discord Integration
permalink: /tutorials/08-discord/
---

# Discord Integration

Connect OpenClaw to Discord to create AI-powered channels and agents that interact with your server.

## What You Can Build

Based on Day 4 of the Clawy Journal:
- Content factory with multiple AI agents
- Research channels for specific topics
- Automated news summaries
- Family coordination channels
- Code assistants

## Step 1: Create a Discord Bot

### 1a. Create Application

1. Go to [Discord Developer Portal](https://discord.com/developers/applications)
2. Click "New Application"
3. Name it (e.g., "OpenClaw Assistant")
4. Go to the "Bot" tab
5. Click "Add Bot"

### 1b. Get Bot Token

1. Under Bot tab, click "Reset Token"
2. Copy the token (keep it secret!)
3. Disable "Public Bot" if this is private
4. Enable "Message Content Intent" under Privileged Gateway Intents

### 1c. Invite Bot to Server

1. Go to OAuth2 → URL Generator
2. Select scopes: `bot`
3. Select permissions:
   - Send Messages
   - Read Message History
   - Add Reactions
   - Connect
   - Speak (for voice)
   - Use Slash Commands
4. Copy the generated URL
5. Open in browser and add to your server

## Step 2: Configure OpenClaw

Add Discord to your `openclaw.json`:

```json
{
  "channels": {
    "discord": {
      "enabled": true,
      "token": "YOUR_BOT_TOKEN",
      "groupPolicy": "open",
      "guilds": {
        "YOUR_GUILD_ID": {
          "requireMention": false
        }
      }
    }
  }
}
```

### Guild ID

1. Enable Developer Mode (User Settings → Advanced)
2. Right-click your server → "Copy Server ID"

## Step 3: Channel Configuration

### Example: Content Factory

Create a content factory with multiple channels:

| Channel | Purpose |
|---------|---------|
| #ai-news-research | Agent researches AI/ML news |
| #ai-news-summary | Agent summarizes findings |
| #biotech-research | Agent tracks drug/medical AI |
| #math-ai-research | Mathematics + AI discoveries |
| #ai-safety | Trustworthy AI research |

### Configuration for No-Mention Response

Set `requireMention: false` for agents to respond without @mention:

```json
{
  "guilds": {
    "1473585779577065642": {
      "requireMention": false
    }
  }
}
```

## Step 4: Create Agents

### Example Prompt (Content Factory)

Create an agent for AI research:

```
@Clawy EA I want you to build me a content factory inside of Discord. 

Set up channels for different agents:
- Agent that researches top trending and important news/stories in AI, machine learning, statistics
- Another agent that takes those news/stories and writes summaries

Have all their work organized in different discord channels.
```

### Specialized Agents

```
@Clawy EA: Create an agent and channel to research trending topics in:
- AI drug discovery, medical AI

@Clawy EA: Create another agent for:
- Mathematics and AI intersection (mathematics used in AI, AI changing math research)

@Clawy EA: Create another agent for:
- Trustworthy AI safety research (software and physical AI like robots, autonomous cars)
```

## Step 5: Set Up Sub-Agents

Create dedicated coding assistants:

```
"Create a new persistent subagent named Cody and make him my dedicated coding assistant 
for all coding-related tasks. Use the default model."
```

Sub-agents appear in the OpenClaw dashboard and can be assigned specific tasks.

## Step 6: Testing

Test your setup:

```
"Hello! Can you hear me in Discord?"
"Research the latest developments in AI today"
"Summarize what's been posted in #ai-news-research"
```

## Advanced Configuration

### Multiple Servers

One OpenClaw installation can serve multiple EA across different Discord servers, but requires:
- Separate bot tokens
- Separate guild configurations

### Group Policy Options

- `"groupPolicy": "open"` - Respond to all messages
- `"groupPolicy": "restricted"` - Only respond to allowed users
- `"groupPolicy": "admin"` - Only respond to admins

### Rate Limiting

```json
{
  "guilds": {
    "YOUR_GUILD_ID": {
      "rateLimitPerUser": 5
    }
  }
}
```

## Troubleshooting

| Issue | Solution |
|-------|----------|
| Bot offline | Check token is correct |
| Not responding | Verify bot has channel permissions |
| @mention required | Check `requireMention` setting |
| Mac input monitoring | Discord may request permission - this is normal, but consider privacy |
| Gateway errors | Restart OpenClaw: `openclaw gateway restart` |

## Model Selection

Based on Day 4 testing, these models work well for Discord agents:

| Model | Performance |
|-------|-------------|
| Kimi K2.5 via Ollama | ★★★★★ |
| Local LLM (DeepSeek R1) | ★★★☆☆ (limited for complex tasks) |
| Cloud models | Consistent, but costs may apply |

## Next Steps

You're now fully set up! Explore:
- **Heartbeat scheduling** - Regular check-ins
- **Memory management** - Learn about OpenClaw's memory system
- **Code generation** - Use Claude Code integration

---

**Congratulations!** 🎉 You've completed the full OpenClaw setup tutorials!

---
layout: page
title: Voice Message Response
permalink: /tutorials/07-voice-messages/
---

# Voice Message Response

Enable OpenClaw to respond to voice messages by transcribing them and replying with text responses.

## Prerequisites

- Discord integration (see next tutorial)
- ffmpeg installed
- Microphone access (for testing)

## Step 1: Install ffmpeg

ffmpeg is required for audio processing:

```bash
# Ubuntu/Debian
sudo apt update
sudo apt install ffmpeg

# Verify installation
ffmpeg -version
```

## Step 2: Install OpenAI Whisper CLI

Install the OpenAI Whisper CLI tool:

```bash
# Using pip
pip install openai-whisper

# Or with specific model support
pip install openai-whisper --upgrade
```

## Step 3: Install Whisper Skill for OpenClaw

Download the whisper skill from ClawHub:

```bash
openclaw skills install openai-whisper
# or
openclaw skills download openai-whisper
```

Verify installation:

```bash
openclaw skills list | grep -n "whisper" -A2
```

## Step 4: Configure Discord for Voice Messages

Update your `openclaw.json` Discord configuration:

```json
{
  "channels": {
    "discord": {
      "enabled": true,
      "token": "YOUR_DISCORD_BOT_TOKEN",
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

### Getting Your Guild ID

1. Open Discord
2. Go to User Settings → Advanced
3. Enable "Developer Mode"
4. Right-click your server name → "Copy Server ID"

## Step 5: Test Voice Transcription

Send a voice message to your Discord channel:

1. OpenClaw receives the voice message
2. Whisper transcribes it to text
3. The agent replies to the transcribed content

Example:
```
[Voice: "What's the weather today?"]
→ [Transcribed]
→ [Agent responds with weather info]
```

## Step 6: Configure Memory Instruction

Tell OpenClaw how to handle transcriptions:

```
"Openclaw, commit this to memory: after transcribing a voice message, take action and answer that transcribed message"
```

This ensures the agent doesn't just transcribe but actually responds with helpful information.

## How It Works

1. Voice message received in Discord
2. Audio file downloaded
3. Whisper CLI transcribes audio to text
4. Transcription passed to OpenClaw agent
5. Agent generates response
6. Response sent back to Discord as text

## Model Options

Whisper supports different models:
- `tiny` - Fastest, least accurate
- `base` - Good balance
- `small` - Better accuracy
- `medium` - High accuracy (recommended)
- `large` - Best accuracy, slowest

## Troubleshooting

| Issue | Solution |
|-------|----------|
| Transcription failed | Check ffmpeg is installed |
| Whisper not found | Verify skill is downloaded |
| No response | Ensure `requireMention` is set correctly |
| Poor transcription | Use a larger Whisper model |
| Discord errors | Check bot has proper permissions (View Channels, Send Messages, Connect) |

## Privacy Note

Voice messages are processed locally. No audio is sent to external services (unless using cloud Whisper).

## Next Steps

→ **[Discord Integration →](./08-discord)**

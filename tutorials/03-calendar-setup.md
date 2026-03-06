---
layout: page
title: Google Calendar Integration
permalink: /tutorials/03-calendar-setup/
---

# Google Calendar Integration

Good news! If you've completed the [Gmail Setup](./02-gmail-setup), your Calendar is already connected! This guide covers additional calendar-specific features.

## Prerequisites

- Completed Gmail setup with `gogcli`
- Calendar service enabled in the OAuth scopes

## Verification

Test your calendar connection:

```
"What's on my calendar today?"
"When is my next meeting?"
"Check my calendar for tomorrow"
```

## Calendar Features

Your OpenClaw agent can now:
- Read upcoming events
- Check availability
- Create events (if write permissions granted)
- List calendars

## Pro Tips

### Calendar Checking via Heartbeat

Set up your agent to periodically check your calendar and notify you of upcoming events. Common intervals:
- Morning summary (8 AM)
- Pre-meeting reminders (15 min before)
- End-of-day recap (6 PM)

### Combined with Heartbeat

See the [Discord Integration](./08-discord) tutorial for setting up proactive calendar notifications.

## Troubleshooting

| Issue | Solution |
|-------|----------|
| Calendar events not showing | Ensure `calendar` is in your `--services` list |
| Wrong timezone | Check your Google Calendar timezone settings |
| Events missing | Verify calendar is shared/visible to the OAuth app |

## Next Steps

→ **[Connect GitHub →](./04-github-setup)**

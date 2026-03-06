---
layout: page
title: Web Search Capability
permalink: /tutorials/06-web-search/
---

# Web Search Capability

Enable OpenClaw to search the web using DuckDuckGo, providing real-time information beyond training data.

## Why Web Search?

- Get current information (news, prices, weather)
- Research topics in real-time
- Find documentation and examples
- Verify facts from recent sources

## Step 1: Install duckduckgo-search

Install the DuckDuckGo search command-line tool:

```bash
# Using pip (Python 3 recommended)
pip install duckduckgo-search

# Or using pip3
pip3 install duckduckgo-search
```

Verify installation:

```bash
duckduckgo-search --help
```

## Step 2: Install Web-Search Skill

Download the web-search skill from ClawHub:

```bash
openclaw skills install web-search
# or
openclaw skills download web-search
```

Verify it's installed:

```bash
openclaw skills list | grep -n "web-search" -A2
```

## Step 3: Configure OpenClaw

No additional configuration is typically needed. The skill integrates automatically.

## Step 4: Test Web Search

Prompt OpenClaw to use the search:

```
"Search the web for latest AI news"
"What are the trending stories in machine learning today?"
"Find documentation for Python asyncio"
```

## How It Works

1. OpenClaw detects web search is needed
2. Calls `duckduckgo-search` CLI
3. Returns results to the agent
4. Agent incorporates findings into response

## Advanced: Using with Content Factory

Combine web search with automated content generation:

1. Agent A searches for trending AI news
2. Agent B summarizes findings
3. Results posted to Discord channel
4. Fully automated content pipeline!

See the [Discord Integration](./08-discord) tutorial for channel setup.

## Alternative Search Options

### Brave Search API

For production use, consider Brave Search:

1. Register at [Brave Search API](https://brave.com/search/)
2. Install the Brave search skill
3. Configure API key in OpenClaw settings

Example credentials setup:
```json
{
  "search": {
    "brave": {
      "apiKey": "your-brave-api-key"
    }
  }
}
```

## Troubleshooting

| Issue | Solution |
|-------|----------|
| No search results | Check duckduckgo-search is installed |
| Skill not found | Refresh skills list: `openclaw skills list` |
| Rate limited | Switch to Brave Search API for higher limits |

## Next Steps

→ **[Voice Messages →](./07-voice-messages)**

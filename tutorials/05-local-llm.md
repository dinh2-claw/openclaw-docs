---
layout: page
title: Setting Up Local LLMs
permalink: /tutorials/05-local-llm/
---

# Setting Up Local LLMs

This tutorial covers configuring OpenClaw to use locally hosted Large Language Models (LLMs) via Ollama or LM Studio.

## Why Use Local LLMs?

- **Privacy**: Your data never leaves your network
- **Cost**: No per-token API charges
- **Customization**: Use fine-tuned or specialized models
- **Offline capability**: Works without internet

## Option A: Ollama Setup

### Step 1: Install Ollama

```bash
# Linux
curl -fsSL https://ollama.com/install.sh | sh
```

For other platforms, visit [ollama.com](https://ollama.com).

### Step 2: Pull a Model

```bash
# Example: Pull Kimi K2.5 (or other models)
ollama pull kimi-k2.5
ollama pull qwen3
ollama pull llama3
```

### Step 3: Configure OpenClaw for Ollama

Add Ollama to your `openclaw.json`:

```json
{
  "agents": {
    "defaults": {
      "model": {
        "primary": "ollama/kimi-k2.5"
      }
    }
  },
  "models": {
    "providers": {
      "ollama": {
        "baseUrl": "http://localhost:11434",
        "models": [
          {
            "id": "kimi-k2.5",
            "name": "Kimi K2.5",
            "reasoning": false,
            "input": ["text"],
            "cost": { "input": 0, "output": 0, "cacheRead": 0, "cacheWrite": 0 }
          }
        ]
      }
    }
  }
}
```

## Option B: LM Studio Setup

### Step 1: Install LM Studio

Download from [lmstudio.ai](https://lmstudio.ai) for your platform.

### Step 2: Start the Server

1. Open LM Studio
2. Load a model (e.g., Qwen3-VL 30B, DeepSeek R1)
3. Go to Server tab → Start Server
4. Note the API URL (typically `http://localhost:1234/v1`)

### Step 3: Configure OpenClaw for LM Studio

On the machine running LM Studio:
- Enable "Serve on local network" in settings
- Note the IP address (e.g., `10.0.0.51`)

On the machine running OpenClaw, update `openclaw.json`:

```json
{
  "agents": {
    "defaults": {
      "model": { 
        "primary": "lmstudio/qwen3-vl-30b" 
      },
      "models": {
        "lmstudio/qwen/qwen3-vl-30b": { 
          "alias": "Qwen3" 
        }
      }
    }
  },
  "models": {
    "providers": {
      "lmstudio": {
        "baseUrl": "http://YOUR_LM_IP:1234/v1",
        "apiKey": "lmstudio",
        "api": "openai-responses",
        "models": [
          {
            "id": "qwen3-vl-30b",
            "name": "Qwen3 VL 30B",
            "reasoning": false,
            "input": ["text"],
            "cost": { "input": 0, "output": 0, "cacheRead": 0, "cacheWrite": 0 },
            "contextWindow": 131072,
            "maxTokens": 16384
          }
        ]
      }
    }
  }
}
```

## Advanced: Split Architecture

Run OpenClaw on an older machine while using a powerful Mac/M4 for LLM serving:

```
Machine A (Mac M4): Run LM Studio → Serve on network
Machine B (Ubuntu): Run OpenClaw → Connect to Machine A
```

## Model Recommendations

Based on testing (from Day 5 of Clawy Journal):

| Model | Performance | Use Case |
|-------|-------------|----------|
| Kimi K2.5 | ★★★★★ | General tasks, complex reasoning |
| Qwen3 VL 30B | ★★★★☆ | Vision + text, good balance |
| DeepSeek R1 0528 Qwen3 8B | ★★★☆☆ | Limited for complex tasks |

## Testing Your Setup

Verify the model is being used:

```bash
# Check model in use
openclaw agents list
```

Or ask your agent:

```
"What model are you using?"
```

## Troubleshooting

| Issue | Solution |
|-------|----------|
| Connection refused | Check LM Studio/Ollama is running |
| Wrong model loaded | Verify `primary` model name matches |
| Out of memory | Use a smaller model or increase swap |
| Slow responses | Check GPU availability and VRAM |

## Next Steps

→ **[Web Search →](./06-web-search)**

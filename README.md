# 💻 Claude Code CLI: Massive API Cost Reduction

If you are using the official [Claude Code CLI](https://docs.anthropic.com/en/docs/agents-and-tools/claude-code/overview) directly in your terminal, you already know it consumes tokens rapidly as it analyzes your filesystem and history.

This guide shows you how to implement a custom Base URL with **Active Prompt Caching**, cutting your API costs by up to 90%.

## ⚠️ The Cost Issue
Every time you run `claude` in your terminal, the context window is repeatedly sent. Without Enterprise-grade caching, you are paying full price for every single request.

## 🔑 The Solution
You need an API key that natively supports AWS Vertex AI pooling and caching. 
👉 **[Get a pre-funded Cached Claude API Key here](https://claude.sell.app/product/claude-api-tokens)**

## ⚙️ Setup Instructions

Once you have your custom key and Base URL, simply inject them into your terminal environment before running Claude Code.

**For Mac / Linux:**
```bash
export ANTHROPIC_API_KEY="your_purchased_api_key"
export ANTHROPIC_BASE_URL="your_custom_base_url"
claude

For Windows (PowerShell):

PowerShell
$env:ANTHROPIC_API_KEY="your_purchased_api_key"
$env:ANTHROPIC_BASE_URL="your_custom_base_url"
claude
Why this works: The Claude CLI tool natively respects the ANTHROPIC_BASE_URL environment variable. By pointing it to our cached endpoint, all your terminal AI tasks become lightning-fast and incredibly cheap.

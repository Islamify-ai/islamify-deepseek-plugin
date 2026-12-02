# Islamify.ai Plugin for DeepSeek (`dsh` Harness, Cherry Studio & LobeChat)

Official MCP plugin for **Islamify.ai** by non-profit **EMAD gUG (haftungsbeschränkt)**, Munich, Germany.

Connects DeepSeek clients directly to verified Islamic primary sources:
- **Uthmani Qur'an & 9 Translations** (`6,236` verses)
- **Medina Mushaf Pages (`1–604`) & Quarter Splits**
- **Hifz & Mutashabihat Twin-Verse Helper**
- **10 Classical Hadith Collections** (Bukhari, Muslim, Abu Dawud, Tirmidhi, Nasa'i, Ibn Majah, Malik, Riyad as-Salihin, 40 Nawawi, Hadith Qudsi)
- **4,900+ Classical Scholarly Works** with volume & page citations
- **Quote Verification** against primary sources

Works directly with your active Islamify.ai subscription (up to 1,000 included daily source lookups and 50% more answers for the same budget than standalone credits) or prepaid API credits from [platform.islamify.ai](https://platform.islamify.ai).

## Install in DeepSeek Harness (`dsh`)

This repository is tagged with `dsh-plugin` and includes `.mcp.json` pointing to our Streamable HTTP MCP server (`https://mcp.islamify.ai/mcp`):

```json
{
  "mcpServers": {
    "islamify": {
      "type": "http",
      "url": "https://mcp.islamify.ai/mcp"
    }
  }
}
```

## Use with DeepSeek API in Cherry Studio / LobeChat / Cline

1. Open **Settings → MCP Servers → Add Server** (or search **`ai.islamify/mcp`** in the Official MCP Registry).
2. Choose **Streamable HTTP** with URL `https://mcp.islamify.ai/mcp`.
3. Sign in with OAuth 2.1 or pass `Authorization: Bearer <YOUR_ISLAMIFY_API_KEY>` from [platform.islamify.ai](https://platform.islamify.ai).

## Links
- Overview & Setup: [islamify.ai/mcp-api](https://islamify.ai/mcp-api)
- API Platform & Keys: [platform.islamify.ai](https://platform.islamify.ai)
- Privacy Policy: [platform.islamify.ai/privacy](https://platform.islamify.ai/privacy)
- Terms of Use: [platform.islamify.ai/terms](https://platform.islamify.ai/terms)

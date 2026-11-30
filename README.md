# APITokens Market - Low-Latency OpenAI, Claude & Gemini API Relay (USDT / BTC)

Zero-KYC API gateway powered by **New-API** (Groq + OpenRouter), instant **USDT / BTC** top-ups.

- **Console:** https://v1.apitokens.market
- **Base URL:** `https://v1.apitokens.market/v1`
- **Privacy:** Pass-through TLS proxy. **No prompts or responses are logged or stored.** Only billing metadata (tokens, model, latency) is recorded.

## 1-Click Setup
**Windows (PowerShell):**
```powershell
irm [https://raw.githubusercontent.com/giorggios/apitokens-relay/main/setup.ps1](https://raw.githubusercontent.com/giorggios/apitokens-relay/main/setup.ps1) | iex
```

**Linux / macOS:**
```bash
curl -fsSL [https://raw.githubusercontent.com/giorggios/apitokens-relay/main/setup.sh](https://raw.githubusercontent.com/giorggios/apitokens-relay/main/setup.sh) | bash
```

## Models
- **Claude:** `anthropic/claude-sonnet-4`, `anthropic/claude-3.7-sonnet`
- **OpenAI:** `openai/gpt-4.1`, `openai/gpt-4o`
- **Gemini:** `google/gemini-2.5-pro`, `google/gemini-2.5-flash`
- **Groq:** `llama-3.3-70b-versatile`, `deepseek-r1-distill-llama-70b`

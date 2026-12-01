# ⚙️ Configuration

`config.Default()` reads environment variables. The selected provider is `CHATBOT_MODEL`, and that value defaults to `free`.

| Variable | Default |
| --- | --- |
| `CHATBOT_MODEL` | `free` |
| `OPENAI_MODEL` | `gpt-5.4-mini` |
| `ANTHROPIC_MODEL` | `claude-sonnet-5` |
| `GEMINI_MODEL` | `gemini-3.8-flash` |
| `XAI_MODEL` | `grok-4.6` |
| `META_MODEL` | `llama-3.3-70b-instruct` |
| `OLLAMA_MODEL` | `llama3.3` |

The xAI endpoint defaults to `https://api.x.ai/v1/chat/completions`.

A model id may contain letters, digits, `.`, `_`, and `-`. Any other character is rejected.

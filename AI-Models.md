# 🧠 AI Models

Constructors live in `go.rumenx.com/chatbot/models`.

| Constructor | Default model |
| --- | --- |
| `NewOpenAIModel` | `gpt-5.4-mini` |
| `NewAnthropicModel` | `claude-sonnet-5` |
| `NewGeminiModel` | `gemini-3.8-flash` |
| `NewXAIModel` | `grok-4.6` |
| `NewMetaModel` | `llama-3.3-70b-instruct` |
| `NewOllamaModel` | `llama3.3` |

Each model implements `Ask`, `Name`, `Provider`, and `Health`. OpenAI also implements `AskStream`.

`models.NewFromConfig` builds the model named by `cfg.Model`.

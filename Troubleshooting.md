# 🩺 Troubleshooting

## The model name is rejected

The name may contain only letters, digits, `.`, `_`, and `-`. A slash or a space is rejected before the request is sent.

## The request never returns

xAI uses `api.x.ai`. A host that does not connect will wait on the HTTP client. Tests must use a local server.

## The free model answers

`CHATBOT_MODEL` defaults to `free`. Set it to `openai`, `anthropic`, `gemini`, `xai`, `meta`, or `ollama` and supply that provider's key.

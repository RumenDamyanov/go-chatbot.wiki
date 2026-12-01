# 📡 Streaming

`AskStream` writes the reply to an `http.ResponseWriter`.

```go
err := bot.AskStream(r.Context(), w, "Explain sitemaps briefly")
```

The OpenAI model can also stream on a channel through `AskStream` on `*OpenAIModel`. The other providers implement `Ask` and return the full string.

Do not point tests at the live API. The package tests use an HTTP test server.

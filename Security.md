# 🛡️ Security

`config.Default()` enables message filtering. `middleware.NewChatMessageFilter` checks a message before it is sent. `middleware.NewRateLimiter` limits requests per minute.

Both can be replaced on the chatbot:

```go
bot, err := gochatbot.New(cfg,
    gochatbot.WithFilter(middleware.NewChatMessageFilter(cfg.MessageFiltering)),
    gochatbot.WithRateLimit(middleware.NewRateLimiter(cfg.RateLimit)),
)
```

`New` already installs the filter and limiter from the config when you do not pass those options.

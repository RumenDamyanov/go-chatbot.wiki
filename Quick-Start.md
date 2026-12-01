# ⚡ Quick Start

```go
package main

import (
    "context"
    "fmt"
    "log"

    "go.rumenx.com/chatbot"
    "go.rumenx.com/chatbot/config"
)

func main() {
    cfg := config.Default()
    cfg.Model = "openai"
    cfg.OpenAI.APIKey = "your-key"

    bot, err := gochatbot.New(cfg)
    if err != nil {
        log.Fatal(err)
    }

    reply, err := bot.Ask(context.Background(), "Hello")
    if err != nil {
        log.Fatal(err)
    }
    fmt.Println(reply)
}
```

`Ask` returns the reply string. It does not return a response object.

Leave `cfg.Model` as `free` when you want the local fallback that does not call a provider.

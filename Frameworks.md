# 🧩 Frameworks

Adapters are in `go.rumenx.com/chatbot/adapters` for Gin, Echo, Fiber, and Chi. The runnable samples are:

- `examples/gin_example.go`
- `examples/echo_example.go`
- `examples/fiber_example.go`
- `examples/chi_example.go`
- `examples/basic/main.go`

`net/http` can call `bot.Ask` from a handler without an adapter. Pass `r.Context()` so a cancelled request stops the provider call.

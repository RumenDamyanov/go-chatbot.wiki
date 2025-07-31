# Framework Integration Guide

Learn how to integrate go-chatbot with popular Go web frameworks. This guide covers Gin, Echo, Fiber, Chi, and vanilla net/http implementations.

## Overview

go-chatbot provides built-in adapters for popular Go web frameworks, making integration seamless and consistent across different frameworks.

### Supported Frameworks

| Framework | Adapter | Documentation |
|-----------|---------|---------------|
| **Gin** | `adapters.GinAdapter` | [Gin](#gin-framework) |
| **Echo** | `adapters.EchoAdapter` | [Echo](#echo-framework) |
| **Fiber** | `adapters.FiberAdapter` | [Fiber](#fiber-framework) |
| **Chi** | `adapters.ChiAdapter` | [Chi](#chi-framework) |
| **net/http** | Built-in | [net/http](#vanilla-nethttp) |

## Common Features

All framework adapters provide:

- **Chat Handler**: `POST /chat` - Process chat messages
- **Health Handler**: `GET /chat/health` - Health check endpoint
- **Stream Handler**: `POST /chat/stream` - Streaming responses
- **Middleware**: Inject chatbot instance into request context
- **Route Setup**: Easy route configuration with custom prefixes
- **Timeout Support**: Configurable request timeouts
- **Error Handling**: Consistent JSON error responses

## Gin Framework

### Installation

```bash
go get github.com/gin-gonic/gin
go get github.com/RumenDamyanov/go-chatbot
```

### Basic Setup

```go
package main

import (
    "github.com/gin-gonic/gin"
    "github.com/RumenDamyanov/go-chatbot"
    "github.com/RumenDamyanov/go-chatbot/adapters"
    "github.com/RumenDamyanov/go-chatbot/config"
    "github.com/RumenDamyanov/go-chatbot/models"
)

func main() {
    // Create configuration
    cfg := config.Default()
    cfg.Model = "openai"
    cfg.OpenAI.APIKey = "your-api-key"

    // Create model and chatbot
    model, err := models.NewFromConfig(cfg)
    if err != nil {
        panic(err)
    }
    chatbot := gochatbot.New(cfg, gochatbot.WithModel(model))

    // Create Gin router
    r := gin.Default()

    // Create adapter and setup routes
    adapter := adapters.NewGinAdapter(chatbot)
    adapter.SetupRoutes(r)

    // Start server
    r.Run(":8080")
}
```

### Advanced Gin Setup

```go
package main

import (
    "net/http"
    "time"

    "github.com/gin-contrib/cors"
    "github.com/gin-contrib/timeout"
    "github.com/gin-gonic/gin"
    "github.com/RumenDamyanov/go-chatbot"
    "github.com/RumenDamyanov/go-chatbot/adapters"
    "github.com/RumenDamyanov/go-chatbot/config"
)

func main() {
    cfg := config.Default()
    cfg.Model = "openai"
    cfg.OpenAI.APIKey = "your-api-key"

    chatbot, err := gochatbot.New(cfg)
    if err != nil {
        panic(err)
    }

    r := gin.Default()

    // Add CORS middleware
    r.Use(cors.New(cors.Config{
        AllowOrigins:     []string{"*"},
        AllowMethods:     []string{"GET", "POST", "OPTIONS"},
        AllowHeaders:     []string{"Content-Type", "Authorization"},
        ExposeHeaders:    []string{"Content-Length"},
        AllowCredentials: true,
        MaxAge:           12 * time.Hour,
    }))

    // Add timeout middleware
    r.Use(timeout.New(
        timeout.WithTimeout(30*time.Second),
        timeout.WithHandler(func(c *gin.Context) {
            c.Next()
        }),
    ))

    // Create adapter with custom timeout
    adapter := adapters.NewGinAdapter(chatbot).WithTimeout(30 * time.Second)

    // Setup routes with custom prefix
    adapter.SetupRoutesWithPrefix(r, "/api/v1")

    // Add custom middleware
    r.Use(adapter.Middleware())

    // Custom routes
    r.GET("/", func(c *gin.Context) {
        c.JSON(http.StatusOK, gin.H{
            "service": "go-chatbot",
            "version": "1.0.0",
        })
    })

    r.Run(":8080")
}
```

### Gin with Streaming

```go
func setupGinStreaming(r *gin.Engine, chatbot *gochatbot.Chatbot) {
    r.POST("/chat/stream", func(c *gin.Context) {
        var req struct {
            Message string `json:"message" binding:"required"`
        }

        if err := c.ShouldBindJSON(&req); err != nil {
            c.JSON(http.StatusBadRequest, gin.H{"error": err.Error()})
            return
        }

        // Set SSE headers
        c.Header("Content-Type", "text/event-stream")
        c.Header("Cache-Control", "no-cache")
        c.Header("Connection", "keep-alive")

        // Create stream handler
        streamHandler := streaming.NewStreamHandler()

        // Stream response
        err := chatbot.AskStream(c.Request.Context(), req.Message, func(chunk string) error {
            c.SSEvent("message", chunk)
            c.Writer.Flush()
            return nil
        })

        if err != nil {
            c.SSEvent("error", err.Error())
        } else {
            c.SSEvent("done", "")
        }
    })
}
```

## Echo Framework

### Installation

```bash
go get github.com/labstack/echo/v4
go get github.com/RumenDamyanov/go-chatbot
```

### Basic Setup

```go
package main

import (
    "github.com/labstack/echo/v4"
    "github.com/labstack/echo/v4/middleware"
    "github.com/RumenDamyanov/go-chatbot"
    "github.com/RumenDamyanov/go-chatbot/adapters"
    "github.com/RumenDamyanov/go-chatbot/config"
)

func main() {
    // Create configuration and chatbot
    cfg := config.Default()
    cfg.Model = "openai"
    cfg.OpenAI.APIKey = "your-api-key"

    chatbot, err := gochatbot.New(cfg)
    if err != nil {
        panic(err)
    }

    // Create Echo instance
    e := echo.New()

    // Add middleware
    e.Use(middleware.Logger())
    e.Use(middleware.Recover())
    e.Use(middleware.CORS())

    // Create adapter and setup routes
    adapter := adapters.NewEchoAdapter(chatbot)
    adapter.SetupRoutes(e)

    // Start server
    e.Logger.Fatal(e.Start(":8080"))
}
```

### Echo with Custom Middleware

```go
func setupEchoWithMiddleware(e *echo.Echo, chatbot *gochatbot.Chatbot) {
    // Custom authentication middleware
    e.Use(func(next echo.HandlerFunc) echo.HandlerFunc {
        return func(c echo.Context) error {
            // Add authentication logic here
            apiKey := c.Request().Header.Get("X-API-Key")
            if apiKey == "" && c.Path() != "/chat/health" {
                return echo.NewHTTPError(http.StatusUnauthorized, "API key required")
            }
            return next(c)
        }
    })

    // Rate limiting middleware
    e.Use(middleware.RateLimiter(middleware.NewRateLimiterMemoryStore(20)))

    // Create adapter with timeout
    adapter := adapters.NewEchoAdapter(chatbot).WithTimeout(30 * time.Second)

    // Setup routes
    adapter.SetupRoutesWithPrefix(e, "/api")

    // Custom error handler
    e.HTTPErrorHandler = func(err error, c echo.Context) {
        code := http.StatusInternalServerError
        message := "Internal server error"

        if he, ok := err.(*echo.HTTPError); ok {
            code = he.Code
            message = he.Message.(string)
        }

        c.JSON(code, map[string]string{
            "error":   message,
            "path":    c.Path(),
            "method":  c.Request().Method,
        })
    }
}
```

## Fiber Framework

### Installation

```bash
go get github.com/gofiber/fiber/v2
go get github.com/RumenDamyanov/go-chatbot
```

### Basic Setup

```go
package main

import (
    "log"

    "github.com/gofiber/fiber/v2"
    "github.com/gofiber/fiber/v2/middleware/cors"
    "github.com/gofiber/fiber/v2/middleware/logger"
    "github.com/RumenDamyanov/go-chatbot"
    "github.com/RumenDamyanov/go-chatbot/adapters"
    "github.com/RumenDamyanov/go-chatbot/config"
)

func main() {
    // Create configuration and chatbot
    cfg := config.Default()
    cfg.Model = "openai"
    cfg.OpenAI.APIKey = "your-api-key"

    chatbot, err := gochatbot.New(cfg)
    if err != nil {
        log.Fatal(err)
    }

    // Create Fiber app
    app := fiber.New(fiber.Config{
        ErrorHandler: func(ctx *fiber.Ctx, err error) error {
            return ctx.Status(fiber.StatusInternalServerError).JSON(fiber.Map{
                "error": err.Error(),
            })
        },
    })

    // Add middleware
    app.Use(logger.New())
    app.Use(cors.New())

    // Create adapter and setup routes
    adapter := adapters.NewFiberAdapter(chatbot)
    adapter.SetupRoutes(app)

    // Start server
    log.Fatal(app.Listen(":8080"))
}
```

### Fiber with WebSocket Support

```go
func setupFiberWebSocket(app *fiber.App, chatbot *gochatbot.Chatbot) {
    app.Get("/ws", websocket.New(func(c *websocket.Conn) {
        defer c.Close()

        for {
            var req struct {
                Message string `json:"message"`
            }

            // Read message
            if err := c.ReadJSON(&req); err != nil {
                log.Println("WebSocket read error:", err)
                break
            }

            // Get chatbot response
            ctx := context.Background()
            reply, err := chatbot.Ask(ctx, req.Message)
            if err != nil {
                c.WriteJSON(fiber.Map{"error": err.Error()})
                continue
            }

            // Send response
            if err := c.WriteJSON(fiber.Map{"reply": reply}); err != nil {
                log.Println("WebSocket write error:", err)
                break
            }
        }
    }))
}
```

## Chi Framework

### Installation

```bash
go get github.com/go-chi/chi/v5
go get github.com/RumenDamyanov/go-chatbot
```

### Basic Setup

```go
package main

import (
    "net/http"

    "github.com/go-chi/chi/v5"
    "github.com/go-chi/chi/v5/middleware"
    "github.com/RumenDamyanov/go-chatbot"
    "github.com/RumenDamyanov/go-chatbot/adapters"
    "github.com/RumenDamyanov/go-chatbot/config"
)

func main() {
    // Create configuration and chatbot
    cfg := config.Default()
    cfg.Model = "openai"
    cfg.OpenAI.APIKey = "your-api-key"

    chatbot, err := gochatbot.New(cfg)
    if err != nil {
        panic(err)
    }

    // Create Chi router
    r := chi.NewRouter()

    // Add middleware
    r.Use(middleware.Logger)
    r.Use(middleware.Recoverer)
    r.Use(middleware.RequestID)
    r.Use(middleware.RealIP)

    // Create adapter and setup routes
    adapter := adapters.NewChiAdapter(chatbot)
    adapter.SetupRoutes(r)

    // Start server
    http.ListenAndServe(":8080", r)
}
```

### Chi with Subrouters

```go
func setupChiSubrouters(r *chi.Mux, chatbot *gochatbot.Chatbot) {
    // API v1 routes
    r.Route("/api/v1", func(r chi.Router) {
        r.Use(middleware.BasicAuth("chatbot", map[string]string{
            "admin": "password",
        }))

        adapter := adapters.NewChiAdapter(chatbot)
        adapter.SetupRoutes(r)
    })

    // API v2 routes (future)
    r.Route("/api/v2", func(r chi.Router) {
        r.Use(middleware.Timeout(60 * time.Second))

        // Setup v2 routes here
        r.Get("/health", func(w http.ResponseWriter, r *http.Request) {
            w.Header().Set("Content-Type", "application/json")
            w.WriteHeader(http.StatusOK)
            w.Write([]byte(`{"status":"ok","version":"v2"}`))
        })
    })

    // Public routes
    r.Route("/public", func(r chi.Router) {
        r.Use(middleware.Throttle(10)) // Limit to 10 concurrent requests

        // Public chatbot with limited features
        publicAdapter := adapters.NewChiAdapter(chatbot)
        publicAdapter.SetupRoutesWithPrefix(r, "")
    })
}
```

## Vanilla net/http

### Basic Setup

```go
package main

import (
    "context"
    "encoding/json"
    "net/http"
    "time"

    "github.com/RumenDamyanov/go-chatbot"
    "github.com/RumenDamyanov/go-chatbot/config"
)

func main() {
    // Create configuration and chatbot
    cfg := config.Default()
    cfg.Model = "openai"
    cfg.OpenAI.APIKey = "your-api-key"

    chatbot, err := gochatbot.New(cfg)
    if err != nil {
        panic(err)
    }

    // Setup routes
    mux := http.NewServeMux()

    // Chat endpoint
    mux.HandleFunc("/chat", func(w http.ResponseWriter, r *http.Request) {
        if r.Method != http.MethodPost {
            http.Error(w, "Method not allowed", http.StatusMethodNotAllowed)
            return
        }

        var req struct {
            Message string `json:"message"`
        }

        if err := json.NewDecoder(r.Body).Decode(&req); err != nil {
            http.Error(w, "Invalid JSON", http.StatusBadRequest)
            return
        }

        ctx, cancel := context.WithTimeout(r.Context(), 30*time.Second)
        defer cancel()

        reply, err := chatbot.Ask(ctx, req.Message)
        if err != nil {
            http.Error(w, err.Error(), http.StatusInternalServerError)
            return
        }

        w.Header().Set("Content-Type", "application/json")
        json.NewEncoder(w).Encode(map[string]string{
            "reply": reply,
        })
    })

    // Health endpoint
    mux.HandleFunc("/health", func(w http.ResponseWriter, r *http.Request) {
        w.Header().Set("Content-Type", "application/json")
        w.WriteHeader(http.StatusOK)
        w.Write([]byte(`{"status":"ok"}`))
    })

    // Start server
    server := &http.Server{
        Addr:         ":8080",
        Handler:      mux,
        ReadTimeout:  15 * time.Second,
        WriteTimeout: 15 * time.Second,
        IdleTimeout:  60 * time.Second,
    }

    server.ListenAndServe()
}
```

### net/http with Middleware

```go
func withCORS(next http.Handler) http.Handler {
    return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        w.Header().Set("Access-Control-Allow-Origin", "*")
        w.Header().Set("Access-Control-Allow-Methods", "GET, POST, OPTIONS")
        w.Header().Set("Access-Control-Allow-Headers", "Content-Type, Authorization")

        if r.Method == "OPTIONS" {
            w.WriteHeader(http.StatusOK)
            return
        }

        next.ServeHTTP(w, r)
    })
}

func withLogging(next http.Handler) http.Handler {
    return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        start := time.Now()
        next.ServeHTTP(w, r)
        log.Printf("%s %s %v", r.Method, r.URL.Path, time.Since(start))
    })
}

func setupNetHTTPWithMiddleware(chatbot *gochatbot.Chatbot) {
    mux := http.NewServeMux()

    // Setup chatbot routes
    mux.HandleFunc("/chat", chatbot.HandleHTTP)

    // Apply middleware
    handler := withLogging(withCORS(mux))

    server := &http.Server{
        Addr:    ":8080",
        Handler: handler,
    }

    server.ListenAndServe()
}
```

## Advanced Integration Patterns

### Microservices Architecture

```go
// chatbot-service/main.go
package main

import (
    "github.com/gin-gonic/gin"
    "github.com/RumenDamyanov/go-chatbot"
    "github.com/RumenDamyanov/go-chatbot/adapters"
)

func main() {
    r := gin.Default()

    // Service discovery
    r.GET("/health", func(c *gin.Context) {
        c.JSON(200, gin.H{
            "service": "chatbot-service",
            "status":  "healthy",
            "version": "1.0.0",
        })
    })

    // Chatbot routes
    chatbot, _ := gochatbot.New(config.Default())
    adapter := adapters.NewGinAdapter(chatbot)
    adapter.SetupRoutesWithPrefix(r, "/api/chat")

    r.Run(":8080")
}
```

### Load Balancer Configuration

```go
func setupLoadBalancedChatbot() {
    // Create multiple chatbot instances with different models
    configs := []struct {
        name   string
        config *config.Config
    }{
        {"openai", &config.Config{Model: "openai"}},
        {"anthropic", &config.Config{Model: "anthropic"}},
        {"gemini", &config.Config{Model: "gemini"}},
    }

    r := gin.Default()

    for _, cfg := range configs {
        chatbot, _ := gochatbot.New(cfg.config)
        adapter := adapters.NewGinAdapter(chatbot)

        // Each model gets its own route
        adapter.SetupRoutesWithPrefix(r, "/api/"+cfg.name)
    }

    r.Run(":8080")
}
```

### Database Integration

```go
func setupWithDatabase(r *gin.Engine, chatbot *gochatbot.Chatbot) {
    // Database store for conversation history
    store, _ := database.NewSQLConversationStore("postgres", "connection-string")

    r.POST("/chat", func(c *gin.Context) {
        var req struct {
            Message        string `json:"message"`
            ConversationID string `json:"conversation_id"`
            UserID         string `json:"user_id"`
        }

        if err := c.ShouldBindJSON(&req); err != nil {
            c.JSON(400, gin.H{"error": err.Error()})
            return
        }

        ctx := c.Request.Context()

        // Save user message
        if req.ConversationID != "" {
            store.SaveMessage(ctx, req.ConversationID, "user", req.Message)
        }

        // Get chatbot response
        reply, err := chatbot.Ask(ctx, req.Message)
        if err != nil {
            c.JSON(500, gin.H{"error": err.Error()})
            return
        }

        // Save bot response
        if req.ConversationID != "" {
            store.SaveMessage(ctx, req.ConversationID, "assistant", reply)
        }

        c.JSON(200, gin.H{
            "reply":           reply,
            "conversation_id": req.ConversationID,
        })
    })
}
```

## Testing Framework Integration

### Unit Testing

```go
func TestGinAdapter(t *testing.T) {
    // Create test chatbot
    cfg := config.Default()
    cfg.Model = "free" // Use free model for testing
    chatbot, _ := gochatbot.New(cfg)

    // Create test router
    r := gin.New()
    adapter := adapters.NewGinAdapter(chatbot)
    adapter.SetupRoutes(r)

    // Test chat endpoint
    w := httptest.NewRecorder()
    req, _ := http.NewRequest("POST", "/chat", strings.NewReader(`{"message":"hello"}`))
    req.Header.Set("Content-Type", "application/json")

    r.ServeHTTP(w, req)

    assert.Equal(t, 200, w.Code)

    var response map[string]string
    err := json.Unmarshal(w.Body.Bytes(), &response)
    assert.NoError(t, err)
    assert.Contains(t, response, "reply")
}
```

### Integration Testing

```go
func TestIntegration(t *testing.T) {
    // Start test server
    go func() {
        r := gin.New()
        chatbot, _ := gochatbot.New(config.Default())
        adapter := adapters.NewGinAdapter(chatbot)
        adapter.SetupRoutes(r)
        r.Run(":8081")
    }()

    time.Sleep(100 * time.Millisecond) // Wait for server start

    // Test HTTP client
    resp, err := http.Post("http://localhost:8081/chat",
        "application/json",
        strings.NewReader(`{"message":"test"}`))

    assert.NoError(t, err)
    assert.Equal(t, 200, resp.StatusCode)

    defer resp.Body.Close()
}
```

## Best Practices

### Error Handling

1. **Consistent error responses across frameworks**
2. **Proper HTTP status codes**
3. **Structured error logging**
4. **Graceful degradation**

### Security

1. **Input validation and sanitization**
2. **Rate limiting and abuse prevention**
3. **Authentication and authorization**
4. **CORS configuration**

### Performance

1. **Connection pooling**
2. **Request timeouts**
3. **Response caching where appropriate**
4. **Monitoring and metrics**

### Monitoring

1. **Health check endpoints**
2. **Metrics collection**
3. **Request/response logging**
4. **Error tracking**

## Next Steps

- **[Frontend Integration](Frontend-Integration)** - Connect your web frontend
- **[AI Models](AI-Models)** - Configure different AI providers
- **[Best Practices](Best-Practices)** - Production deployment guidance
- **[Examples](Examples)** - Complete implementation examples

---

> 💡 **Pro Tip**: Choose the framework adapter that matches your existing tech stack for the smoothest integration experience!

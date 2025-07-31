# FAQ - Frequently Asked Questions

Quick answers to the most common questions about go-chatbot. Find solutions to typical scenarios and learn about best practices.

## General Questions

### What is go-chatbot?

**go-chatbot** is a powerful Go library for building AI-powered chatbots. It provides a unified interface to multiple AI providers (OpenAI, Anthropic, Google Gemini, etc.) with advanced features like streaming responses, conversation persistence, and vector embeddings.

### Which AI providers are supported?

Currently supported providers:
- **OpenAI**: GPT-4o, GPT-4o-mini, GPT-3.5-turbo
- **Anthropic**: Claude 3 (Opus, Sonnet, Haiku)
- **Google**: Gemini Pro, Gemini Pro Vision
- **xAI**: Grok models
- **Meta**: Llama models (via Ollama)
- **Ollama**: Local models
- **Free**: Mock provider for testing

### Is go-chatbot free to use?

Yes, the go-chatbot library itself is open source and free to use. However, you'll need API keys from AI providers (OpenAI, Anthropic, etc.) which have their own pricing. The library includes a free mock provider for testing and development.

### What Go version is required?

go-chatbot requires **Go 1.21 or higher**. We recommend using the latest stable Go version for best performance and security.

```bash
go version  # Should show 1.21 or higher
```

## Installation and Setup

### How do I install go-chatbot?

1. Initialize your Go module:
```bash
go mod init your-project-name
```

2. Add go-chatbot dependency:
```bash
go get github.com/RumenDamyanov/go-chatbot
```

3. Import in your code:
```go
import "github.com/RumenDamyanov/go-chatbot"
```

### How do I get API keys?

**OpenAI**:
1. Go to [platform.openai.com](https://platform.openai.com)
2. Sign up or log in
3. Navigate to API Keys section
4. Create new secret key (starts with `sk-`)

**Anthropic**:
1. Visit [console.anthropic.com](https://console.anthropic.com)
2. Sign up or log in
3. Go to API Keys
4. Generate new key (starts with `sk-ant-`)

**Google (Gemini)**:
1. Go to [Google AI Studio](https://makersuite.google.com/app/apikey)
2. Sign in with Google account
3. Create API key

### Where should I store API keys?

**Environment Variables** (Recommended):
```bash
export OPENAI_API_KEY="sk-your-key-here"
export ANTHROPIC_API_KEY="sk-ant-your-key-here"
```

**In code** (for development only):
```go
cfg := &config.Config{
    Model: "openai",
    OpenAI: config.OpenAIConfig{
        APIKey: "sk-your-key-here", // Never commit this!
    },
}
```

**Using .env files**:
```bash
# .env file
OPENAI_API_KEY=sk-your-key-here
ANTHROPIC_API_KEY=sk-ant-your-key-here
```

```go
import "github.com/joho/godotenv"

func init() {
    godotenv.Load()
}
```

## Usage Questions

### How do I create a simple chatbot?

```go
package main

import (
    "context"
    "fmt"
    "log"

    "github.com/RumenDamyanov/go-chatbot"
    "github.com/RumenDamyanov/go-chatbot/config"
)

func main() {
    cfg := config.Default()
    cfg.Model = "openai"
    cfg.OpenAI.APIKey = "your-api-key"

    chatbot, err := gochatbot.New(cfg)
    if err != nil {
        log.Fatal(err)
    }

    reply, err := chatbot.Ask(context.Background(), "Hello!")
    if err != nil {
        log.Fatal(err)
    }

    fmt.Println("Bot:", reply)
}
```

### How do I switch between different AI models?

You can configure different models in the config:

```go
// OpenAI GPT-4o
cfg := &config.Config{
    Model: "openai",
    OpenAI: config.OpenAIConfig{
        APIKey: "your-key",
        Model:  "gpt-4o",
    },
}

// Anthropic Claude
cfg := &config.Config{
    Model: "anthropic",
    Anthropic: config.AnthropicConfig{
        APIKey: "your-key",
        Model:  "claude-3-sonnet-20240229",
    },
}

// Free mock for testing
cfg := &config.Config{
    Model: "free",
}
```

### How do I implement streaming responses?

```go
err := chatbot.AskStream(ctx, "Tell me a story", func(chunk string) error {
    fmt.Print(chunk) // Print each chunk as it arrives
    return nil
})
if err != nil {
    log.Fatal(err)
}
```

For web streaming with Server-Sent Events:
```go
func streamHandler(w http.ResponseWriter, r *http.Request) {
    w.Header().Set("Content-Type", "text/event-stream")
    w.Header().Set("Cache-Control", "no-cache")
    w.Header().Set("Connection", "keep-alive")

    flusher := w.(http.Flusher)

    err := chatbot.AskStream(r.Context(), message, func(chunk string) error {
        fmt.Fprintf(w, "data: %s\n\n", chunk)
        flusher.Flush()
        return nil
    })

    if err != nil {
        fmt.Fprintf(w, "event: error\ndata: %s\n\n", err.Error())
    }
}
```

### How do I save conversation history?

```go
import "github.com/RumenDamyanov/go-chatbot/database"

// Create database store
store, err := database.NewSQLConversationStore("sqlite", "./conversations.db")
if err != nil {
    log.Fatal(err)
}

// Create conversation
convID, err := store.CreateConversation(ctx, "user123", "My Chat")
if err != nil {
    log.Fatal(err)
}

// Save messages
err = store.SaveMessage(ctx, convID, "user", "Hello!")
if err != nil {
    log.Fatal(err)
}

err = store.SaveMessage(ctx, convID, "assistant", "Hi there!")
if err != nil {
    log.Fatal(err)
}

// Retrieve conversation
conversation, err := store.GetConversation(ctx, convID)
if err != nil {
    log.Fatal(err)
}
```

### How do I use embeddings for knowledge base?

```go
import "github.com/RumenDamyanov/go-chatbot/embeddings"

// Create embedding provider
provider := embeddings.NewOpenAIEmbeddingProvider(apiKey, "text-embedding-3-small")
vectorStore := embeddings.NewInMemoryVectorStore()

// Add knowledge
err := vectorStore.Add(ctx, provider, "doc1", "Go is a programming language...")
if err != nil {
    log.Fatal(err)
}

// Search for relevant information
results, err := vectorStore.Search(ctx, provider, "What is Go?", 3)
if err != nil {
    log.Fatal(err)
}

// Use results to enhance prompt
context := ""
for _, result := range results {
    context += result.Text + "\n"
}

enhancedPrompt := fmt.Sprintf("Context: %s\n\nQuestion: %s", context, question)
reply, err := chatbot.Ask(ctx, enhancedPrompt)
```

## Web Integration

### How do I create a web chatbot?

Using Gin framework:

```go
package main

import (
    "github.com/gin-gonic/gin"
    "github.com/RumenDamyanov/go-chatbot"
    "github.com/RumenDamyanov/go-chatbot/adapters"
    "github.com/RumenDamyanov/go-chatbot/config"
)

func main() {
    cfg := config.Default()
    cfg.Model = "openai"
    cfg.OpenAI.APIKey = "your-key"

    chatbot, err := gochatbot.New(cfg)
    if err != nil {
        panic(err)
    }

    r := gin.Default()

    // Setup chatbot routes
    adapter := adapters.NewGinAdapter(chatbot)
    adapter.SetupRoutes(r)

    r.Run(":8080")
}
```

### How do I handle CORS for web browsers?

```go
func corsMiddleware() gin.HandlerFunc {
    return func(c *gin.Context) {
        c.Header("Access-Control-Allow-Origin", "*")
        c.Header("Access-Control-Allow-Methods", "GET, POST, OPTIONS")
        c.Header("Access-Control-Allow-Headers", "Content-Type, Authorization")

        if c.Request.Method == "OPTIONS" {
            c.AbortWithStatus(204)
            return
        }

        c.Next()
    }
}

r.Use(corsMiddleware())
```

### How do I add authentication?

```go
import "github.com/golang-jwt/jwt/v5"

func authMiddleware(secretKey string) gin.HandlerFunc {
    return func(c *gin.Context) {
        tokenString := c.GetHeader("Authorization")
        if tokenString == "" {
            c.JSON(401, gin.H{"error": "No authorization header"})
            c.Abort()
            return
        }

        tokenString = strings.TrimPrefix(tokenString, "Bearer ")

        token, err := jwt.Parse(tokenString, func(token *jwt.Token) (interface{}, error) {
            return []byte(secretKey), nil
        })

        if err != nil || !token.Valid {
            c.JSON(401, gin.H{"error": "Invalid token"})
            c.Abort()
            return
        }

        c.Next()
    }
}

// Use middleware
r.Use(authMiddleware("your-secret-key"))
```

## Advanced Features

### How do I implement rate limiting?

```go
import "golang.org/x/time/rate"

type RateLimitedChatbot struct {
    chatbot *gochatbot.Chatbot
    limiter *rate.Limiter
}

func NewRateLimitedChatbot(chatbot *gochatbot.Chatbot, rps float64) *RateLimitedChatbot {
    return &RateLimitedChatbot{
        chatbot: chatbot,
        limiter: rate.NewLimiter(rate.Limit(rps), 1),
    }
}

func (rl *RateLimitedChatbot) Ask(ctx context.Context, message string) (string, error) {
    if err := rl.limiter.Wait(ctx); err != nil {
        return "", err
    }
    return rl.chatbot.Ask(ctx, message)
}
```

### How do I filter inappropriate content?

```go
type ContentFilter struct {
    blockedWords []string
}

func (cf *ContentFilter) FilterInput(input string) (bool, string) {
    lower := strings.ToLower(input)
    for _, word := range cf.blockedWords {
        if strings.Contains(lower, word) {
            return false, "Content contains inappropriate language"
        }
    }
    return true, ""
}

// Use before sending to chatbot
if allowed, reason := filter.FilterInput(userMessage); !allowed {
    return "", fmt.Errorf("message blocked: %s", reason)
}
```

### How do I implement conversation context?

```go
type ContextualChatbot struct {
    chatbot *gochatbot.Chatbot
    history map[string][]Message
}

type Message struct {
    Role    string
    Content string
}

func (cc *ContextualChatbot) AskWithContext(ctx context.Context, userID, message string) (string, error) {
    // Get conversation history
    history := cc.history[userID]

    // Add user message
    history = append(history, Message{Role: "user", Content: message})

    // Build context-aware prompt
    contextPrompt := cc.buildContextPrompt(history)

    // Get response
    reply, err := cc.chatbot.Ask(ctx, contextPrompt)
    if err != nil {
        return "", err
    }

    // Add assistant response to history
    history = append(history, Message{Role: "assistant", Content: reply})

    // Limit history size (keep last 10 messages)
    if len(history) > 10 {
        history = history[len(history)-10:]
    }

    cc.history[userID] = history
    return reply, nil
}

func (cc *ContextualChatbot) buildContextPrompt(history []Message) string {
    var prompt strings.Builder
    for _, msg := range history {
        prompt.WriteString(fmt.Sprintf("%s: %s\n", msg.Role, msg.Content))
    }
    return prompt.String()
}
```

## Performance and Optimization

### How can I improve response times?

1. **Use faster models**:
```go
cfg.OpenAI.Model = "gpt-4o-mini" // Faster than gpt-4o
```

2. **Reduce token limits**:
```go
cfg.MaxTokens = 500 // Shorter responses = faster
```

3. **Implement caching**:
```go
var responseCache = make(map[string]string)

func cachedAsk(chatbot *gochatbot.Chatbot, message string) (string, error) {
    if cached, exists := responseCache[message]; exists {
        return cached, nil
    }

    reply, err := chatbot.Ask(context.Background(), message)
    if err != nil {
        return "", err
    }

    responseCache[message] = reply
    return reply, nil
}
```

4. **Use connection pooling**:
```go
var httpClient = &http.Client{
    Transport: &http.Transport{
        MaxIdleConns:        100,
        MaxConnsPerHost:     20,
        MaxIdleConnsPerHost: 20,
        IdleConnTimeout:     90 * time.Second,
    },
}
```

### How do I handle high traffic?

1. **Implement request queuing**:
```go
type ChatQueue struct {
    requests chan ChatRequest
    workers  int
}

func NewChatQueue(workers int) *ChatQueue {
    cq := &ChatQueue{
        requests: make(chan ChatRequest, 1000),
        workers:  workers,
    }

    for i := 0; i < workers; i++ {
        go cq.worker()
    }

    return cq
}

func (cq *ChatQueue) worker() {
    for req := range cq.requests {
        reply, err := req.Chatbot.Ask(req.Context, req.Message)
        req.ResponseChan <- ChatResponse{Reply: reply, Error: err}
    }
}
```

2. **Use load balancing**:
```go
type LoadBalancer struct {
    chatbots []*gochatbot.Chatbot
    current  int
    mutex    sync.Mutex
}

func (lb *LoadBalancer) GetChatbot() *gochatbot.Chatbot {
    lb.mutex.Lock()
    defer lb.mutex.Unlock()

    chatbot := lb.chatbots[lb.current]
    lb.current = (lb.current + 1) % len(lb.chatbots)
    return chatbot
}
```

### How do I monitor performance?

```go
import "github.com/prometheus/client_golang/prometheus"

var (
    requestDuration = prometheus.NewHistogramVec(
        prometheus.HistogramOpts{
            Name: "chatbot_request_duration_seconds",
            Help: "Duration of chatbot requests",
        },
        []string{"model"},
    )

    requestsTotal = prometheus.NewCounterVec(
        prometheus.CounterOpts{
            Name: "chatbot_requests_total",
            Help: "Total number of chatbot requests",
        },
        []string{"model", "status"},
    )
)

func monitoredAsk(chatbot *gochatbot.Chatbot, model, message string) (string, error) {
    start := time.Now()
    defer func() {
        requestDuration.WithLabelValues(model).Observe(time.Since(start).Seconds())
    }()

    reply, err := chatbot.Ask(context.Background(), message)

    status := "success"
    if err != nil {
        status = "error"
    }
    requestsTotal.WithLabelValues(model, status).Inc()

    return reply, err
}
```

## Deployment

### How do I deploy with Docker?

Create a `Dockerfile`:
```dockerfile
FROM golang:1.21-alpine AS builder

WORKDIR /app
COPY go.mod go.sum ./
RUN go mod download

COPY . .
RUN CGO_ENABLED=0 GOOS=linux go build -o main .

FROM alpine:latest
RUN apk --no-cache add ca-certificates
WORKDIR /root/
COPY --from=builder /app/main .
EXPOSE 8080
CMD ["./main"]
```

Build and run:
```bash
docker build -t my-chatbot .
docker run -p 8080:8080 -e OPENAI_API_KEY=your-key my-chatbot
```

### How do I deploy to Kubernetes?

Create deployment YAML:
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: chatbot
spec:
  replicas: 3
  selector:
    matchLabels:
      app: chatbot
  template:
    metadata:
      labels:
        app: chatbot
    spec:
      containers:
      - name: chatbot
        image: my-chatbot:latest
        ports:
        - containerPort: 8080
        env:
        - name: OPENAI_API_KEY
          valueFrom:
            secretKeyRef:
              name: chatbot-secrets
              key: openai-api-key
---
apiVersion: v1
kind: Service
metadata:
  name: chatbot-service
spec:
  selector:
    app: chatbot
  ports:
  - port: 80
    targetPort: 8080
  type: LoadBalancer
```

Deploy:
```bash
kubectl apply -f deployment.yaml
```

### How do I handle environment variables in production?

1. **Use Kubernetes secrets**:
```bash
kubectl create secret generic chatbot-secrets \
  --from-literal=openai-api-key=your-key \
  --from-literal=jwt-secret=your-jwt-secret
```

2. **Use Docker secrets**:
```bash
echo "your-api-key" | docker secret create openai_key -
```

3. **Use environment files**:
```bash
# In production.env
OPENAI_API_KEY=your-key
ENVIRONMENT=production
LOG_LEVEL=info
```

## Troubleshooting

### Why am I getting "rate limit exceeded" errors?

This usually means you're hitting API rate limits. Solutions:

1. **Implement exponential backoff**:
```go
func askWithBackoff(chatbot *gochatbot.Chatbot, message string) (string, error) {
    for i := 0; i < 5; i++ {
        reply, err := chatbot.Ask(context.Background(), message)
        if err == nil {
            return reply, nil
        }

        if strings.Contains(err.Error(), "rate limit") {
            wait := time.Duration(math.Pow(2, float64(i))) * time.Second
            time.Sleep(wait)
            continue
        }

        return "", err
    }
    return "", fmt.Errorf("max retries exceeded")
}
```

2. **Use cheaper models** for high-frequency requests
3. **Implement request queuing** to control rate

### Why are my responses slow?

Common causes and solutions:

1. **Using expensive models**: Switch to faster models like `gpt-4o-mini`
2. **Large token limits**: Reduce `MaxTokens` in config
3. **Network latency**: Use connection pooling
4. **No caching**: Implement response caching for common queries

### Why am I getting connection timeouts?

1. **Increase timeout**:
```go
ctx, cancel := context.WithTimeout(context.Background(), 60*time.Second)
defer cancel()
```

2. **Check network connectivity**:
```bash
curl -I https://api.openai.com
```

3. **Use retry logic** for transient failures

### How do I debug API key issues?

1. **Test API key directly**:
```bash
curl -H "Authorization: Bearer $OPENAI_API_KEY" \
     https://api.openai.com/v1/models
```

2. **Check environment loading**:
```go
fmt.Println("API Key:", os.Getenv("OPENAI_API_KEY"))
```

3. **Verify key format**: OpenAI keys start with `sk-`, Anthropic with `sk-ant-`

## Contributing

### How can I contribute to go-chatbot?

1. **Report bugs**: Create issues on [GitHub](https://github.com/RumenDamyanov/go-chatbot/issues)
2. **Suggest features**: Open feature requests
3. **Submit pull requests**: Follow the contribution guidelines
4. **Improve documentation**: Help make the docs better
5. **Share examples**: Contribute examples and use cases

### How do I report a bug?

When reporting bugs, please include:

1. **Go version**: `go version`
2. **go-chatbot version**: Check your `go.mod`
3. **Operating system**: Linux, macOS, Windows
4. **Minimal reproduction code**
5. **Error messages and logs**
6. **Expected vs actual behavior**

### How do I request a new feature?

1. Check if the feature already exists in documentation
2. Search existing issues to avoid duplicates
3. Create a new issue with:
   - Clear description of the feature
   - Use case and motivation
   - Proposed API if applicable
   - Willingness to implement it

## License and Legal

### What license does go-chatbot use?

go-chatbot is open source software licensed under the MIT License. This means you can:

- ✅ Use it commercially
- ✅ Modify it
- ✅ Distribute it
- ✅ Use it privately

You must include the original license notice.

### Are there any usage restrictions?

The library itself has no restrictions beyond the MIT license. However:

- **API providers** (OpenAI, Anthropic, etc.) have their own terms of service
- **Rate limits** and **pricing** apply to API usage
- **Content policies** of AI providers must be followed

### How do I handle data privacy?

1. **Don't log sensitive data**:
```go
// Good
log.Printf("Request processed for user %s", userID)

// Bad - don't log message content
log.Printf("User message: %s", message)
```

2. **Use proper data retention**:
```go
// Implement automatic cleanup
func cleanupOldConversations(store *database.ConversationStore) {
    cutoff := time.Now().AddDate(0, -6, 0) // 6 months ago
    store.DeleteConversationsBefore(cutoff)
}
```

3. **Follow regulations** like GDPR, CCPA based on your jurisdiction

---

## Still Have Questions?

- 📚 **Documentation**: Check the [wiki](https://github.com/RumenDamyanov/go-chatbot/wiki)
- 🐛 **Issues**: Report bugs on [GitHub Issues](https://github.com/RumenDamyanov/go-chatbot/issues)
- 💬 **Discussions**: Ask questions in [GitHub Discussions](https://github.com/RumenDamyanov/go-chatbot/discussions)
- 📧 **Contact**: Reach out to the maintainers

> 💡 **Tip**: Before asking a question, try searching the existing issues and documentation. You might find the answer quickly!

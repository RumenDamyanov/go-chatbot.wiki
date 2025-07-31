# Troubleshooting

Common issues and solutions for go-chatbot. Find quick fixes, debugging tips, and resolution strategies for the most frequent problems.

## Installation Issues

### Go Module Problems

**Problem**: `go mod tidy` fails with dependency errors

```bash
go: github.com/RumenDamyanov/go-chatbot@latest: module contains a go.mod file, so major version must be tagged
```

**Solution**:
1. Check Go version compatibility:
```bash
go version  # Ensure Go 1.21+
```

2. Clear module cache:
```bash
go clean -modcache
go mod download
```

3. Use specific version:
```go
// In go.mod
require github.com/RumenDamyanov/go-chatbot v1.0.0
```

### Import Path Issues

**Problem**: Cannot import go-chatbot package

```go
// This might fail
import "github.com/RumenDamyanov/go-chatbot"
```

**Solution**:
1. Initialize Go module in your project:
```bash
go mod init your-project-name
go mod tidy
```

2. Verify the import path:
```go
import (
    "github.com/RumenDamyanov/go-chatbot"
    "github.com/RumenDamyanov/go-chatbot/config"
)
```

### Build Errors

**Problem**: Multiple `main` functions when building

```bash
found packages main (client.go) and main (main.go) in /path/to/project
```

**Solution**:
1. Move test clients to separate directories:
```bash
mkdir examples/client
mv client.go examples/client/
```

2. Or use build tags:
```go
//go:build ignore
// +build ignore

package main
```

## Configuration Issues

### API Key Problems

**Problem**: "Invalid API key" or "Unauthorized" errors

**Debugging Steps**:
1. Verify API key format:
```bash
# OpenAI key should start with 'sk-'
echo $OPENAI_API_KEY | grep '^sk-'

# Anthropic key should start with 'sk-ant-'
echo $ANTHROPIC_API_KEY | grep '^sk-ant-'
```

2. Test API key directly:
```bash
# Test OpenAI
curl -H "Authorization: Bearer $OPENAI_API_KEY" \
     -H "Content-Type: application/json" \
     -d '{"model":"gpt-4o-mini","messages":[{"role":"user","content":"test"}],"max_tokens":5}' \
     https://api.openai.com/v1/chat/completions

# Test Anthropic
curl -H "x-api-key: $ANTHROPIC_API_KEY" \
     -H "Content-Type: application/json" \
     -d '{"model":"claude-3-haiku-20240307","max_tokens":5,"messages":[{"role":"user","content":"test"}]}' \
     https://api.anthropic.com/v1/messages
```

3. Check environment loading:
```go
package main

import (
    "fmt"
    "os"
)

func main() {
    key := os.Getenv("OPENAI_API_KEY")
    if key == "" {
        fmt.Println("❌ API key not found")
    } else {
        fmt.Printf("✅ API key loaded: %s...\n", key[:10])
    }
}
```

### Model Configuration Issues

**Problem**: "Model not found" or "Model not supported"

**Solution**:
```go
// Check available models for each provider
cfg := &config.Config{
    Model: "openai",
    OpenAI: config.OpenAIConfig{
        APIKey: "your-key",
        Model:  "gpt-4o-mini", // Use supported model
    },
}

// Common supported models:
// OpenAI: gpt-4o, gpt-4o-mini, gpt-3.5-turbo
// Anthropic: claude-3-opus-20240229, claude-3-sonnet-20240229, claude-3-haiku-20240307
// Gemini: gemini-pro, gemini-pro-vision
```

## Runtime Errors

### Connection Timeouts

**Problem**: Requests timing out

```
context deadline exceeded
```

**Solution**:
1. Increase timeout:
```go
ctx, cancel := context.WithTimeout(context.Background(), 60*time.Second)
defer cancel()

reply, err := chatbot.Ask(ctx, message)
```

2. Implement retry logic:
```go
func askWithRetry(chatbot *gochatbot.Chatbot, message string, maxRetries int) (string, error) {
    for i := 0; i < maxRetries; i++ {
        ctx, cancel := context.WithTimeout(context.Background(), 30*time.Second)
        reply, err := chatbot.Ask(ctx, message)
        cancel()

        if err == nil {
            return reply, nil
        }

        if !isRetryable(err) {
            return "", err
        }

        time.Sleep(time.Duration(i+1) * time.Second)
    }
    return "", fmt.Errorf("max retries exceeded")
}

func isRetryable(err error) bool {
    return strings.Contains(err.Error(), "timeout") ||
           strings.Contains(err.Error(), "connection") ||
           strings.Contains(err.Error(), "network")
}
```

### Rate Limiting Errors

**Problem**: "Rate limit exceeded" errors

```
rate limit exceeded, please try again later
```

**Solution**:
1. Implement exponential backoff:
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

2. Use different models for different use cases:
```go
// Use cheaper models for high-frequency requests
fastConfig := &config.Config{
    Model: "openai",
    OpenAI: config.OpenAIConfig{
        Model: "gpt-4o-mini", // Cheaper and faster
    },
}

// Use premium models for complex requests
premiumConfig := &config.Config{
    Model: "openai",
    OpenAI: config.OpenAIConfig{
        Model: "gpt-4o", // More expensive but higher quality
    },
}
```

### Memory and Performance Issues

**Problem**: High memory usage or slow responses

**Debugging**:
1. Profile memory usage:
```go
import (
    _ "net/http/pprof"
    "net/http"
)

func main() {
    // Enable profiling
    go func() {
        log.Println(http.ListenAndServe("localhost:6060", nil))
    }()

    // Your chatbot code here
}

// Access profiling at http://localhost:6060/debug/pprof/
```

2. Monitor goroutines:
```bash
go tool pprof http://localhost:6060/debug/pprof/goroutine
```

3. Optimize memory usage:
```go
// Use object pooling for frequent allocations
var requestPool = sync.Pool{
    New: func() interface{} {
        return &ChatRequest{}
    },
}

func handleRequest(message string) {
    req := requestPool.Get().(*ChatRequest)
    defer requestPool.Put(req)

    req.Reset()
    req.Message = message

    // Process request
}
```

## Database Issues

### Connection Problems

**Problem**: Database connection failures

```
failed to connect to database: connection refused
```

**Solution**:
1. Verify database is running:
```bash
# For PostgreSQL
pg_isready -h localhost -p 5432

# For SQLite
ls -la ./database.db
```

2. Check connection string:
```go
// PostgreSQL
dbURL := "postgres://user:password@localhost:5432/chatbot_db?sslmode=disable"

// SQLite
dbURL := "sqlite://./chatbot.db"

// Test connection
db, err := sql.Open("postgres", dbURL)
if err != nil {
    log.Fatal(err)
}
defer db.Close()

if err := db.Ping(); err != nil {
    log.Fatal("Cannot ping database:", err)
}
```

3. Create database and tables:
```sql
-- PostgreSQL
CREATE DATABASE chatbot_db;

-- Use the database
\c chatbot_db;

-- Create tables (see schema in database package)
CREATE TABLE conversations (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id VARCHAR(255) NOT NULL,
    title VARCHAR(500),
    created_at TIMESTAMP DEFAULT NOW(),
    updated_at TIMESTAMP DEFAULT NOW()
);
```

### Migration Issues

**Problem**: Schema version mismatches

**Solution**:
1. Check current schema version:
```sql
SELECT version FROM schema_migrations ORDER BY version DESC LIMIT 1;
```

2. Run migrations manually:
```go
package main

import (
    "database/sql"
    "github.com/RumenDamyanov/go-chatbot/database"
)

func main() {
    db, err := sql.Open("postgres", "your-connection-string")
    if err != nil {
        panic(err)
    }
    defer db.Close()

    store, err := database.NewSQLConversationStore("postgres", db)
    if err != nil {
        panic(err)
    }

    if err := store.Migrate(); err != nil {
        panic(err)
    }

    fmt.Println("✅ Database migration completed")
}
```

## Streaming Issues

### WebSocket Connection Problems

**Problem**: WebSocket connections dropping or failing

**Solution**:
1. Add proper error handling:
```go
func handleWebSocket(w http.ResponseWriter, r *http.Request) {
    upgrader := websocket.Upgrader{
        CheckOrigin: func(r *http.Request) bool {
            return true // Configure properly for production
        },
        HandshakeTimeout: 45 * time.Second,
    }

    conn, err := upgrader.Upgrade(w, r, nil)
    if err != nil {
        log.Printf("WebSocket upgrade failed: %v", err)
        return
    }
    defer conn.Close()

    // Set read/write deadlines
    conn.SetReadDeadline(time.Now().Add(60 * time.Second))
    conn.SetWriteDeadline(time.Now().Add(10 * time.Second))

    // Handle messages with ping/pong
    conn.SetPongHandler(func(string) error {
        conn.SetReadDeadline(time.Now().Add(60 * time.Second))
        return nil
    })

    // Send ping messages
    ticker := time.NewTicker(30 * time.Second)
    defer ticker.Stop()

    go func() {
        for range ticker.C {
            if err := conn.WriteMessage(websocket.PingMessage, nil); err != nil {
                return
            }
        }
    }()

    // Handle messages
    for {
        var msg Message
        if err := conn.ReadJSON(&msg); err != nil {
            if websocket.IsUnexpectedCloseError(err, websocket.CloseGoingAway, websocket.CloseAbnormalClosure) {
                log.Printf("WebSocket error: %v", err)
            }
            break
        }

        // Process message
        handleMessage(conn, msg)
    }
}
```

### Server-Sent Events Issues

**Problem**: SSE connections not working properly

**Solution**:
1. Fix headers and formatting:
```go
func streamHandler(w http.ResponseWriter, r *http.Request) {
    // Set proper headers
    w.Header().Set("Content-Type", "text/event-stream")
    w.Header().Set("Cache-Control", "no-cache")
    w.Header().Set("Connection", "keep-alive")
    w.Header().Set("Access-Control-Allow-Origin", "*")

    // Ensure the ResponseWriter supports flushing
    flusher, ok := w.(http.Flusher)
    if !ok {
        http.Error(w, "Streaming unsupported", http.StatusInternalServerError)
        return
    }

    // Send initial event
    fmt.Fprint(w, "data: Connected\n\n")
    flusher.Flush()

    // Stream response
    err := chatbot.AskStream(r.Context(), message, func(chunk string) error {
        // Escape newlines in JSON
        data := strings.ReplaceAll(chunk, "\n", "\\n")
        fmt.Fprintf(w, "data: %s\n\n", data)
        flusher.Flush()

        // Check if client disconnected
        select {
        case <-r.Context().Done():
            return r.Context().Err()
        default:
            return nil
        }
    })

    if err != nil {
        fmt.Fprintf(w, "event: error\ndata: %s\n\n", err.Error())
        flusher.Flush()
    } else {
        fmt.Fprint(w, "event: done\ndata: \n\n")
        flusher.Flush()
    }
}
```

## Security Issues

### Authentication Problems

**Problem**: JWT token validation failing

**Solution**:
1. Debug token validation:
```go
func debugJWT(tokenString string) {
    token, err := jwt.Parse(tokenString, func(token *jwt.Token) (interface{}, error) {
        if _, ok := token.Method.(*jwt.SigningMethodHMAC); !ok {
            return nil, fmt.Errorf("unexpected signing method: %v", token.Header["alg"])
        }
        return []byte("your-secret-key"), nil
    })

    if err != nil {
        fmt.Printf("Token parse error: %v\n", err)
        return
    }

    if claims, ok := token.Claims.(jwt.MapClaims); ok && token.Valid {
        fmt.Printf("Token claims: %+v\n", claims)
        fmt.Printf("Token valid: %v\n", token.Valid)

        // Check expiration
        if exp, ok := claims["exp"].(float64); ok {
            expTime := time.Unix(int64(exp), 0)
            fmt.Printf("Token expires: %v (valid: %v)\n", expTime, time.Now().Before(expTime))
        }
    } else {
        fmt.Printf("Invalid token or claims\n")
    }
}
```

2. Verify token generation:
```go
func generateTestToken() {
    token := jwt.NewWithClaims(jwt.SigningMethodHS256, jwt.MapClaims{
        "user_id": "test-user",
        "exp":     time.Now().Add(time.Hour * 24).Unix(),
        "iat":     time.Now().Unix(),
    })

    tokenString, err := token.SignedString([]byte("your-secret-key"))
    if err != nil {
        fmt.Printf("Token generation error: %v\n", err)
        return
    }

    fmt.Printf("Generated token: %s\n", tokenString)
}
```

### CORS Issues

**Problem**: Browser blocking requests due to CORS

**Solution**:
```go
func corsMiddleware(next http.HandlerFunc) http.HandlerFunc {
    return func(w http.ResponseWriter, r *http.Request) {
        // Set CORS headers
        w.Header().Set("Access-Control-Allow-Origin", "*") // Configure properly for production
        w.Header().Set("Access-Control-Allow-Methods", "GET, POST, PUT, DELETE, OPTIONS")
        w.Header().Set("Access-Control-Allow-Headers", "Content-Type, Authorization")
        w.Header().Set("Access-Control-Max-Age", "86400")

        // Handle preflight requests
        if r.Method == "OPTIONS" {
            w.WriteHeader(http.StatusOK)
            return
        }

        next.ServeHTTP(w, r)
    }
}
```

## Deployment Issues

### Docker Problems

**Problem**: Docker container fails to start

**Debugging**:
1. Check container logs:
```bash
docker logs chatbot-container
docker logs -f chatbot-container  # Follow logs
```

2. Debug inside container:
```bash
docker run -it --entrypoint /bin/sh chatbot-image
```

3. Common Dockerfile fixes:
```dockerfile
# Ensure proper user permissions
RUN adduser -D -s /bin/sh appuser
RUN chown -R appuser:appuser /app
USER appuser

# Set proper working directory
WORKDIR /app

# Copy files with proper permissions
COPY --chown=appuser:appuser . .

# Use explicit port
EXPOSE 8080
ENV PORT=8080

# Add health check
HEALTHCHECK --interval=30s --timeout=3s --start-period=5s --retries=3 \
    CMD wget --no-verbose --tries=1 --spider http://localhost:8080/health || exit 1
```

### Kubernetes Issues

**Problem**: Pods not starting or crashing

**Debugging**:
1. Check pod status:
```bash
kubectl get pods
kubectl describe pod chatbot-pod-name
kubectl logs chatbot-pod-name
kubectl logs -f chatbot-pod-name  # Follow logs
```

2. Check resource limits:
```yaml
resources:
  requests:
    memory: "256Mi"
    cpu: "250m"
  limits:
    memory: "512Mi"
    cpu: "500m"
```

3. Verify secrets and config maps:
```bash
kubectl get secrets
kubectl describe secret chatbot-secrets
kubectl get configmaps
kubectl describe configmap chatbot-config
```

## Performance Issues

### Slow Response Times

**Problem**: Chatbot responses taking too long

**Debugging**:
1. Add timing measurements:
```go
func timedAsk(chatbot *gochatbot.Chatbot, message string) (string, error) {
    start := time.Now()
    defer func() {
        fmt.Printf("Request took: %v\n", time.Since(start))
    }()

    return chatbot.Ask(context.Background(), message)
}
```

2. Profile network requests:
```go
import "net/http/httptrace"

func traceHTTP() *http.Client {
    trace := &httptrace.ClientTrace{
        DNSStart: func(info httptrace.DNSStartInfo) {
            fmt.Printf("DNS lookup started for %s\n", info.Host)
        },
        DNSDone: func(info httptrace.DNSDoneInfo) {
            fmt.Printf("DNS lookup completed in %v\n", info.Addrs)
        },
        ConnectStart: func(network, addr string) {
            fmt.Printf("Connecting to %s\n", addr)
        },
        ConnectDone: func(network, addr string, err error) {
            if err != nil {
                fmt.Printf("Connection failed: %v\n", err)
            } else {
                fmt.Printf("Connected to %s\n", addr)
            }
        },
    }

    return &http.Client{
        Transport: &http.Transport{},
        Timeout:   30 * time.Second,
    }
}
```

3. Optimize model parameters:
```go
// For faster responses
cfg := &config.Config{
    MaxTokens:   500,    // Limit response length
    Temperature: 0.3,    // Lower temperature for faster generation
    Model:      "gpt-4o-mini", // Use faster model
}
```

### High Memory Usage

**Problem**: Application consuming too much memory

**Solution**:
1. Use memory profiling:
```bash
go tool pprof http://localhost:6060/debug/pprof/heap
(pprof) top
(pprof) list main.main
```

2. Implement connection pooling:
```go
var httpClient = &http.Client{
    Transport: &http.Transport{
        MaxIdleConns:        100,
        MaxConnsPerHost:     20,
        MaxIdleConnsPerHost: 20,
        IdleConnTimeout:     90 * time.Second,
    },
    Timeout: 30 * time.Second,
}
```

3. Use object pooling for frequent allocations:
```go
var bufferPool = sync.Pool{
    New: func() interface{} {
        return make([]byte, 0, 1024)
    },
}

func processMessage(msg string) {
    buf := bufferPool.Get().([]byte)
    defer bufferPool.Put(buf[:0])

    // Use buf for processing
}
```

## Getting Help

### Enable Debug Logging

```go
import "log/slog"

func enableDebugLogging() {
    opts := &slog.HandlerOptions{
        Level: slog.LevelDebug,
    }
    handler := slog.NewTextHandler(os.Stdout, opts)
    logger := slog.New(handler)
    slog.SetDefault(logger)
}
```

### Collecting Diagnostic Information

```go
func collectDiagnostics() {
    fmt.Printf("Go version: %s\n", runtime.Version())
    fmt.Printf("OS/Arch: %s/%s\n", runtime.GOOS, runtime.GOARCH)
    fmt.Printf("NumCPU: %d\n", runtime.NumCPU())
    fmt.Printf("NumGoroutine: %d\n", runtime.NumGoroutine())

    var m runtime.MemStats
    runtime.ReadMemStats(&m)
    fmt.Printf("Alloc: %d KB\n", m.Alloc/1024)
    fmt.Printf("TotalAlloc: %d KB\n", m.TotalAlloc/1024)
    fmt.Printf("Sys: %d KB\n", m.Sys/1024)
    fmt.Printf("NumGC: %d\n", m.NumGC)
}
```

### Community Support

1. **GitHub Issues**: Report bugs at [github.com/RumenDamyanov/go-chatbot/issues](https://github.com/RumenDamyanov/go-chatbot/issues)
2. **Discussions**: Ask questions in [GitHub Discussions](https://github.com/RumenDamyanov/go-chatbot/discussions)
3. **Documentation**: Check the [wiki](https://github.com/RumenDamyanov/go-chatbot/wiki) for latest information

## Next Steps

- **[FAQ](FAQ)** - Frequently asked questions
- **[Best Practices](Best-Practices)** - Production guidelines
- **[Examples](Examples)** - Working examples for reference
- **[Configuration](Configuration)** - Detailed configuration options

---

> 🔧 **Need More Help?** If you can't find a solution here, check the FAQ or create an issue on GitHub with detailed information about your problem.

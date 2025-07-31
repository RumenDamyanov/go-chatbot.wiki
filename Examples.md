# Examples

Real-world implementations and use cases for go-chatbot. From simple chatbots to advanced enterprise solutions.

## Quick Examples

### Simple Chatbot

A basic chatbot with minimal setup:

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
    // Create configuration
    cfg := config.Default()
    cfg.Model = "openai"
    cfg.OpenAI.APIKey = "your-api-key"
    cfg.Prompt = "You are a helpful assistant."

    // Create chatbot
    chatbot, err := gochatbot.New(cfg)
    if err != nil {
        log.Fatal(err)
    }

    // Start conversation
    ctx := context.Background()
    reply, err := chatbot.Ask(ctx, "Hello! Can you help me?")
    if err != nil {
        log.Fatal(err)
    }

    fmt.Printf("🤖: %s\n", reply)
}
```

### Web Chatbot with Gin

A complete web-based chatbot:

```go
package main

import (
    "net/http"
    "os"

    "github.com/gin-gonic/gin"
    "github.com/RumenDamyanov/go-chatbot"
    "github.com/RumenDamyanov/go-chatbot/adapters"
    "github.com/RumenDamyanov/go-chatbot/config"
)

func main() {
    // Configuration
    cfg := config.Default()
    cfg.Model = "openai"
    cfg.OpenAI.APIKey = os.Getenv("OPENAI_API_KEY")
    cfg.Prompt = "You are a customer service assistant. Be helpful and friendly."

    // Create chatbot
    chatbot, err := gochatbot.New(cfg)
    if err != nil {
        panic(err)
    }

    // Setup Gin
    r := gin.Default()
    r.Use(func(c *gin.Context) {
        c.Header("Access-Control-Allow-Origin", "*")
        c.Header("Access-Control-Allow-Methods", "GET, POST, OPTIONS")
        c.Header("Access-Control-Allow-Headers", "Content-Type")
        if c.Request.Method == "OPTIONS" {
            c.AbortWithStatus(204)
            return
        }
        c.Next()
    })

    // Setup chatbot routes
    adapter := adapters.NewGinAdapter(chatbot)
    adapter.SetupRoutes(r)

    // Serve web interface
    r.GET("/", func(c *gin.Context) {
        c.Header("Content-Type", "text/html")
        c.String(http.StatusOK, getWebInterface())
    })

    r.Run(":8080")
}

func getWebInterface() string {
    return `<!DOCTYPE html>
<html>
<head>
    <title>Customer Service Chatbot</title>
    <style>
        body { font-family: Arial; max-width: 600px; margin: 20px auto; }
        #chat { border: 1px solid #ddd; height: 400px; overflow-y: scroll; padding: 10px; }
        .message { margin: 10px 0; padding: 8px; border-radius: 5px; }
        .user { background: #007bff; color: white; text-align: right; }
        .bot { background: #f1f1f1; }
        #input { width: 80%; padding: 8px; }
        #send { padding: 8px 15px; }
    </style>
</head>
<body>
    <h1>Customer Service Chat</h1>
    <div id="chat"></div>
    <input type="text" id="input" placeholder="Ask me anything..." />
    <button id="send">Send</button>

    <script>
        const chat = document.getElementById('chat');
        const input = document.getElementById('input');
        const send = document.getElementById('send');

        function addMessage(text, isUser) {
            const div = document.createElement('div');
            div.className = 'message ' + (isUser ? 'user' : 'bot');
            div.textContent = text;
            chat.appendChild(div);
            chat.scrollTop = chat.scrollHeight;
        }

        function sendMessage() {
            const message = input.value.trim();
            if (!message) return;

            addMessage(message, true);
            input.value = '';

            fetch('/chat', {
                method: 'POST',
                headers: { 'Content-Type': 'application/json' },
                body: JSON.stringify({ message })
            })
            .then(r => r.json())
            .then(data => addMessage(data.reply, false))
            .catch(e => addMessage('Error: ' + e.message, false));
        }

        send.addEventListener('click', sendMessage);
        input.addEventListener('keypress', e => {
            if (e.key === 'Enter') sendMessage();
        });

        addMessage('Hello! How can I help you today?', false);
    </script>
</body>
</html>`
}
```

### Streaming Responses

Real-time streaming for better user experience:

```go
package main

import (
    "context"
    "fmt"
    "log"
    "time"

    "github.com/RumenDamyanov/go-chatbot"
    "github.com/RumenDamyanov/go-chatbot/config"
    "github.com/RumenDamyanov/go-chatbot/streaming"
)

func main() {
    cfg := config.Default()
    cfg.Model = "openai"
    cfg.OpenAI.APIKey = "your-api-key"

    chatbot, err := gochatbot.New(cfg)
    if err != nil {
        log.Fatal(err)
    }

    fmt.Print("🤖: ")

    ctx := context.Background()
    err = chatbot.AskStream(ctx, "Tell me an interesting story", func(chunk string) error {
        fmt.Print(chunk)
        time.Sleep(10 * time.Millisecond) // Simulate typing effect
        return nil
    })

    if err != nil {
        log.Fatal(err)
    }

    fmt.Println("\n✅ Story complete!")
}
```

### Conversation History

Persistent conversation with database storage:

```go
package main

import (
    "context"
    "fmt"
    "log"

    "github.com/RumenDamyanov/go-chatbot"
    "github.com/RumenDamyanov/go-chatbot/config"
    "github.com/RumenDamyanov/go-chatbot/database"
)

func main() {
    // Setup chatbot
    cfg := config.Default()
    cfg.Model = "openai"
    cfg.OpenAI.APIKey = "your-api-key"

    chatbot, err := gochatbot.New(cfg)
    if err != nil {
        log.Fatal(err)
    }

    // Setup database
    store, err := database.NewSQLConversationStore("sqlite", "./conversations.db")
    if err != nil {
        log.Fatal(err)
    }

    ctx := context.Background()

    // Create or get conversation
    userID := "user123"
    convID, err := store.CreateConversation(ctx, userID, "My Chat Session")
    if err != nil {
        log.Fatal(err)
    }

    // Simulate conversation
    messages := []string{
        "Hello! What's the weather like?",
        "Can you explain quantum computing?",
        "Thank you for the explanation!",
    }

    for _, userMsg := range messages {
        // Save user message
        err = store.SaveMessage(ctx, convID, "user", userMsg)
        if err != nil {
            log.Fatal(err)
        }

        fmt.Printf("👤 User: %s\n", userMsg)

        // Get bot response
        reply, err := chatbot.Ask(ctx, userMsg)
        if err != nil {
            log.Fatal(err)
        }

        // Save bot response
        err = store.SaveMessage(ctx, convID, "assistant", reply)
        if err != nil {
            log.Fatal(err)
        }

        fmt.Printf("🤖 Bot: %s\n\n", reply)
    }

    // Retrieve conversation history
    history, err := store.GetConversation(ctx, convID)
    if err != nil {
        log.Fatal(err)
    }

    fmt.Printf("💾 Saved %d messages in conversation %s\n", len(history.Messages), convID)
}
```

### Knowledge Base

Context-aware responses using embeddings:

```go
package main

import (
    "context"
    "fmt"
    "log"
    "os"

    "github.com/RumenDamyanov/go-chatbot"
    "github.com/RumenDamyanov/go-chatbot/config"
    "github.com/RumenDamyanov/go-chatbot/embeddings"
)

func main() {
    apiKey := os.Getenv("OPENAI_API_KEY")

    // Setup embeddings
    provider := embeddings.NewOpenAIEmbeddingProvider(apiKey, "text-embedding-3-small")
    vectorStore := embeddings.NewInMemoryVectorStore()

    // Setup chatbot
    cfg := config.Default()
    cfg.Model = "openai"
    cfg.OpenAI.APIKey = apiKey

    chatbot, err := gochatbot.New(cfg)
    if err != nil {
        log.Fatal(err)
    }

    ctx := context.Background()

    // Add knowledge to the store
    knowledge := []struct {
        id   string
        text string
    }{
        {"go-intro", "Go is a programming language developed by Google in 2009. It's known for simplicity, performance, and excellent concurrency support."},
        {"go-features", "Go features include garbage collection, goroutines for concurrency, channels for communication, and a simple syntax."},
        {"go-usage", "Go is used for web servers, cloud services, DevOps tools, and distributed systems. Companies like Google, Uber, and Dropbox use Go."},
        {"chatbot-lib", "go-chatbot is a Go library for building AI-powered chatbots with support for multiple AI providers like OpenAI, Anthropic, and others."},
    }

    fmt.Println("📚 Building knowledge base...")
    for _, k := range knowledge {
        err := vectorStore.Add(ctx, provider, k.id, k.text)
        if err != nil {
            log.Fatal(err)
        }
    }

    // Function to answer with context
    askWithContext := func(question string) {
        fmt.Printf("\n❓ Question: %s\n", question)

        // Search for relevant context
        results, err := vectorStore.Search(ctx, provider, question, 2)
        if err != nil {
            log.Fatal(err)
        }

        // Build context-enhanced prompt
        contextText := ""
        for _, result := range results {
            contextText += result.Text + "\n"
        }

        enhancedPrompt := fmt.Sprintf(`Use the following context to answer the question:

Context:
%s

Question: %s

Answer based on the context provided:`, contextText, question)

        // Get response
        reply, err := chatbot.Ask(ctx, enhancedPrompt)
        if err != nil {
            log.Fatal(err)
        }

        fmt.Printf("🤖 Answer: %s\n", reply)
        fmt.Printf("📖 Context used: %d relevant documents\n", len(results))
    }

    // Test questions
    askWithContext("What is Go programming language?")
    askWithContext("Who uses Go in production?")
    askWithContext("What is go-chatbot?")
}
```

## Industry Use Cases

### Customer Support Chatbot

```go
package main

import (
    "github.com/gin-gonic/gin"
    "github.com/RumenDamyanov/go-chatbot"
    "github.com/RumenDamyanov/go-chatbot/adapters"
    "github.com/RumenDamyanov/go-chatbot/config"
)

func customerSupportBot() {
    cfg := &config.Config{
        Model: "openai",
        OpenAI: config.OpenAIConfig{
            APIKey: "your-api-key",
            Model:  "gpt-4o-mini", // Cost-effective for support
        },
        Prompt: `You are a helpful customer support representative for TechCorp.

Guidelines:
- Be polite, professional, and empathetic
- Ask clarifying questions when needed
- Provide step-by-step solutions
- If you can't solve an issue, offer to escalate to a human agent
- Always end with asking if there's anything else you can help with

Company info:
- TechCorp provides cloud hosting services
- Support hours: 24/7 for technical issues, 9 AM - 6 PM for billing
- Common issues: server downtime, billing questions, account access`,

        MaxTokens: 500,
        Temperature: 0.7,
    }

    chatbot, _ := gochatbot.New(cfg)

    r := gin.Default()
    adapter := adapters.NewGinAdapter(chatbot)
    adapter.SetupRoutesWithPrefix(r, "/support")

    r.Run(":8080")
}
```

### Educational Tutor

```go
func educationalTutor() {
    cfg := &config.Config{
        Model: "anthropic", // Good for educational content
        Anthropic: config.AnthropicConfig{
            APIKey: "your-key",
            Model:  "claude-3-sonnet-20240229",
        },
        Prompt: `You are an educational tutor specializing in programming and computer science.

Teaching approach:
- Explain concepts clearly and simply
- Use examples and analogies
- Encourage questions and curiosity
- Break down complex topics into smaller parts
- Provide practice exercises when appropriate
- Be patient and supportive

Subjects you can help with:
- Programming languages (Python, Go, JavaScript, etc.)
- Computer science fundamentals
- Algorithms and data structures
- Software engineering principles`,

        MaxTokens: 1000,
        Temperature: 0.6,
    }

    chatbot, _ := gochatbot.New(cfg)

    // Add conversation context for personalized learning
    setupPersonalizedLearning(chatbot)
}
```

### Code Assistant

```go
func codeAssistant() {
    cfg := &config.Config{
        Model: "openai",
        OpenAI: config.OpenAIConfig{
            APIKey: "your-key",
            Model:  "gpt-4o", // Best for complex code tasks
        },
        Prompt: `You are an expert programming assistant specializing in Go development.

Capabilities:
- Write clean, efficient, and well-documented code
- Debug and fix code issues
- Explain code functionality
- Suggest best practices and optimizations
- Help with Go-specific concepts (goroutines, channels, etc.)
- Provide code reviews and improvements

Code style:
- Follow Go conventions and idioms
- Include proper error handling
- Add helpful comments
- Suggest tests when appropriate`,

        MaxTokens: 2000,
        Temperature: 0.3, // Lower temperature for more consistent code
    }

    chatbot, _ := gochatbot.New(cfg)

    // Add code-specific features
    setupCodeFeatures(chatbot)
}
```

### Healthcare Assistant

```go
func healthcareAssistant() {
    cfg := &config.Config{
        Model: "anthropic", // Claude is good for safety-critical applications
        Anthropic: config.AnthropicConfig{
            APIKey: "your-key",
            Model:  "claude-3-opus-20240229", // Highest quality for healthcare
        },
        Prompt: `You are a healthcare information assistant.

IMPORTANT DISCLAIMERS:
- You provide general health information only
- You are NOT a substitute for professional medical advice
- Always recommend consulting healthcare professionals for medical concerns
- In emergencies, advise calling emergency services immediately

Your role:
- Provide general health education
- Explain medical terms and procedures
- Share wellness tips and preventive care information
- Help users understand when to seek medical attention
- Maintain strict confidentiality and professionalism

Always include appropriate disclaimers in your responses.`,

        MaxTokens: 800,
        Temperature: 0.5,

        // Enhanced safety for healthcare
        MessageFiltering: config.MessageFilteringConfig{
            Instructions: []string{
                "Always include medical disclaimers",
                "Never provide specific medical diagnoses",
                "Encourage professional medical consultation",
                "Be extra careful with medical advice",
            },
        },
    }

    chatbot, _ := gochatbot.New(cfg)

    // Add healthcare-specific safety measures
    setupHealthcareSafety(chatbot)
}
```

### E-commerce Assistant

```go
func ecommerceAssistant() {
    cfg := &config.Config{
        Model: "openai",
        OpenAI: config.OpenAIConfig{
            APIKey: "your-key",
            Model:  "gpt-4o-mini", // Fast responses for shopping
        },
        Prompt: `You are a friendly shopping assistant for ShopMart online store.

Your expertise:
- Product recommendations based on customer needs
- Comparing features and specifications
- Helping with size, compatibility, and usage questions
- Explaining return policies and shipping information
- Processing order status inquiries
- Handling customer complaints professionally

Store policies:
- 30-day return policy on most items
- Free shipping on orders over $50
- 24/7 customer support
- Price matching on identical items

Always aim to be helpful while encouraging sales appropriately.`,

        MaxTokens: 600,
        Temperature: 0.8, // More personable for customer service
    }

    chatbot, _ := gochatbot.New(cfg)

    // Integrate with product database and order system
    setupEcommerceIntegration(chatbot)
}
```

## Advanced Integration Examples

### Multi-Model Chatbot

Use different models for different types of questions:

```go
package main

import (
    "context"
    "fmt"
    "strings"

    "github.com/RumenDamyanov/go-chatbot"
    "github.com/RumenDamyanov/go-chatbot/config"
)

type MultiModelChatbot struct {
    general   *gochatbot.Chatbot // GPT-4o for general questions
    analysis  *gochatbot.Chatbot // Claude for deep analysis
    code      *gochatbot.Chatbot // Specialized for code
    local     *gochatbot.Chatbot // Local model for privacy
}

func NewMultiModelChatbot() *MultiModelChatbot {
    return &MultiModelChatbot{
        general:  createGeneralBot(),
        analysis: createAnalysisBot(),
        code:     createCodeBot(),
        local:    createLocalBot(),
    }
}

func (m *MultiModelChatbot) Ask(ctx context.Context, message string) (string, error) {
    message = strings.ToLower(message)

    // Route to appropriate model based on content
    switch {
    case strings.Contains(message, "code") || strings.Contains(message, "programming"):
        return m.code.Ask(ctx, message)
    case strings.Contains(message, "analyze") || strings.Contains(message, "research"):
        return m.analysis.Ask(ctx, message)
    case strings.Contains(message, "private") || strings.Contains(message, "confidential"):
        return m.local.Ask(ctx, message)
    default:
        return m.general.Ask(ctx, message)
    }
}

func createGeneralBot() *gochatbot.Chatbot {
    cfg := &config.Config{
        Model: "openai",
        OpenAI: config.OpenAIConfig{
            APIKey: "your-key",
            Model:  "gpt-4o",
        },
    }
    bot, _ := gochatbot.New(cfg)
    return bot
}

// ... implement other create functions
```

### Real-time Collaboration

WebSocket-based real-time chat:

```go
package main

import (
    "context"
    "log"
    "net/http"

    "github.com/gorilla/websocket"
    "github.com/RumenDamyanov/go-chatbot"
    "github.com/RumenDamyanov/go-chatbot/config"
)

var upgrader = websocket.Upgrader{
    CheckOrigin: func(r *http.Request) bool {
        return true // Allow all origins in development
    },
}

type Client struct {
    conn   *websocket.Conn
    chatbot *gochatbot.Chatbot
    send   chan []byte
}

func (c *Client) handleWebSocket() {
    defer c.conn.Close()

    for {
        var msg struct {
            Message string `json:"message"`
            Type    string `json:"type"`
        }

        err := c.conn.ReadJSON(&msg)
        if err != nil {
            log.Printf("WebSocket read error: %v", err)
            break
        }

        switch msg.Type {
        case "chat":
            reply, err := c.chatbot.Ask(context.Background(), msg.Message)
            if err != nil {
                c.conn.WriteJSON(map[string]string{
                    "type":  "error",
                    "error": err.Error(),
                })
                continue
            }

            c.conn.WriteJSON(map[string]string{
                "type":  "reply",
                "reply": reply,
            })

        case "stream":
            c.conn.WriteJSON(map[string]string{
                "type": "stream_start",
            })

            err := c.chatbot.AskStream(context.Background(), msg.Message, func(chunk string) error {
                return c.conn.WriteJSON(map[string]string{
                    "type":  "stream_chunk",
                    "chunk": chunk,
                })
            })

            if err != nil {
                c.conn.WriteJSON(map[string]string{
                    "type":  "error",
                    "error": err.Error(),
                })
            } else {
                c.conn.WriteJSON(map[string]string{
                    "type": "stream_end",
                })
            }
        }
    }
}

func websocketHandler(w http.ResponseWriter, r *http.Request) {
    conn, err := upgrader.Upgrade(w, r, nil)
    if err != nil {
        log.Printf("WebSocket upgrade error: %v", err)
        return
    }

    cfg := config.Default()
    cfg.Model = "openai"
    cfg.OpenAI.APIKey = "your-key"

    chatbot, err := gochatbot.New(cfg)
    if err != nil {
        log.Printf("Chatbot creation error: %v", err)
        conn.Close()
        return
    }

    client := &Client{
        conn:    conn,
        chatbot: chatbot,
        send:    make(chan []byte, 256),
    }

    client.handleWebSocket()
}

func main() {
    http.HandleFunc("/ws", websocketHandler)
    http.Handle("/", http.FileServer(http.Dir("./static/")))

    log.Println("Server starting on :8080")
    log.Fatal(http.ListenAndServe(":8080", nil))
}
```

### Microservices Integration

Chatbot as a microservice:

```go
package main

import (
    "context"
    "encoding/json"
    "log"
    "net/http"
    "time"

    "github.com/RumenDamyanov/go-chatbot"
    "github.com/RumenDamyanov/go-chatbot/config"
)

type ChatService struct {
    chatbot *gochatbot.Chatbot
}

type ChatRequest struct {
    Message        string            `json:"message"`
    UserID         string            `json:"user_id"`
    ConversationID string            `json:"conversation_id"`
    Context        map[string]string `json:"context"`
    Options        RequestOptions    `json:"options"`
}

type RequestOptions struct {
    Model       string  `json:"model"`
    MaxTokens   int     `json:"max_tokens"`
    Temperature float64 `json:"temperature"`
    Stream      bool    `json:"stream"`
}

type ChatResponse struct {
    Reply          string            `json:"reply"`
    ConversationID string            `json:"conversation_id"`
    Metadata       map[string]string `json:"metadata"`
    ProcessingTime time.Duration     `json:"processing_time"`
}

func (cs *ChatService) handleChat(w http.ResponseWriter, r *http.Request) {
    start := time.Now()

    var req ChatRequest
    if err := json.NewDecoder(r.Body).Decode(&req); err != nil {
        http.Error(w, "Invalid request", http.StatusBadRequest)
        return
    }

    ctx, cancel := context.WithTimeout(r.Context(), 30*time.Second)
    defer cancel()

    // Apply dynamic configuration
    if req.Options.Model != "" {
        // Create new chatbot with different model if requested
        cfg := config.Default()
        cfg.Model = req.Options.Model
        if req.Options.MaxTokens > 0 {
            cfg.MaxTokens = req.Options.MaxTokens
        }
        if req.Options.Temperature > 0 {
            cfg.Temperature = req.Options.Temperature
        }

        chatbot, err := gochatbot.New(cfg)
        if err != nil {
            http.Error(w, "Model configuration error", http.StatusInternalServerError)
            return
        }
        cs.chatbot = chatbot
    }

    // Enhance message with context
    enhancedMessage := req.Message
    if len(req.Context) > 0 {
        contextStr := ""
        for k, v := range req.Context {
            contextStr += fmt.Sprintf("%s: %s\n", k, v)
        }
        enhancedMessage = fmt.Sprintf("Context:\n%s\n\nUser message: %s", contextStr, req.Message)
    }

    // Get response
    reply, err := cs.chatbot.Ask(ctx, enhancedMessage)
    if err != nil {
        http.Error(w, err.Error(), http.StatusInternalServerError)
        return
    }

    // Build response
    response := ChatResponse{
        Reply:          reply,
        ConversationID: req.ConversationID,
        Metadata: map[string]string{
            "user_id":    req.UserID,
            "model_used": req.Options.Model,
            "timestamp":  time.Now().Format(time.RFC3339),
        },
        ProcessingTime: time.Since(start),
    }

    w.Header().Set("Content-Type", "application/json")
    json.NewEncoder(w).Encode(response)
}

func main() {
    cfg := config.Default()
    cfg.Model = "openai"
    cfg.OpenAI.APIKey = "your-key"

    chatbot, err := gochatbot.New(cfg)
    if err != nil {
        log.Fatal(err)
    }

    service := &ChatService{chatbot: chatbot}

    http.HandleFunc("/chat", service.handleChat)
    http.HandleFunc("/health", func(w http.ResponseWriter, r *http.Request) {
        w.Header().Set("Content-Type", "application/json")
        json.NewEncoder(w).Encode(map[string]string{
            "status":  "healthy",
            "service": "chatbot-service",
            "version": "1.0.0",
        })
    })

    log.Println("Chatbot microservice running on :8080")
    log.Fatal(http.ListenAndServe(":8080", nil))
}
```

## Testing Examples

### Unit Testing

```go
package main

import (
    "context"
    "testing"

    "github.com/stretchr/testify/assert"
    "github.com/RumenDamyanov/go-chatbot"
    "github.com/RumenDamyanov/go-chatbot/config"
)

func TestChatbot(t *testing.T) {
    cfg := config.Default()
    cfg.Model = "free" // Use free model for testing

    chatbot, err := gochatbot.New(cfg)
    assert.NoError(t, err)
    assert.NotNil(t, chatbot)

    ctx := context.Background()

    // Test basic functionality
    reply, err := chatbot.Ask(ctx, "Hello")
    assert.NoError(t, err)
    assert.NotEmpty(t, reply)

    // Test different inputs
    testCases := []struct {
        input    string
        contains string
    }{
        {"Hello", "Hi"},
        {"How are you?", "well"},
        {"Thank you", "welcome"},
    }

    for _, tc := range testCases {
        reply, err := chatbot.Ask(ctx, tc.input)
        assert.NoError(t, err)
        assert.Contains(t, strings.ToLower(reply), tc.contains)
    }
}
```

### Integration Testing

```go
func TestWebInterface(t *testing.T) {
    // Create test server
    cfg := config.Default()
    cfg.Model = "free"

    chatbot, err := gochatbot.New(cfg)
    require.NoError(t, err)

    r := gin.New()
    adapter := adapters.NewGinAdapter(chatbot)
    adapter.SetupRoutes(r)

    // Test chat endpoint
    w := httptest.NewRecorder()
    req, _ := http.NewRequest("POST", "/chat",
        strings.NewReader(`{"message":"Hello"}`))
    req.Header.Set("Content-Type", "application/json")

    r.ServeHTTP(w, req)

    assert.Equal(t, 200, w.Code)

    var response map[string]string
    err = json.Unmarshal(w.Body.Bytes(), &response)
    assert.NoError(t, err)
    assert.Contains(t, response, "reply")
    assert.NotEmpty(t, response["reply"])
}
```

## Best Practices Demonstrated

### Error Handling

```go
func robustChatbot() {
    cfg := config.Default()
    chatbot, err := gochatbot.New(cfg)
    if err != nil {
        log.Fatalf("Failed to create chatbot: %v", err)
    }

    ctx, cancel := context.WithTimeout(context.Background(), 30*time.Second)
    defer cancel()

    reply, err := chatbot.Ask(ctx, "Hello")
    switch {
    case err == context.DeadlineExceeded:
        log.Println("Request timed out")
    case err != nil:
        log.Printf("Chat error: %v", err)
    default:
        fmt.Printf("Reply: %s\n", reply)
    }
}
```

### Rate Limiting

```go
import "golang.org/x/time/rate"

type RateLimitedChatbot struct {
    chatbot *gochatbot.Chatbot
    limiter *rate.Limiter
}

func (r *RateLimitedChatbot) Ask(ctx context.Context, message string) (string, error) {
    if !r.limiter.Allow() {
        return "", fmt.Errorf("rate limit exceeded")
    }
    return r.chatbot.Ask(ctx, message)
}
```

### Caching

```go
import "time"

type CachedChatbot struct {
    chatbot *gochatbot.Chatbot
    cache   map[string]cacheEntry
}

type cacheEntry struct {
    reply   string
    expires time.Time
}

func (c *CachedChatbot) Ask(ctx context.Context, message string) (string, error) {
    // Check cache first
    if entry, exists := c.cache[message]; exists && time.Now().Before(entry.expires) {
        return entry.reply, nil
    }

    // Get fresh response
    reply, err := c.chatbot.Ask(ctx, message)
    if err != nil {
        return "", err
    }

    // Cache the response
    c.cache[message] = cacheEntry{
        reply:   reply,
        expires: time.Now().Add(5 * time.Minute),
    }

    return reply, nil
}
```

## Next Steps

- **[Best Practices](Best-Practices)** - Production deployment guidelines
- **[Configuration](Configuration)** - Detailed configuration options
- **[AI Models](AI-Models)** - Learn about different AI providers
- **[Troubleshooting](Troubleshooting)** - Solve common issues

---

> 💡 **Pro Tip**: Start with the simple examples and gradually add advanced features like streaming, persistence, and knowledge bases as your needs grow!

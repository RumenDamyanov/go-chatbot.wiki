# Quick Start Guide

Get up and running with go-chatbot in just a few minutes! This guide will help you create your first AI-powered chatbot.

## 🚀 5-Minute Setup

### Step 1: Install go-chatbot

```bash
# Create a new Go project
mkdir my-chatbot && cd my-chatbot
go mod init my-chatbot

# Install go-chatbot
go get github.com/RumenDamyanov/go-chatbot
```

### Step 2: Get an API Key

Choose your AI provider and get an API key:

- **OpenAI**: [Get API Key](https://platform.openai.com/api-keys)
- **Anthropic**: [Get API Key](https://console.anthropic.com/)
- **Google Gemini**: [Get API Key](https://ai.google.dev/)

### Step 3: Create Your First Chatbot

Create `main.go`:

```go
package main

import (
    "context"
    "fmt"
    "log"

    "github.com/RumenDamyanov/go-chatbot"
    "github.com/RumenDamyanov/go-chatbot/config"
    "github.com/RumenDamyanov/go-chatbot/models"
)

func main() {
    // Configure the chatbot
    cfg := config.Default()
    cfg.Model = "openai"
    cfg.OpenAI.APIKey = "your-openai-api-key" // Replace with your key

    // Create the model
    model, err := models.NewFromConfig(cfg)
    if err != nil {
        log.Fatal("Failed to create model:", err)
    }

    // Create the chatbot
    chatbot := gochatbot.New(cfg, gochatbot.WithModel(model))

    // Start chatting!
    ctx := context.Background()
    reply, err := chatbot.Ask(ctx, "Hello! What can you help me with?")
    if err != nil {
        log.Fatal("Failed to get reply:", err)
    }

    fmt.Println("🤖 Chatbot:", reply)
}
```

### Step 4: Run Your Chatbot

```bash
# Replace with your actual API key
export OPENAI_API_KEY="your-api-key-here"

# Run the chatbot
go run main.go
```

You should see a response from your chatbot! 🎉

## Web Server Example

Let's create a web-based chatbot with Gin:

### Step 1: Install Gin

```bash
go get github.com/gin-gonic/gin
```

### Step 2: Create Web Server

Create `server.go`:

```go
package main

import (
    "net/http"
    "os"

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
    cfg.OpenAI.APIKey = os.Getenv("OPENAI_API_KEY")

    // Create model and chatbot
    model, err := models.NewFromConfig(cfg)
    if err != nil {
        panic(err)
    }
    chatbot := gochatbot.New(cfg, gochatbot.WithModel(model))

    // Create Gin router
    r := gin.Default()

    // Add CORS middleware
    r.Use(func(c *gin.Context) {
        c.Header("Access-Control-Allow-Origin", "*")
        c.Header("Access-Control-Allow-Methods", "POST, OPTIONS")
        c.Header("Access-Control-Allow-Headers", "Content-Type")

        if c.Request.Method == "OPTIONS" {
            c.AbortWithStatus(204)
            return
        }

        c.Next()
    })

    // Create adapter and setup routes
    adapter := adapters.NewGinAdapter(chatbot)
    adapter.SetupRoutes(r)

    // Add a simple HTML page
    r.GET("/", func(c *gin.Context) {
        c.Header("Content-Type", "text/html")
        c.String(http.StatusOK, `
<!DOCTYPE html>
<html>
<head>
    <title>My Chatbot</title>
    <style>
        body { font-family: Arial, sans-serif; max-width: 600px; margin: 50px auto; padding: 20px; }
        #messages { border: 1px solid #ddd; height: 400px; overflow-y: scroll; padding: 10px; margin-bottom: 10px; }
        #input { width: 80%%; padding: 10px; }
        #send { padding: 10px 20px; }
        .message { margin: 10px 0; padding: 10px; border-radius: 5px; }
        .user { background: #e3f2fd; text-align: right; }
        .bot { background: #f5f5f5; }
    </style>
</head>
<body>
    <h1>🤖 My Go Chatbot</h1>
    <div id="messages"></div>
    <input type="text" id="input" placeholder="Type your message..." />
    <button id="send">Send</button>

    <script>
        const messages = document.getElementById('messages');
        const input = document.getElementById('input');
        const sendBtn = document.getElementById('send');

        function addMessage(content, isUser) {
            const div = document.createElement('div');
            div.className = 'message ' + (isUser ? 'user' : 'bot');
            div.textContent = (isUser ? 'You: ' : '🤖: ') + content;
            messages.appendChild(div);
            messages.scrollTop = messages.scrollHeight;
        }

        function sendMessage() {
            const message = input.value.trim();
            if (!message) return;

            addMessage(message, true);
            input.value = '';

            fetch('/chat', {
                method: 'POST',
                headers: { 'Content-Type': 'application/json' },
                body: JSON.stringify({ message: message })
            })
            .then(response => response.json())
            .then(data => {
                addMessage(data.reply, false);
            })
            .catch(error => {
                addMessage('Error: ' + error.message, false);
            });
        }

        sendBtn.addEventListener('click', sendMessage);
        input.addEventListener('keypress', function(e) {
            if (e.key === 'Enter') sendMessage();
        });

        // Welcome message
        addMessage('Hello! I\'m your AI assistant. How can I help you today?', false);
    </script>
</body>
</html>`)
    })

    // Start server
    port := os.Getenv("PORT")
    if port == "" {
        port = "8080"
    }

    r.Run(":" + port)
}
```

### Step 3: Run the Web Server

```bash
export OPENAI_API_KEY="your-api-key-here"
go run server.go
```

Visit `http://localhost:8080` in your browser to see your web chatbot! 🌐

## Advanced Features Quick Setup

### Streaming Responses

Add real-time streaming to your chatbot:

```go
package main

import (
    "context"
    "fmt"
    "log"

    "github.com/RumenDamyanov/go-chatbot"
    "github.com/RumenDamyanov/go-chatbot/config"
    "github.com/RumenDamyanov/go-chatbot/models"
    "github.com/RumenDamyanov/go-chatbot/streaming"
)

func main() {
    cfg := config.Default()
    cfg.Model = "openai"
    cfg.OpenAI.APIKey = "your-api-key"

    model, err := models.NewFromConfig(cfg)
    if err != nil {
        log.Fatal(err)
    }

    chatbot := gochatbot.New(cfg, gochatbot.WithModel(model))

    // Create stream handler
    streamHandler := streaming.NewStreamHandler()

    // Stream responses
    ctx := context.Background()
    err = chatbot.AskStream(ctx, "Tell me a story", func(chunk string) error {
        fmt.Print(chunk) // Print each chunk as it arrives
        return nil
    })

    if err != nil {
        log.Fatal("Streaming error:", err)
    }
}
```

### Database Persistence

Add conversation history:

```go
package main

import (
    "context"
    "fmt"
    "log"

    "github.com/RumenDamyanov/go-chatbot"
    "github.com/RumenDamyanov/go-chatbot/config"
    "github.com/RumenDamyanov/go-chatbot/database"
    "github.com/RumenDamyanov/go-chatbot/models"
)

func main() {
    cfg := config.Default()
    cfg.Model = "openai"
    cfg.OpenAI.APIKey = "your-api-key"

    model, err := models.NewFromConfig(cfg)
    if err != nil {
        log.Fatal(err)
    }

    chatbot := gochatbot.New(cfg, gochatbot.WithModel(model))

    // Create database store
    store, err := database.NewSQLConversationStore("sqlite", "./chat.db")
    if err != nil {
        log.Fatal("Database error:", err)
    }

    ctx := context.Background()

    // Create a conversation
    convID, err := store.CreateConversation(ctx, "user123", "My Chat")
    if err != nil {
        log.Fatal(err)
    }

    // Save user message
    err = store.SaveMessage(ctx, convID, "user", "Hello!")
    if err != nil {
        log.Fatal(err)
    }

    // Get AI response
    reply, err := chatbot.Ask(ctx, "Hello!")
    if err != nil {
        log.Fatal(err)
    }

    // Save AI response
    err = store.SaveMessage(ctx, convID, "assistant", reply)
    if err != nil {
        log.Fatal(err)
    }

    fmt.Printf("💾 Conversation saved with ID: %s\n", convID)
    fmt.Printf("🤖 Reply: %s\n", reply)
}
```

### Vector Embeddings

Add knowledge base search:

```go
package main

import (
    "context"
    "fmt"
    "log"
    "os"

    "github.com/RumenDamyanov/go-chatbot/embeddings"
)

func main() {
    apiKey := os.Getenv("OPENAI_API_KEY")

    // Create embedding provider
    provider := embeddings.NewOpenAIEmbeddingProvider(apiKey, "text-embedding-3-small")

    // Create vector store
    vectorStore := embeddings.NewInMemoryVectorStore()

    ctx := context.Background()

    // Add knowledge to the store
    knowledge := []struct {
        id   string
        text string
    }{
        {"doc1", "Go is a programming language developed by Google."},
        {"doc2", "Go-chatbot is a framework for building AI chatbots in Go."},
        {"doc3", "Vector embeddings help with semantic search."},
    }

    for _, k := range knowledge {
        err := vectorStore.Add(ctx, provider, k.id, k.text)
        if err != nil {
            log.Fatal(err)
        }
    }

    // Search for relevant information
    results, err := vectorStore.Search(ctx, provider, "What is Go?", 2)
    if err != nil {
        log.Fatal(err)
    }

    fmt.Println("🔍 Search results:")
    for _, result := range results {
        fmt.Printf("- %s (score: %.3f)\n", result.Text, result.Score)
    }
}
```

## Run the Complete Demo

Try the advanced demo that combines all features:

```bash
# Clone the repository (optional)
git clone https://github.com/RumenDamyanov/go-chatbot.git
cd go-chatbot

# Set your API key
export OPENAI_API_KEY="your-api-key"

# Run the advanced demo
go run examples/advanced_demo.go

# Visit http://localhost:8080
```

The demo includes:
- ✅ Web interface
- ✅ Real-time streaming
- ✅ Conversation persistence
- ✅ Knowledge base integration
- ✅ Multiple AI providers

## Next Steps

Now that you have a working chatbot, explore these guides:

1. **[Configuration](Configuration)** - Customize your chatbot's behavior
2. **[Framework Integration](Framework-Integration)** - Integrate with your web framework
3. **[AI Models](AI-Models)** - Try different AI providers
4. **[Examples](Examples)** - See real-world implementations
5. **[Best Practices](Best-Practices)** - Production deployment tips

## Common Issues

### API Key Issues
```bash
# Make sure your API key is set correctly
echo $OPENAI_API_KEY

# Or set it in your code
cfg.OpenAI.APIKey = "sk-your-actual-key-here"
```

### Import Issues
```bash
# Clean and reinstall modules
go clean -modcache
go mod tidy
go mod download
```

### Port Issues
```bash
# Use a different port
export PORT=8081
# Or in code:
r.Run(":8081")
```

## Help & Support

- 📖 [Full Documentation](/)
- 🐛 [Report Issues](https://github.com/RumenDamyanov/go-chatbot/issues)
- 💬 [Discussions](https://github.com/RumenDamyanov/go-chatbot/discussions)
- ❓ [FAQ](FAQ)

---

🎉 **Congratulations!** You now have a working AI chatbot. Happy coding!

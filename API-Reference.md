# API Reference

Complete API documentation for the go-chatbot package.

## 📦 Package Overview

The `gochatbot` package provides a framework-agnostic Go library for integrating AI-powered chat functionality into web applications.

**Import Path**: `github.com/RumenDamyanov/go-chatbot`

## 🏗️ Core Types

### Chatbot

The main chatbot instance that handles AI interactions.

```go
type Chatbot struct {
    // Private fields - access via methods
}
```

#### Constructor

```go
func New(cfg *config.Config, opts ...Option) (*Chatbot, error)
```

Creates a new chatbot instance with the specified configuration and options.

**Parameters:**
- `cfg`: Configuration for the chatbot
- `opts`: Optional configuration functions

**Returns:**
- `*Chatbot`: The chatbot instance
- `error`: Any initialization error

**Example:**
```go
cfg := config.Default()
cfg.Model = "openai"
cfg.OpenAI.APIKey = "your-api-key"

chatbot, err := gochatbot.New(cfg)
if err != nil {
    log.Fatal(err)
}
```

#### Methods

##### Ask

```go
func (c *Chatbot) Ask(ctx context.Context, message string) (string, error)
```

Sends a message to the AI model and returns the response.

**Parameters:**
- `ctx`: Context for cancellation and timeouts
- `message`: The user's message

**Returns:**
- `string`: The AI's response
- `error`: Any processing error

##### AskStream

```go
func (c *Chatbot) AskStream(ctx context.Context, w http.ResponseWriter, message string) error
```

Streams the AI response using Server-Sent Events (SSE).

**Parameters:**
- `ctx`: Context for cancellation and timeouts
- `w`: HTTP response writer for streaming
- `message`: The user's message

**Returns:**
- `error`: Any streaming error

##### GetConfig

```go
func (c *Chatbot) GetConfig() *config.Config
```

Returns the current configuration.

##### GetModel

```go
func (c *Chatbot) GetModel() models.Model
```

Returns the current AI model.

##### Health

```go
func (c *Chatbot) Health(ctx context.Context) error
```

Checks the health of the underlying AI model.

### Option

Configuration function type for customizing the chatbot.

```go
type Option func(*Chatbot)
```

#### Available Options

##### WithModel

```go
func WithModel(model models.Model) Option
```

Sets a custom AI model for the chatbot.

##### WithTimeout

```go
func WithTimeout(timeout time.Duration) Option
```

Sets a custom timeout for AI requests.

##### WithFilter

```go
func WithFilter(filter *middleware.ChatMessageFilter) Option
```

Sets a custom message filter.

##### WithRateLimit

```go
func WithRateLimit(limiter *middleware.RateLimiter) Option
```

Sets a custom rate limiter.

## 🤖 Models Package

The `models` package provides AI model implementations.

**Import Path**: `github.com/RumenDamyanov/go-chatbot/models`

### Model Interface

```go
type Model interface {
    Ask(ctx context.Context, message string, context map[string]interface{}) (string, error)
    Name() string
    Provider() string
}
```

### HealthChecker Interface

```go
type HealthChecker interface {
    Health(ctx context.Context) error
}
```

### StreamingModel Interface

```go
type StreamingModel interface {
    AskStream(ctx context.Context, message string, context map[string]interface{}) (<-chan string, error)
}
```

### Model Constructors

#### OpenAI

```go
func NewOpenAIModel(cfg config.OpenAIConfig) (*OpenAIModel, error)
```

Creates a new OpenAI model instance.

#### Anthropic

```go
func NewAnthropicModel(cfg config.AnthropicConfig) (*AnthropicModel, error)
```

Creates a new Anthropic Claude model instance.

#### Google Gemini

```go
func NewGeminiModel(cfg config.GeminiConfig) (*GeminiModel, error)
```

Creates a new Google Gemini model instance.

#### xAI

```go
func NewXAIModel(cfg config.XAIConfig) (*XAIModel, error)
```

Creates a new xAI Grok model instance.

#### Meta

```go
func NewMetaModel(cfg config.MetaConfig) (*MetaModel, error)
```

Creates a new Meta LLaMA model instance.

#### Ollama

```go
func NewOllamaModel(cfg config.OllamaConfig) (*OllamaModel, error)
```

Creates a new Ollama local model instance.

#### Free Model

```go
func NewFreeModel() *FreeModel
```

Creates a free mock model for testing (no API key required).

### Factory Function

```go
func NewFromConfig(cfg *config.Config) (Model, error)
```

Creates a model based on the configuration.

## ⚙️ Configuration Package

The `config` package provides configuration management.

**Import Path**: `github.com/RumenDamyanov/go-chatbot/config`

### Config

```go
type Config struct {
    Model       string        `json:"model"`
    Timeout     time.Duration `json:"timeout"`
    MaxTokens   int          `json:"max_tokens"`
    Temperature float32      `json:"temperature"`

    // Provider-specific configs
    OpenAI    OpenAIConfig    `json:"openai"`
    Anthropic AnthropicConfig `json:"anthropic"`
    Gemini    GeminiConfig    `json:"gemini"`
    XAI       XAIConfig       `json:"xai"`
    Meta      MetaConfig      `json:"meta"`
    Ollama    OllamaConfig    `json:"ollama"`

    // Security
    MessageFiltering MessageFilteringConfig `json:"message_filtering"`
    RateLimit       RateLimitConfig        `json:"rate_limit"`
}
```

### Provider Configurations

#### OpenAIConfig

```go
type OpenAIConfig struct {
    APIKey      string `json:"api_key"`
    Model       string `json:"model"`
    BaseURL     string `json:"base_url"`
    OrgID       string `json:"org_id"`
    MaxTokens   int    `json:"max_tokens"`
    Temperature float32 `json:"temperature"`
}
```

#### AnthropicConfig

```go
type AnthropicConfig struct {
    APIKey      string `json:"api_key"`
    Model       string `json:"model"`
    BaseURL     string `json:"base_url"`
    MaxTokens   int    `json:"max_tokens"`
    Temperature float32 `json:"temperature"`
}
```

#### GeminiConfig

```go
type GeminiConfig struct {
    APIKey      string `json:"api_key"`
    Model       string `json:"model"`
    BaseURL     string `json:"base_url"`
    MaxTokens   int    `json:"max_tokens"`
    Temperature float32 `json:"temperature"`
}
```

#### XAIConfig

```go
type XAIConfig struct {
    APIKey      string `json:"api_key"`
    Model       string `json:"model"`
    BaseURL     string `json:"base_url"`
    MaxTokens   int    `json:"max_tokens"`
    Temperature float32 `json:"temperature"`
}
```

#### MetaConfig

```go
type MetaConfig struct {
    APIKey      string `json:"api_key"`
    Model       string `json:"model"`
    BaseURL     string `json:"base_url"`
    MaxTokens   int    `json:"max_tokens"`
    Temperature float32 `json:"temperature"`
}
```

#### OllamaConfig

```go
type OllamaConfig struct {
    BaseURL     string            `json:"base_url"`
    Model       string            `json:"model"`
    Options     map[string]interface{} `json:"options"`
    Stream      bool              `json:"stream"`
    KeepAlive   string           `json:"keep_alive"`
}
```

### Configuration Functions

#### Default

```go
func Default() *Config
```

Returns a default configuration.

#### LoadFromEnv

```go
func LoadFromEnv() (*Config, error)
```

Loads configuration from environment variables.

#### LoadFromFile

```go
func LoadFromFile(filename string) (*Config, error)
```

Loads configuration from a JSON file.

## 🌊 Streaming Package

The `streaming` package provides Server-Sent Events streaming functionality.

**Import Path**: `github.com/RumenDamyanov/go-chatbot/streaming`

### StreamHandler

```go
type StreamHandler struct {
    // Private fields
}
```

#### Constructor

```go
func NewStreamHandler(w http.ResponseWriter) *StreamHandler
```

Creates a new stream handler for SSE streaming.

#### Methods

##### WriteChunk

```go
func (s *StreamHandler) WriteChunk(data string) error
```

Writes a data chunk to the stream.

##### WriteEvent

```go
func (s *StreamHandler) WriteEvent(event, data string) error
```

Writes a named event with data to the stream.

##### Close

```go
func (s *StreamHandler) Close() error
```

Closes the stream.

## 🔗 Embeddings Package

The `embeddings` package provides text embedding and vector search functionality.

**Import Path**: `github.com/RumenDamyanov/go-chatbot/embeddings`

### Types

#### Vector

```go
type Vector []float64
```

Represents an embedding vector.

#### VectorDocument

```go
type VectorDocument struct {
    ID         string    `json:"id"`
    Text       string    `json:"text"`
    Embedding  Vector    `json:"embedding"`
    Metadata   map[string]interface{} `json:"metadata"`
    CreatedAt  time.Time `json:"created_at"`
}
```

Represents a document with its embedding.

#### SearchResult

```go
type SearchResult struct {
    Document *VectorDocument `json:"document"`
    Score    float64        `json:"score"`
}
```

Represents a search result with similarity score.

### EmbeddingProvider Interface

```go
type EmbeddingProvider interface {
    Embed(ctx context.Context, texts []string) ([]Vector, error)
    EmbedSingle(ctx context.Context, text string) (Vector, error)
    Dimensions() int
    Model() string
    Provider() string
}
```

### OpenAIEmbeddingProvider

```go
type OpenAIEmbeddingProvider struct {
    // Private fields
}
```

#### Constructor

```go
func NewOpenAIEmbeddingProvider(cfg config.OpenAIConfig, model string) *OpenAIEmbeddingProvider
```

Creates a new OpenAI embedding provider.

**Parameters:**
- `cfg`: OpenAI configuration
- `model`: Embedding model name (e.g., "text-embedding-3-small")

### VectorStore

```go
type VectorStore struct {
    // Private fields
}
```

In-memory vector store for similarity search.

#### Constructor

```go
func NewVectorStore(provider EmbeddingProvider) *VectorStore
```

Creates a new vector store with the specified embedding provider.

#### Methods

##### Add

```go
func (vs *VectorStore) Add(ctx context.Context, id, text string, metadata ...map[string]interface{}) error
```

Adds a document to the vector store.

##### Search

```go
func (vs *VectorStore) Search(ctx context.Context, query string, topK int) ([]*SearchResult, error)
```

Searches for similar documents.

##### Get

```go
func (vs *VectorStore) Get(id string) (*VectorDocument, error)
```

Retrieves a document by ID.

##### Delete

```go
func (vs *VectorStore) Delete(id string) error
```

Deletes a document by ID.

##### List

```go
func (vs *VectorStore) List() []*VectorDocument
```

Lists all documents.

## 🗄️ Database Package

The `database` package provides conversation persistence functionality.

**Import Path**: `github.com/RumenDamyanov/go-chatbot/database`

### Types

#### Conversation

```go
type Conversation struct {
    ID          string    `json:"id" db:"id"`
    UserID      string    `json:"user_id" db:"user_id"`
    Title       string    `json:"title" db:"title"`
    CreatedAt   time.Time `json:"created_at" db:"created_at"`
    UpdatedAt   time.Time `json:"updated_at" db:"updated_at"`
    MessageCount int      `json:"message_count" db:"message_count"`
}
```

#### Message

```go
type Message struct {
    ID             string                 `json:"id" db:"id"`
    ConversationID string                 `json:"conversation_id" db:"conversation_id"`
    Role           string                 `json:"role" db:"role"`
    Content        string                 `json:"content" db:"content"`
    Metadata       map[string]interface{} `json:"metadata" db:"metadata"`
    CreatedAt      time.Time             `json:"created_at" db:"created_at"`
}
```

### ConversationStore Interface

```go
type ConversationStore interface {
    Initialize(ctx context.Context) error

    // Conversations
    CreateConversation(ctx context.Context, userID, title string) (*Conversation, error)
    GetConversation(ctx context.Context, id string) (*Conversation, error)
    ListConversations(ctx context.Context, userID string, limit, offset int) ([]*Conversation, error)
    UpdateConversation(ctx context.Context, id, title string) error
    DeleteConversation(ctx context.Context, id string) error
    SearchConversations(ctx context.Context, userID, query string, limit, offset int) ([]*Conversation, error)

    // Messages
    AddMessage(ctx context.Context, conversationID, role, content string, metadata map[string]interface{}) (*Message, error)
    GetMessages(ctx context.Context, conversationID string, limit, offset int) ([]*Message, error)
    DeleteMessage(ctx context.Context, id string) error
    GetMessageCount(ctx context.Context, conversationID string) (int, error)
}
```

### SQLConversationStore

```go
type SQLConversationStore struct {
    // Private fields
}
```

SQL-based implementation of ConversationStore.

#### Constructor

```go
func NewSQLConversationStore(db *sql.DB, dialect string) *SQLConversationStore
```

Creates a new SQL conversation store.

**Parameters:**
- `db`: Database connection
- `dialect`: Database dialect ("sqlite3", "postgres", "mysql")

## 🛡️ Middleware Package

The `middleware` package provides security and filtering functionality.

**Import Path**: `github.com/RumenDamyanov/go-chatbot/middleware`

### ChatMessageFilter

```go
type ChatMessageFilter struct {
    // Private fields
}
```

#### Constructor

```go
func NewChatMessageFilter(cfg config.MessageFilteringConfig) *ChatMessageFilter
```

Creates a new message filter.

#### Methods

##### Filter

```go
func (f *ChatMessageFilter) Filter(ctx context.Context, message string) (string, error)
```

Filters a message and returns the cleaned version.

### RateLimiter

```go
type RateLimiter struct {
    // Private fields
}
```

#### Constructor

```go
func NewRateLimiter(cfg config.RateLimitConfig) *RateLimiter
```

Creates a new rate limiter.

#### Methods

##### Allow

```go
func (rl *RateLimiter) Allow(ctx context.Context, key string) error
```

Checks if a request is allowed for the given key.

## 🌐 HTTP Integration

The main package provides HTTP handler functions for easy integration.

### HandleChat

```go
func HandleChat(chatbot *Chatbot) http.HandlerFunc
```

Returns an HTTP handler for chat requests.

**Request Format:**
```json
{
    "message": "Hello, how are you?",
    "conversation_id": "optional-conversation-id",
    "context": {
        "user_id": "user123",
        "session_id": "session456"
    }
}
```

**Response Format:**
```json
{
    "response": "I'm doing well, thank you for asking!",
    "conversation_id": "conv-123",
    "message_id": "msg-456"
}
```

### HandleChatStream

```go
func HandleChatStream(chatbot *Chatbot) http.HandlerFunc
```

Returns an HTTP handler for streaming chat requests using SSE.

**Usage Example:**
```go
chatbot, _ := gochatbot.New(config)

http.HandleFunc("/api/chat", gochatbot.HandleChat(chatbot))
http.HandleFunc("/api/chat/stream", gochatbot.HandleChatStream(chatbot))

log.Fatal(http.ListenAndServe(":8080", nil))
```

## 🔧 Utility Functions

### Mathematical Functions

#### CosineSimilarity

```go
func CosineSimilarity(a, b Vector) float64
```

Calculates cosine similarity between two vectors.

#### DotProduct

```go
func DotProduct(a, b Vector) float64
```

Calculates dot product of two vectors.

#### Magnitude

```go
func Magnitude(v Vector) float64
```

Calculates the magnitude of a vector.

## 📊 Error Types

### Common Errors

```go
var (
    ErrInvalidConfig     = errors.New("invalid configuration")
    ErrModelNotFound     = errors.New("model not found")
    ErrRateLimitExceeded = errors.New("rate limit exceeded")
    ErrMessageFiltered   = errors.New("message was filtered")
    ErrContextCanceled   = errors.New("context was canceled")
)
```

## 🔍 Examples

### Basic Usage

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

    ctx := context.Background()
    response, err := chatbot.Ask(ctx, "Hello!")
    if err != nil {
        log.Fatal(err)
    }

    fmt.Println("Response:", response)
}
```

### With Options

```go
chatbot, err := gochatbot.New(cfg,
    gochatbot.WithTimeout(30*time.Second),
    gochatbot.WithFilter(filter),
    gochatbot.WithRateLimit(limiter),
)
```

### Streaming Example

```go
func streamHandler(w http.ResponseWriter, r *http.Request) {
    var req struct {
        Message string `json:"message"`
    }

    json.NewDecoder(r.Body).Decode(&req)

    err := chatbot.AskStream(r.Context(), w, req.Message)
    if err != nil {
        http.Error(w, err.Error(), http.StatusInternalServerError)
    }
}
```

### Embeddings Example

```go
import "github.com/RumenDamyanov/go-chatbot/embeddings"

// Create provider and store
provider := embeddings.NewOpenAIEmbeddingProvider(cfg.OpenAI, "text-embedding-3-small")
store := embeddings.NewVectorStore(provider)

// Add knowledge
err := store.Add(ctx, "doc1", "Go is a programming language created at Google.")

// Search
results, err := store.Search(ctx, "What is Go?", 5)
```

### Database Example

```go
import (
    "database/sql"
    "github.com/RumenDamyanov/go-chatbot/database"
    _ "github.com/mattn/go-sqlite3"
)

db, err := sql.Open("sqlite3", "./chatbot.db")
store := database.NewSQLConversationStore(db, "sqlite3")

// Initialize tables
err = store.Initialize(ctx)

// Create conversation
conv, err := store.CreateConversation(ctx, "user123", "My Chat")

// Add messages
msg, err := store.AddMessage(ctx, conv.ID, "user", "Hello", nil)
```

## 🚀 Best Practices

### Context Usage

Always use context for cancellation and timeouts:

```go
ctx, cancel := context.WithTimeout(context.Background(), 30*time.Second)
defer cancel()

response, err := chatbot.Ask(ctx, message)
```

### Error Handling

Handle specific error types:

```go
response, err := chatbot.Ask(ctx, message)
if err != nil {
    switch {
    case errors.Is(err, gochatbot.ErrRateLimitExceeded):
        // Handle rate limiting
    case errors.Is(err, gochatbot.ErrMessageFiltered):
        // Handle filtered content
    default:
        // Handle other errors
    }
}
```

### Configuration Management

Use environment variables for sensitive data:

```go
cfg := config.Default()
cfg.OpenAI.APIKey = os.Getenv("OPENAI_API_KEY")
```

### Resource Cleanup

Properly close resources:

```go
defer db.Close()
defer store.Close()
```

---

For more examples and detailed usage, see the [Examples](Examples) page and [Quick Start Guide](Quick-Start-Guide).

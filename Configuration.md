# Configuration Guide

Complete reference for configuring your go-chatbot instance. Learn about all available options and how to customize your chatbot's behavior.

## Configuration Overview

go-chatbot uses a configuration struct that controls all aspects of the chatbot's behavior:

```go
type Config struct {
    Model         string
    OpenAI        OpenAIConfig
    Anthropic     AnthropicConfig
    Gemini        GeminiConfig
    XAI           XAIConfig
    Meta          MetaConfig
    Ollama        OllamaConfig
    Prompt        string
    Language      string
    Tone          string
    MaxTokens     int
    Temperature   float64
    Timeout       time.Duration
    // ... more options
}
```

## Creating Configuration

### Default Configuration

Start with sensible defaults:

```go
import "github.com/RumenDamyanov/go-chatbot/config"

cfg := config.Default()
// Modify as needed
cfg.Model = "openai"
cfg.OpenAI.APIKey = "your-api-key"
```

### Environment Variables

Set configuration through environment variables:

```bash
# AI Provider Settings
export OPENAI_API_KEY="sk-your-key"
export ANTHROPIC_API_KEY="your-key"
export GEMINI_API_KEY="your-key"

# Model Settings
export CHATBOT_MODEL="openai"
export CHATBOT_PROMPT="You are a helpful assistant"
export CHATBOT_LANGUAGE="en"
export CHATBOT_TONE="friendly"

# Performance Settings
export CHATBOT_MAX_TOKENS="1000"
export CHATBOT_TEMPERATURE="0.7"
export CHATBOT_TIMEOUT="30s"
```

### Custom Configuration

Create configuration programmatically:

```go
cfg := &config.Config{
    Model: "openai",
    OpenAI: config.OpenAIConfig{
        APIKey:      os.Getenv("OPENAI_API_KEY"),
        Model:       "gpt-4o",
        MaxTokens:   2000,
        Temperature: 0.8,
    },
    Prompt:      "You are an expert programming assistant.",
    Language:    "en",
    Tone:        "professional",
    MaxTokens:   2000,
    Temperature: 0.8,
    Timeout:     time.Minute,
}
```

## AI Provider Configuration

### OpenAI Configuration

```go
cfg.Model = "openai"
cfg.OpenAI = config.OpenAIConfig{
    APIKey:      "sk-your-openai-key",
    Model:       "gpt-4o",           // or gpt-4o-mini, gpt-3.5-turbo
    MaxTokens:   1000,
    Temperature: 0.7,
    TopP:        1.0,
    Endpoint:    "",                 // Custom endpoint (optional)
}
```

**Available Models:**
- `gpt-4o` - Latest GPT-4 Omni (recommended)
- `gpt-4o-mini` - Faster, cost-effective version
- `gpt-4-turbo` - Previous generation
- `gpt-3.5-turbo` - Fast and economical

### Anthropic Claude Configuration

```go
cfg.Model = "anthropic"
cfg.Anthropic = config.AnthropicConfig{
    APIKey:      "your-anthropic-key",
    Model:       "claude-3-sonnet-20240229",
    MaxTokens:   1000,
    Temperature: 0.7,
}
```

**Available Models:**
- `claude-3-opus-20240229` - Most capable
- `claude-3-sonnet-20240229` - Balanced performance
- `claude-3-haiku-20240307` - Fast and light

### Google Gemini Configuration

```go
cfg.Model = "gemini"
cfg.Gemini = config.GeminiConfig{
    APIKey:      "your-gemini-key",
    Model:       "gemini-1.5-pro",
    MaxTokens:   1000,
    Temperature: 0.7,
}
```

**Available Models:**
- `gemini-1.5-pro` - Most capable
- `gemini-1.5-flash` - Fast and efficient

### xAI Grok Configuration

```go
cfg.Model = "xai"
cfg.XAI = config.XAIConfig{
    APIKey:      "your-xai-key",
    Model:       "grok-beta",
    MaxTokens:   1000,
    Temperature: 0.7,
}
```

### Meta Llama Configuration

```go
cfg.Model = "meta"
cfg.Meta = config.MetaConfig{
    APIKey:      "your-meta-key",
    Model:       "llama-3-70b",
    MaxTokens:   1000,
    Temperature: 0.7,
}
```

### Ollama (Local Models) Configuration

```go
cfg.Model = "ollama"
cfg.Ollama = config.OllamaConfig{
    Endpoint: "http://localhost:11434", // Default Ollama endpoint
    Model:    "llama2",                 // or mistral, phi3, etc.
}
```

**Setup Ollama:**
```bash
# Install Ollama
curl -fsSL https://ollama.ai/install.sh | sh

# Pull a model
ollama pull llama2
ollama pull mistral
ollama pull phi3
```

### Free Model (No API Key)

```go
cfg.Model = "free"
// No additional configuration needed
// Uses simple rule-based responses
```

## Chatbot Behavior Configuration

### Prompt Engineering

Customize the chatbot's personality and behavior:

```go
cfg.Prompt = `You are a helpful programming assistant specializing in Go.
- Provide clear, concise answers
- Include code examples when helpful
- Be encouraging and supportive
- If unsure, ask for clarification`
```

**Prompt Templates:**

```go
// Customer Service Bot
cfg.Prompt = `You are a friendly customer service representative.
- Always be polite and helpful
- Ask questions to understand the customer's needs
- Provide step-by-step solutions
- Escalate complex issues when appropriate`

// Technical Support Bot
cfg.Prompt = `You are a technical support specialist.
- Ask for specific details about the issue
- Provide systematic troubleshooting steps
- Include relevant documentation links
- Be patient and thorough`

// Educational Bot
cfg.Prompt = `You are an educational assistant.
- Explain concepts clearly and simply
- Use examples and analogies
- Encourage questions and curiosity
- Adapt explanations to the learner's level`
```

### Language Configuration

Set the response language:

```go
cfg.Language = "en"    // English (default)
cfg.Language = "es"    // Spanish
cfg.Language = "fr"    // French
cfg.Language = "de"    // German
cfg.Language = "zh"    // Chinese
cfg.Language = "ja"    // Japanese
```

### Tone Configuration

Adjust the chatbot's communication style:

```go
cfg.Tone = "friendly"     // Warm and approachable
cfg.Tone = "professional" // Formal and business-like
cfg.Tone = "casual"       // Relaxed and informal
cfg.Tone = "enthusiastic" // Energetic and positive
cfg.Tone = "neutral"      // Balanced and objective
```

## Performance Configuration

### Token Limits

Control response length:

```go
cfg.MaxTokens = 500    // Short responses
cfg.MaxTokens = 1000   // Medium responses (default)
cfg.MaxTokens = 2000   // Long responses
cfg.MaxTokens = 4000   // Very long responses
```

### Temperature Settings

Adjust creativity vs consistency:

```go
cfg.Temperature = 0.1  // Very focused and consistent
cfg.Temperature = 0.5  // Balanced
cfg.Temperature = 0.7  // Default - good balance
cfg.Temperature = 0.9  // More creative and varied
cfg.Temperature = 1.0  // Most creative
```

### Timeout Configuration

Set request timeouts:

```go
cfg.Timeout = 10 * time.Second  // 10 seconds
cfg.Timeout = 30 * time.Second  // 30 seconds (default)
cfg.Timeout = time.Minute       // 1 minute
cfg.Timeout = 2 * time.Minute   // 2 minutes
```

## Advanced Configuration

### Message Filtering

Configure content filtering:

```go
cfg.MessageFiltering = config.MessageFilteringConfig{
    Instructions: []string{
        "Avoid sharing external links",
        "Use appropriate language",
        "Be respectful and professional",
    },
    Profanities: []string{"word1", "word2"},
    AggressionPatterns: []string{"hate", "violence"},
    LinkPattern: `https?://[\w\.-]+`,
}
```

### Database Configuration

For conversation persistence:

```go
cfg.Database = config.DatabaseConfig{
    Driver: "sqlite",           // or "postgres"
    DSN:    "./chatbot.db",     // database connection string
}

// PostgreSQL example
cfg.Database = config.DatabaseConfig{
    Driver: "postgres",
    DSN:    "postgres://user:pass@localhost:5432/chatbot?sslmode=disable",
}
```

### Streaming Configuration

For real-time responses:

```go
cfg.Streaming = config.StreamingConfig{
    Enabled:     true,
    ChunkSize:   50,           // Characters per chunk
    BufferSize:  1024,         // Buffer size in bytes
}
```

### Embeddings Configuration

For vector search and knowledge base:

```go
cfg.Embeddings = config.EmbeddingsConfig{
    Provider:    "openai",
    Model:       "text-embedding-3-small",
    APIKey:      os.Getenv("OPENAI_API_KEY"),
    Dimensions:  1536,         // Embedding dimensions
}
```

## Configuration Validation

Validate your configuration:

```go
cfg := config.Default()
cfg.Model = "openai"
cfg.OpenAI.APIKey = "your-key"

// Validate configuration
if err := cfg.Validate(); err != nil {
    log.Fatal("Invalid configuration:", err)
}
```

## Environment-Specific Configurations

### Development Configuration

```go
func DevelopmentConfig() *config.Config {
    cfg := config.Default()
    cfg.Model = "free"           // No API costs
    cfg.MaxTokens = 500          // Shorter responses
    cfg.Timeout = 10 * time.Second
    cfg.LogLevel = "debug"       // Verbose logging
    return cfg
}
```

### Production Configuration

```go
func ProductionConfig() *config.Config {
    cfg := &config.Config{
        Model: "openai",
        OpenAI: config.OpenAIConfig{
            APIKey: os.Getenv("OPENAI_API_KEY"),
            Model:  "gpt-4o",
        },
        MaxTokens:   1000,
        Temperature: 0.7,
        Timeout:     30 * time.Second,
        LogLevel:    "info",

        // Production security settings
        MessageFiltering: config.MessageFilteringConfig{
            Instructions: []string{
                "Maintain professional communication",
                "Protect user privacy",
                "Follow company guidelines",
            },
        },

        // Database persistence
        Database: config.DatabaseConfig{
            Driver: "postgres",
            DSN:    os.Getenv("DATABASE_URL"),
        },
    }
    return cfg
}
```

### Testing Configuration

```go
func TestConfig() *config.Config {
    cfg := config.Default()
    cfg.Model = "free"           // No external API calls
    cfg.Timeout = 5 * time.Second
    cfg.Database = config.DatabaseConfig{
        Driver: "sqlite",
        DSN:    ":memory:",      // In-memory database
    }
    return cfg
}
```

## Configuration Files

### YAML Configuration

Create `config.yaml`:

```yaml
model: "openai"
openai:
  api_key: "${OPENAI_API_KEY}"
  model: "gpt-4o"
  max_tokens: 1000
  temperature: 0.7

prompt: "You are a helpful assistant"
language: "en"
tone: "friendly"
timeout: "30s"

database:
  driver: "sqlite"
  dsn: "./chatbot.db"

streaming:
  enabled: true
  chunk_size: 50
```

Load YAML configuration:

```go
import (
    "gopkg.in/yaml.v2"
    "io/ioutil"
)

func LoadConfigFromYAML(filename string) (*config.Config, error) {
    data, err := ioutil.ReadFile(filename)
    if err != nil {
        return nil, err
    }

    var cfg config.Config
    err = yaml.Unmarshal(data, &cfg)
    if err != nil {
        return nil, err
    }

    return &cfg, nil
}
```

### JSON Configuration

Create `config.json`:

```json
{
  "model": "openai",
  "openai": {
    "api_key": "${OPENAI_API_KEY}",
    "model": "gpt-4o",
    "max_tokens": 1000,
    "temperature": 0.7
  },
  "prompt": "You are a helpful assistant",
  "language": "en",
  "tone": "friendly",
  "timeout": "30s"
}
```

## Best Practices

### Security

1. **Never hardcode API keys**:
   ```go
   // ❌ Don't do this
   cfg.OpenAI.APIKey = "sk-hardcoded-key"

   // ✅ Do this
   cfg.OpenAI.APIKey = os.Getenv("OPENAI_API_KEY")
   ```

2. **Use different configurations for different environments**
3. **Validate configuration before use**
4. **Set appropriate timeouts**

### Performance

1. **Set reasonable token limits**
2. **Use appropriate temperature settings**
3. **Configure timeouts based on your needs**
4. **Choose the right model for your use case**

### Monitoring

1. **Log configuration on startup**:
   ```go
   log.Printf("Using model: %s", cfg.Model)
   log.Printf("Max tokens: %d", cfg.MaxTokens)
   ```

2. **Monitor API usage and costs**
3. **Track response times and errors**

## Troubleshooting

### Common Configuration Issues

1. **Invalid API Key**:
   ```
   Error: authentication failed
   Solution: Check your API key is correct and has proper permissions
   ```

2. **Model Not Found**:
   ```
   Error: model not found
   Solution: Verify the model name is correct for your provider
   ```

3. **Timeout Errors**:
   ```
   Error: request timeout
   Solution: Increase timeout or check network connectivity
   ```

4. **Token Limit Exceeded**:
   ```
   Error: maximum tokens exceeded
   Solution: Reduce MaxTokens or use a model with higher limits
   ```

## Next Steps

- **[AI Models](AI-Models)** - Learn about different AI providers
- **[Framework Integration](Framework-Integration)** - Integrate with web frameworks
- **[Best Practices](Best-Practices)** - Production deployment guidance
- **[Examples](Examples)** - See configuration in action

---

> 💡 **Pro Tip**: Start with the default configuration and gradually customize it based on your specific needs and requirements!

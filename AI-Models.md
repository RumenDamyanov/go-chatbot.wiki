# AI Models Guide

Comprehensive guide to all supported AI providers and models in go-chatbot. Learn how to configure, optimize, and choose the right AI model for your use case.

## Supported Providers

| Provider | Models Available | API Required | Type | Best For |
|----------|------------------|--------------|------|----------|
| **OpenAI** | GPT-4, GPT-3.5 | Yes | Cloud | General purpose, high quality |
| **Anthropic** | Claude 3 | Yes | Cloud | Reasoning, analysis, safety |
| **Google** | Gemini 1.5 | Yes | Cloud | Multimodal, large context |
| **xAI** | Grok | Yes | Cloud | Real-time data, humor |
| **Meta** | Llama 3 | Yes | Cloud/Local | Open source, customizable |
| **Ollama** | Various | No | Local | Privacy, offline, cost-effective |
| **Free** | Built-in | No | Local | Testing, development |

## OpenAI

OpenAI provides the most popular and versatile AI models, excellent for general-purpose chatbots.

### Setup

```go
cfg := config.Default()
cfg.Model = "openai"
cfg.OpenAI = config.OpenAIConfig{
    APIKey:      "sk-your-openai-api-key",
    Model:       "gpt-4o",
    MaxTokens:   1000,
    Temperature: 0.7,
}
```

### Available Models

#### GPT-4 Series

**gpt-4o** (Recommended)
- **Context**: 128K tokens
- **Best for**: Most tasks, balanced performance
- **Cost**: Moderate
- **Speed**: Fast

```go
cfg.OpenAI.Model = "gpt-4o"
cfg.MaxTokens = 2000
cfg.Temperature = 0.7
```

**gpt-4o-mini**
- **Context**: 128K tokens
- **Best for**: Simple tasks, cost optimization
- **Cost**: Very low
- **Speed**: Very fast

```go
cfg.OpenAI.Model = "gpt-4o-mini"
cfg.MaxTokens = 1000
cfg.Temperature = 0.6
```

**gpt-4-turbo**
- **Context**: 128K tokens
- **Best for**: Complex reasoning, analysis
- **Cost**: High
- **Speed**: Moderate

#### GPT-3.5 Series

**gpt-3.5-turbo**
- **Context**: 16K tokens
- **Best for**: Fast responses, simple tasks
- **Cost**: Low
- **Speed**: Very fast

```go
cfg.OpenAI.Model = "gpt-3.5-turbo"
cfg.MaxTokens = 800
cfg.Temperature = 0.8
```

### Advanced Configuration

```go
cfg.OpenAI = config.OpenAIConfig{
    APIKey:       "sk-your-key",
    Model:        "gpt-4o",
    MaxTokens:    2000,
    Temperature:  0.7,
    TopP:         0.9,
    FrequencyPenalty: 0.0,
    PresencePenalty:  0.0,
    Stop:         []string{"\n\nUser:", "\n\nAssistant:"},
    Endpoint:     "", // Custom endpoint if needed
}
```

### Streaming Support

```go
import "github.com/RumenDamyanov/go-chatbot/streaming"

// Enable streaming for OpenAI models
err := chatbot.AskStream(ctx, "Tell me a story", func(chunk string) error {
    fmt.Print(chunk)
    return nil
})
```

### Use Cases

- **Customer Support**: gpt-4o-mini for cost-effective responses
- **Content Creation**: gpt-4o for high-quality content
- **Code Assistance**: gpt-4o for complex programming tasks
- **Simple Q&A**: gpt-3.5-turbo for fast responses

## Anthropic Claude

Claude excels at reasoning, analysis, and maintaining safety standards.

### Setup

```go
cfg := config.Default()
cfg.Model = "anthropic"
cfg.Anthropic = config.AnthropicConfig{
    APIKey:      "your-anthropic-api-key",
    Model:       "claude-3-sonnet-20240229",
    MaxTokens:   1000,
    Temperature: 0.7,
}
```

### Available Models

**claude-3-opus-20240229**
- **Context**: 200K tokens
- **Best for**: Complex analysis, research, writing
- **Cost**: High
- **Strengths**: Superior reasoning, nuanced understanding

```go
cfg.Anthropic.Model = "claude-3-opus-20240229"
cfg.MaxTokens = 2000
cfg.Temperature = 0.6
```

**claude-3-sonnet-20240229**
- **Context**: 200K tokens
- **Best for**: Balanced performance and cost
- **Cost**: Moderate
- **Strengths**: Good reasoning, reliable responses

**claude-3-haiku-20240307**
- **Context**: 200K tokens
- **Best for**: Fast responses, simple tasks
- **Cost**: Low
- **Strengths**: Speed, efficiency

### Configuration Example

```go
cfg.Anthropic = config.AnthropicConfig{
    APIKey:      "your-key",
    Model:       "claude-3-sonnet-20240229",
    MaxTokens:   1500,
    Temperature: 0.7,
    TopP:        0.9,
    TopK:        40,
}
```

### Use Cases

- **Research Assistant**: Claude Opus for deep analysis
- **Content Moderation**: Claude for safety and appropriateness
- **Educational Tutoring**: Claude Sonnet for explanations
- **Legal/Medical**: Claude for careful, precise responses

## Google Gemini

Gemini offers powerful multimodal capabilities and large context windows.

### Setup

```go
cfg := config.Default()
cfg.Model = "gemini"
cfg.Gemini = config.GeminiConfig{
    APIKey:      "your-gemini-api-key",
    Model:       "gemini-1.5-pro",
    MaxTokens:   1000,
    Temperature: 0.7,
}
```

### Available Models

**gemini-1.5-pro**
- **Context**: 2M tokens (massive!)
- **Best for**: Large document analysis, complex tasks
- **Cost**: Moderate
- **Features**: Multimodal (text, images, video, audio)

```go
cfg.Gemini.Model = "gemini-1.5-pro"
cfg.MaxTokens = 2000
cfg.Temperature = 0.8
```

**gemini-1.5-flash**
- **Context**: 1M tokens
- **Best for**: Fast responses with large context
- **Cost**: Low
- **Features**: Speed optimized

### Advanced Features

```go
cfg.Gemini = config.GeminiConfig{
    APIKey:      "your-key",
    Model:       "gemini-1.5-pro",
    MaxTokens:   2000,
    Temperature: 0.7,
    TopP:        0.9,
    TopK:        40,
    SafetySettings: []SafetySetting{
        {Category: "HARM_CATEGORY_HARASSMENT", Threshold: "BLOCK_MEDIUM_AND_ABOVE"},
    },
}
```

### Use Cases

- **Document Analysis**: Massive context for large documents
- **Multimodal Chat**: Image and video understanding
- **Code Review**: Large codebase analysis
- **Research**: Processing extensive research materials

## xAI Grok

Grok provides real-time information and unique personality.

### Setup

```go
cfg := config.Default()
cfg.Model = "xai"
cfg.XAI = config.XAIConfig{
    APIKey:      "your-xai-api-key",
    Model:       "grok-beta",
    MaxTokens:   1000,
    Temperature: 0.7,
}
```

### Available Models

**grok-beta**
- **Context**: Variable
- **Best for**: Real-time information, casual conversation
- **Features**: Real-time web access, humor, personality

```go
cfg.XAI = config.XAIConfig{
    APIKey:      "your-key",
    Model:       "grok-beta",
    MaxTokens:   1500,
    Temperature: 0.8,
    SystemPrompt: "Be helpful and add some humor when appropriate",
}
```

### Use Cases

- **News and Current Events**: Real-time information
- **Casual Chatbots**: Personality-driven conversations
- **Social Media**: Engaging, humorous responses
- **Entertainment**: Fun, interactive experiences

## Meta Llama

Open-source models with customization options.

### Setup

```go
cfg := config.Default()
cfg.Model = "meta"
cfg.Meta = config.MetaConfig{
    APIKey:      "your-meta-api-key",
    Model:       "llama-3-70b",
    MaxTokens:   1000,
    Temperature: 0.7,
}
```

### Available Models

**llama-3-70b**
- **Context**: 8K tokens
- **Best for**: High-quality responses, reasoning
- **Features**: Open source, customizable

**llama-3-8b**
- **Context**: 8K tokens
- **Best for**: Fast responses, resource efficiency
- **Features**: Lightweight, fast

```go
cfg.Meta = config.MetaConfig{
    APIKey:      "your-key",
    Model:       "llama-3-70b",
    MaxTokens:   1500,
    Temperature: 0.7,
    SystemPrompt: "You are a helpful assistant",
}
```

### Use Cases

- **Privacy-Focused**: Open source transparency
- **Custom Training**: Fine-tuning capabilities
- **Cost-Effective**: Competitive pricing
- **Research**: Academic and research projects

## Ollama (Local Models)

Run AI models locally for privacy, offline use, and cost savings.

### Installation

```bash
# Install Ollama
curl -fsSL https://ollama.ai/install.sh | sh

# Pull models
ollama pull llama2
ollama pull mistral
ollama pull phi3
ollama pull codellama
```

### Setup

```go
cfg := config.Default()
cfg.Model = "ollama"
cfg.Ollama = config.OllamaConfig{
    Endpoint: "http://localhost:11434",
    Model:    "llama2",
}
```

### Available Models

**llama2** (7B, 13B, 70B)
```bash
ollama pull llama2        # 7B - Fast, good for chat
ollama pull llama2:13b    # 13B - Better quality
ollama pull llama2:70b    # 70B - Best quality, slower
```

**mistral** (7B)
```bash
ollama pull mistral       # Fast, efficient, good quality
```

**phi3** (3.8B, 14B)
```bash
ollama pull phi3:mini     # 3.8B - Very fast, small
ollama pull phi3:medium   # 14B - Better quality
```

**codellama** (7B, 13B, 34B)
```bash
ollama pull codellama     # Code-focused model
```

### Configuration

```go
cfg.Ollama = config.OllamaConfig{
    Endpoint:    "http://localhost:11434",
    Model:       "llama2",
    Temperature: 0.7,
    TopP:        0.9,
    TopK:        40,
    NumCtx:      2048,  // Context length
    NumGPU:      1,     // GPU layers
}
```

### Custom Models

```bash
# Create custom model with Modelfile
echo 'FROM llama2
PARAMETER temperature 0.8
SYSTEM "You are a helpful programming assistant."' > Modelfile

ollama create my-assistant -f Modelfile
```

### Use Cases

- **Privacy**: No data sent to external APIs
- **Offline**: Works without internet
- **Cost**: No per-request charges
- **Customization**: Fine-tune your own models
- **Development**: Local testing and prototyping

## Free Model (Built-in)

Simple rule-based responses for testing and development.

### Setup

```go
cfg := config.Default()
cfg.Model = "free"
// No additional configuration needed
```

### Features

- No API key required
- Fast responses
- Deterministic behavior
- Good for testing and demos

### Responses

The free model provides helpful responses to common inputs:

```go
// Example responses
"Hello" → "Hi! How can I help you?"
"How are you?" → "I'm doing well, thank you!"
"Thank you" → "You're welcome!"
"Help" → "I'm here to help! What do you need assistance with?"
```

### Use Cases

- **Development**: Testing without API costs
- **Demos**: Reliable responses for demonstrations
- **Fallback**: Backup when other models are unavailable
- **Testing**: Unit tests and integration tests

## Model Comparison

### Performance Comparison

| Model | Speed | Quality | Cost | Context | Best For |
|-------|-------|---------|------|---------|----------|
| GPT-4o | Fast | Excellent | Moderate | 128K | General purpose |
| GPT-4o-mini | Very Fast | Good | Very Low | 128K | Simple tasks |
| Claude Opus | Moderate | Excellent | High | 200K | Complex analysis |
| Claude Sonnet | Fast | Very Good | Moderate | 200K | Balanced use |
| Gemini Pro | Fast | Very Good | Moderate | 2M | Large documents |
| Grok | Fast | Good | Moderate | Variable | Real-time info |
| Llama 70B | Moderate | Very Good | Variable | 8K | Open source |
| Ollama | Very Fast | Good | Free | Variable | Local/offline |
| Free | Instant | Basic | Free | N/A | Testing |

### Cost Comparison (Approximate)

| Model | Input Cost | Output Cost | Best Value |
|-------|------------|-------------|------------|
| GPT-4o-mini | $0.15/1M | $0.60/1M | ⭐⭐⭐⭐⭐ |
| GPT-3.5-turbo | $0.50/1M | $1.50/1M | ⭐⭐⭐⭐ |
| GPT-4o | $5.00/1M | $15.00/1M | ⭐⭐⭐ |
| Claude Sonnet | $3.00/1M | $15.00/1M | ⭐⭐⭐ |
| Gemini Flash | $0.35/1M | $1.05/1M | ⭐⭐⭐⭐ |
| Ollama | Free | Free | ⭐⭐⭐⭐⭐ |

## Choosing the Right Model

### By Use Case

**Customer Support**
- Primary: GPT-4o-mini (cost-effective)
- Alternative: Claude Haiku (safety-focused)

**Content Creation**
- Primary: GPT-4o (high quality)
- Alternative: Claude Sonnet (nuanced writing)

**Code Assistance**
- Primary: GPT-4o (versatile)
- Alternative: CodeLlama via Ollama (specialized)

**Document Analysis**
- Primary: Gemini Pro (large context)
- Alternative: Claude Opus (deep analysis)

**Real-time Chat**
- Primary: GPT-4o-mini (fast)
- Alternative: Grok (real-time data)

**Privacy-Critical**
- Primary: Ollama (local)
- Alternative: Meta Llama (open source)

### By Budget

**Free/Low Budget**
- Ollama (local models)
- Free model (testing)
- GPT-4o-mini (very low cost)

**Moderate Budget**
- GPT-4o (best balance)
- Claude Sonnet (good quality)
- Gemini Flash (large context)

**High Budget**
- Claude Opus (premium quality)
- GPT-4o (maximum tokens)
- Gemini Pro (multimodal)

## Advanced Configuration

### Model Switching

```go
func CreateModelBasedOnLoad(currentLoad int) *gochatbot.Chatbot {
    var cfg *config.Config

    if currentLoad < 50 {
        // Low load - use premium model
        cfg = &config.Config{
            Model: "openai",
            OpenAI: config.OpenAIConfig{
                Model: "gpt-4o",
                MaxTokens: 2000,
            },
        }
    } else {
        // High load - use cost-effective model
        cfg = &config.Config{
            Model: "openai",
            OpenAI: config.OpenAIConfig{
                Model: "gpt-4o-mini",
                MaxTokens: 1000,
            },
        }
    }

    chatbot, _ := gochatbot.New(cfg)
    return chatbot
}
```

### Fallback Strategy

```go
func CreateWithFallback() *gochatbot.Chatbot {
    // Try primary model
    primaryCfg := &config.Config{
        Model: "openai",
        OpenAI: config.OpenAIConfig{
            APIKey: os.Getenv("OPENAI_API_KEY"),
            Model: "gpt-4o",
        },
    }

    chatbot, err := gochatbot.New(primaryCfg)
    if err != nil {
        // Fallback to local model
        fallbackCfg := &config.Config{
            Model: "ollama",
            Ollama: config.OllamaConfig{
                Endpoint: "http://localhost:11434",
                Model: "llama2",
            },
        }
        chatbot, _ = gochatbot.New(fallbackCfg)
    }

    return chatbot
}
```

### Multi-Model Setup

```go
func CreateMultiModelChatbot() map[string]*gochatbot.Chatbot {
    models := make(map[string]*gochatbot.Chatbot)

    // OpenAI for general tasks
    openaiCfg := &config.Config{Model: "openai"}
    models["general"], _ = gochatbot.New(openaiCfg)

    // Claude for analysis
    claudeCfg := &config.Config{Model: "anthropic"}
    models["analysis"], _ = gochatbot.New(claudeCfg)

    // Local model for privacy
    ollamaCfg := &config.Config{Model: "ollama"}
    models["private"], _ = gochatbot.New(ollamaCfg)

    return models
}
```

## Best Practices

### API Key Management

1. **Use environment variables**
2. **Rotate keys regularly**
3. **Set usage limits**
4. **Monitor consumption**

### Performance Optimization

1. **Choose appropriate context lengths**
2. **Set reasonable token limits**
3. **Use streaming for long responses**
4. **Implement caching where appropriate**

### Cost Management

1. **Monitor usage patterns**
2. **Use cost-effective models for simple tasks**
3. **Implement request filtering**
4. **Set budget alerts**

### Security

1. **Input validation and sanitization**
2. **Output filtering for sensitive content**
3. **Rate limiting to prevent abuse**
4. **Audit logs for compliance**

## Troubleshooting

### Common Issues

**API Key Errors**
```
Error: authentication failed
Solution: Verify API key is correct and has proper permissions
```

**Model Not Found**
```
Error: model not found
Solution: Check model name spelling and availability
```

**Token Limit Exceeded**
```
Error: maximum tokens exceeded
Solution: Reduce MaxTokens or use a model with higher limits
```

**Rate Limiting**
```
Error: rate limit exceeded
Solution: Implement exponential backoff and respect rate limits
```

### Debugging

```go
// Enable debug logging
cfg.LogLevel = "debug"

// Test model connectivity
health, err := model.Health(ctx)
if err != nil {
    log.Printf("Model health check failed: %v", err)
}
```

## Next Steps

- **[Configuration](Configuration)** - Detailed configuration options
- **[Examples](Examples)** - Real-world model usage examples
- **[Best Practices](Best-Practices)** - Production deployment guidance
- **[Troubleshooting](Troubleshooting)** - Solve common issues

---

> 💡 **Pro Tip**: Start with GPT-4o-mini for development, then upgrade to higher-tier models based on your specific quality and feature requirements!

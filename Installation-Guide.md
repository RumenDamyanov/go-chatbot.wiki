# Installation Guide

This guide will walk you through installing and setting up go-chatbot in various environments.

## Prerequisites

- **Go 1.21 or later** - [Download Go](https://golang.org/dl/)
- **Git** - For cloning repositories and version control
- **API Keys** - For your chosen AI provider (OpenAI, Anthropic, etc.)

## Basic Installation

### 1. Install via Go Modules

The simplest way to add go-chatbot to your project:

```bash
go mod init your-project-name
go get github.com/RumenDamyanov/go-chatbot
```

### 2. Verify Installation

Create a simple test file to verify the installation:

```go
// main.go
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
    chatbot, err := gochatbot.New(cfg)
    if err != nil {
        log.Fatal(err)
    }

    ctx := context.Background()
    reply, err := chatbot.Ask(ctx, "Hello!")
    if err != nil {
        log.Fatal(err)
    }

    fmt.Println("Chatbot reply:", reply)
}
```

Run the test:

```bash
go run main.go
```

## Environment-Specific Installation

### Local Development

1. **Clone the repository** (optional, for examples and testing):
   ```bash
   git clone https://github.com/RumenDamyanov/go-chatbot.git
   cd go-chatbot
   ```

2. **Set up environment variables**:
   ```bash
   cp .env.example .env
   # Edit .env with your API keys
   ```

3. **Run tests**:
   ```bash
   go test ./...
   ```

4. **Run the advanced demo**:
   ```bash
   go run examples/advanced_demo.go
   ```

### Docker Environment

Create a `Dockerfile` for your go-chatbot application:

```dockerfile
FROM golang:1.21-alpine AS builder

WORKDIR /app
COPY go.mod go.sum ./
RUN go mod download

COPY . .
RUN go build -o chatbot-app ./cmd/server

FROM alpine:latest
RUN apk --no-cache add ca-certificates
WORKDIR /root/

COPY --from=builder /app/chatbot-app .
COPY --from=builder /app/.env.example .env

CMD ["./chatbot-app"]
```

Build and run:

```bash
docker build -t my-chatbot .
docker run -p 8080:8080 --env-file .env my-chatbot
```

### Cloud Deployment

#### Google Cloud Platform

1. **Install Google Cloud SDK**
2. **Create app.yaml**:
   ```yaml
   runtime: go121

   env_variables:
     OPENAI_API_KEY: "your-key-here"
     PORT: "8080"
   ```

3. **Deploy**:
   ```bash
   gcloud app deploy
   ```

#### AWS Lambda

1. **Install AWS CLI and SAM CLI**
2. **Create template.yaml**:
   ```yaml
   AWSTemplateFormatVersion: '2010-09-09'
   Transform: AWS::Serverless-2016-10-31

   Resources:
     ChatbotFunction:
       Type: AWS::Serverless::Function
       Properties:
         CodeUri: ./
         Handler: bootstrap
         Runtime: provided.al2
         Environment:
           Variables:
             OPENAI_API_KEY: !Ref OpenAIKey
   ```

3. **Build and deploy**:
   ```bash
   sam build
   sam deploy --guided
   ```

#### Heroku

1. **Install Heroku CLI**
2. **Create Procfile**:
   ```
   web: ./chatbot-app
   ```

3. **Deploy**:
   ```bash
   heroku create your-app-name
   heroku config:set OPENAI_API_KEY=your-key-here
   git push heroku main
   ```

## Dependencies Installation

### Core Dependencies

These are automatically installed with `go get`:

```bash
# Framework adapters (choose what you need)
go get github.com/gin-gonic/gin           # Gin
go get github.com/labstack/echo/v4        # Echo
go get github.com/gofiber/fiber/v2        # Fiber
go get github.com/go-chi/chi/v5           # Chi

# Database drivers (for persistence features)
go get github.com/lib/pq                  # PostgreSQL
go get github.com/mattn/go-sqlite3        # SQLite
```

### Optional Dependencies

For advanced features:

```bash
# For development and testing
go get github.com/stretchr/testify/assert
go get github.com/golang/mock/gomock

# For metrics and monitoring
go get github.com/prometheus/client_golang
```

## Configuration Setup

### 1. Environment Variables

Create a `.env` file or set environment variables:

```env
# AI Provider Configuration
OPENAI_API_KEY=sk-your-openai-key
ANTHROPIC_API_KEY=your-anthropic-key
GEMINI_API_KEY=your-gemini-key
XAI_API_KEY=your-xai-key

# Application Configuration
PORT=8080
LOG_LEVEL=info
DATABASE_URL=sqlite://./chat.db

# Advanced Features
ENABLE_STREAMING=true
ENABLE_EMBEDDINGS=true
ENABLE_PERSISTENCE=true
```

### 2. Configuration File

Alternative to environment variables:

```go
// config/config.go
package main

import "github.com/RumenDamyanov/go-chatbot/config"

func GetConfig() *config.Config {
    return &config.Config{
        Model: "openai",
        OpenAI: config.OpenAIConfig{
            APIKey: "your-api-key",
            Model:  "gpt-4o",
        },
        Prompt:   "You are a helpful assistant.",
        Language: "en",
        Tone:     "friendly",
        MaxTokens: 1000,
        Temperature: 0.7,
    }
}
```

## Verification and Testing

### 1. Run Unit Tests

```bash
# Run all tests
go test ./...

# Run tests with coverage
go test -coverprofile=coverage.out ./...
go tool cover -html=coverage.out
```

### 2. Run Integration Tests

```bash
# Test with actual API (requires API keys)
go test -tags=integration ./...
```

### 3. Test the Advanced Demo

```bash
# Start the demo server
go run examples/advanced_demo.go

# Visit http://localhost:8080 in your browser
# Or test with curl:
curl -X POST http://localhost:8080/api/chat \
  -H "Content-Type: application/json" \
  -d '{"message": "Hello, world!"}'
```

## Troubleshooting

### Common Issues

1. **Import errors**:
   ```bash
   go mod tidy
   go clean -modcache
   ```

2. **API key issues**:
   - Verify your API keys are correctly set
   - Check the [AI Models](AI-Models.md) guide for provider-specific setup

3. **Build errors**:
   ```bash
   go version  # Ensure Go 1.21+
   go env      # Check Go environment
   ```

4. **Port conflicts**:
   ```bash
   # Change the port in your configuration
   export PORT=8081
   ```

### Getting Help

- Check the [Troubleshooting](Troubleshooting) guide
- Search [GitHub Issues](https://github.com/RumenDamyanov/go-chatbot/issues)
- Create a new issue with detailed information

## Next Steps

After successful installation:

1. **[Quick Start Guide](Quick-Start-Guide)** - Build your first chatbot
2. **[Configuration](Configuration)** - Customize your setup
3. **[Framework Integration](Framework-Integration)** - Integrate with your web framework
4. **[Examples](Examples)** - Explore real-world implementations

---

> 💡 **Pro Tip**: Star the [GitHub repository](https://github.com/RumenDamyanov/go-chatbot) to stay updated with the latest releases and features!

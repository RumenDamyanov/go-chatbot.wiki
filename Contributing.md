# Contributing to go-chatbot

Thank you for your interest in contributing to go-chatbot! This guide will help you get started with contributing to the project.

## 🎯 Code of Conduct

By participating in this project, you agree to abide by our code of conduct:
- Be respectful and inclusive
- Welcome newcomers and help them learn
- Focus on constructive feedback
- Respect different viewpoints and experiences

## 🚀 Getting Started

### Prerequisites

- Go 1.21 or later
- Git
- A GitHub account
- Basic understanding of Go and REST APIs

### Development Setup

1. **Fork the repository** on GitHub

2. **Clone your fork**:
   ```bash
   git clone https://github.com/YOUR_USERNAME/go-chatbot.git
   cd go-chatbot
   ```

3. **Add upstream remote**:
   ```bash
   git remote add upstream https://github.com/ORIGINAL_OWNER/go-chatbot.git
   ```

4. **Install dependencies**:
   ```bash
   go mod download
   ```

5. **Set up environment**:
   ```bash
   cp .env.example .env
   # Edit .env with your configuration
   ```

6. **Run tests to ensure everything works**:
   ```bash
   go test ./...
   ```

7. **Start the development server**:
   ```bash
   go run cmd/server/main.go
   ```

## 🛠️ Development Workflow

### Creating a Feature Branch

```bash
# Update your main branch
git checkout main
git pull upstream main

# Create a new feature branch
git checkout -b feature/your-feature-name
```

### Making Changes

1. **Write tests first** (TDD approach recommended)
2. **Implement your feature**
3. **Run tests frequently**:
   ```bash
   go test ./...
   ```
4. **Check code coverage**:
   ```bash
   go test -coverprofile=coverage.out ./...
   go tool cover -html=coverage.out
   ```

### Code Style and Standards

#### Go Code Style

Follow standard Go conventions:

- Use `gofmt` to format your code
- Use `golint` for linting
- Follow effective Go practices
- Use meaningful variable and function names
- Write clear comments for exported functions

#### Required Tools

Install and run these tools before committing:

```bash
# Install tools
go install golang.org/x/tools/cmd/goimports@latest
go install golang.org/x/lint/golint@latest
go install honnef.co/go/tools/cmd/staticcheck@latest

# Format code
gofmt -w .
goimports -w .

# Lint code
golint ./...
staticcheck ./...

# Vet code
go vet ./...
```

#### Code Structure

- **Package organization**: Group related functionality into packages
- **Error handling**: Always handle errors appropriately
- **Logging**: Use structured logging with appropriate levels
- **Configuration**: Use environment variables or config files
- **Documentation**: Document all exported functions and types

#### Example Code Style

```go
// Package chatbot provides AI chatbot functionality with multiple provider support.
package chatbot

import (
    "context"
    "fmt"
    "log/slog"
)

// ChatRequest represents a chat request from a user.
type ChatRequest struct {
    Message        string `json:"message" validate:"required"`
    ConversationID string `json:"conversation_id"`
    UserID         string `json:"user_id"`
}

// ChatResponse represents the response from the chatbot.
type ChatResponse struct {
    Response       string    `json:"response"`
    ConversationID string    `json:"conversation_id"`
    Timestamp      time.Time `json:"timestamp"`
}

// ProcessChat handles incoming chat requests and returns appropriate responses.
// It supports multiple AI providers and maintains conversation context.
func (c *Chatbot) ProcessChat(ctx context.Context, req ChatRequest) (*ChatResponse, error) {
    if err := c.validator.Struct(req); err != nil {
        return nil, fmt.Errorf("invalid request: %w", err)
    }

    slog.Info("Processing chat request",
        "conversation_id", req.ConversationID,
        "user_id", req.UserID)

    // Implementation...

    return &ChatResponse{
        Response:       response,
        ConversationID: req.ConversationID,
        Timestamp:      time.Now(),
    }, nil
}
```

### Testing Guidelines

#### Test Structure

- **Unit tests**: Test individual functions and methods
- **Integration tests**: Test component interactions
- **End-to-end tests**: Test complete workflows

#### Test Naming Convention

```go
func TestFunctionName_Scenario_ExpectedResult(t *testing.T) {
    // Test implementation
}

// Examples:
func TestProcessChat_ValidRequest_ReturnsResponse(t *testing.T)
func TestProcessChat_InvalidMessage_ReturnsError(t *testing.T)
func TestProcessChat_DatabaseError_ReturnsError(t *testing.T)
```

#### Test Coverage Requirements

- **Minimum coverage**: 80% for new code
- **Critical paths**: 100% coverage required
- **Error handling**: All error paths must be tested

#### Example Test

```go
func TestChatbot_ProcessChat_ValidRequest_ReturnsResponse(t *testing.T) {
    // Arrange
    chatbot := &Chatbot{
        provider: &mockProvider{},
        db:       &mockDatabase{},
    }
    req := ChatRequest{
        Message:        "Hello, world!",
        ConversationID: "test-123",
        UserID:         "user-456",
    }

    // Act
    resp, err := chatbot.ProcessChat(context.Background(), req)

    // Assert
    assert.NoError(t, err)
    assert.NotNil(t, resp)
    assert.Equal(t, "test-123", resp.ConversationID)
    assert.NotEmpty(t, resp.Response)
}
```

### Documentation

#### Code Documentation

- Document all exported functions, types, and constants
- Use complete sentences in comments
- Include examples for complex functions
- Document error conditions

#### API Documentation

- Update OpenAPI/Swagger specs for API changes
- Include request/response examples
- Document error codes and messages

#### Wiki Documentation

- Update relevant wiki pages for new features
- Include configuration examples
- Provide troubleshooting information

## 📝 Commit Guidelines

### Commit Message Format

Use conventional commits format:

```
<type>[optional scope]: <description>

[optional body]

[optional footer(s)]
```

#### Types

- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation changes
- `style`: Code style changes (formatting, etc.)
- `refactor`: Code refactoring
- `test`: Adding or updating tests
- `chore`: Maintenance tasks

#### Examples

```
feat(models): add support for Claude 3.5 Sonnet

- Add Claude 3.5 Sonnet model support to Anthropic provider
- Update model configuration validation
- Add comprehensive tests for new model

Closes #123
```

```
fix(database): resolve connection pool exhaustion

The connection pool was not properly releasing connections
after failed queries, leading to pool exhaustion under load.

Fixes #456
```

### Commit Best Practices

- **One logical change per commit**
- **Write descriptive commit messages**
- **Reference issues when applicable**
- **Keep commits focused and atomic**

## 🔄 Pull Request Process

### Before Submitting

1. **Sync with upstream**:
   ```bash
   git fetch upstream
   git rebase upstream/main
   ```

2. **Run the full test suite**:
   ```bash
   go test ./...
   ```

3. **Check code coverage**:
   ```bash
   go test -coverprofile=coverage.out ./...
   go tool cover -func=coverage.out
   ```

4. **Lint your code**:
   ```bash
   golint ./...
   go vet ./...
   staticcheck ./...
   ```

5. **Update documentation** if needed

### Pull Request Template

When creating a pull request, include:

```markdown
## Description
Brief description of the changes

## Type of Change
- [ ] Bug fix
- [ ] New feature
- [ ] Breaking change
- [ ] Documentation update

## Testing
- [ ] Tests pass locally
- [ ] New tests added for new functionality
- [ ] Coverage maintained or improved

## Checklist
- [ ] Code follows project style guidelines
- [ ] Self-review completed
- [ ] Documentation updated
- [ ] No new linting warnings
```

### Review Process

1. **Automated checks** must pass
2. **At least one approval** from maintainers
3. **All conversations resolved**
4. **Squash and merge** for feature branches

## 🐛 Bug Reports

### Before Reporting

1. **Search existing issues** to avoid duplicates
2. **Test with the latest version**
3. **Reproduce the issue** consistently

### Bug Report Template

```markdown
## Bug Description
Clear description of the bug

## Steps to Reproduce
1. Step one
2. Step two
3. Step three

## Expected Behavior
What should happen

## Actual Behavior
What actually happens

## Environment
- Go version:
- OS:
- go-chatbot version:

## Additional Context
Any other relevant information
```

## 💡 Feature Requests

### Feature Request Template

```markdown
## Feature Description
Clear description of the proposed feature

## Use Case
Why is this feature needed?

## Proposed Solution
How should this feature work?

## Alternatives Considered
Other approaches considered

## Additional Context
Any other relevant information
```

## 🏗️ Architecture Guidelines

### Package Structure

```
go-chatbot/
├── cmd/                    # Application entry points
│   └── server/
├── internal/              # Private application code
│   ├── config/           # Configuration management
│   ├── handlers/         # HTTP handlers
│   ├── middleware/       # HTTP middleware
│   └── services/         # Business logic
├── pkg/                  # Public library code
│   ├── models/          # AI model providers
│   ├── database/        # Database operations
│   ├── embeddings/      # Vector embeddings
│   └── streaming/       # Streaming support
├── web/                  # Static assets
├── docs/                 # Documentation
└── scripts/              # Build and deployment scripts
```

### Design Principles

1. **Separation of Concerns**: Clear boundaries between packages
2. **Dependency Injection**: Use interfaces for testability
3. **Error Handling**: Explicit error handling with context
4. **Configuration**: Environment-based configuration
5. **Logging**: Structured logging throughout

### Adding New AI Providers

To add a new AI provider:

1. **Implement the Provider interface**:
   ```go
   type Provider interface {
       Ask(ctx context.Context, messages []Message) (string, error)
       AskStream(ctx context.Context, messages []Message) (<-chan string, error)
       Health(ctx context.Context) error
   }
   ```

2. **Add configuration struct**
3. **Implement comprehensive tests**
4. **Update documentation**
5. **Add to provider registry**

## 🔒 Security Guidelines

### Security Best Practices

- **Input validation**: Validate all user inputs
- **Output sanitization**: Sanitize outputs appropriately
- **Rate limiting**: Implement appropriate rate limits
- **Authentication**: Secure API endpoints
- **Secrets management**: Never commit secrets
- **Dependencies**: Keep dependencies updated

### Reporting Security Issues

**DO NOT** create public issues for security vulnerabilities.

Instead:
1. Email security issues to: security@example.com
2. Include detailed description
3. Provide reproduction steps
4. Allow time for fix before disclosure

## 📊 Performance Guidelines

### Performance Best Practices

- **Connection pooling**: Reuse database connections
- **Caching**: Cache frequently accessed data
- **Memory management**: Avoid memory leaks
- **Goroutine management**: Proper goroutine lifecycle
- **Profiling**: Use pprof for performance analysis

### Benchmarking

Include benchmarks for performance-critical code:

```go
func BenchmarkProcessChat(b *testing.B) {
    chatbot := setupChatbot()
    req := ChatRequest{Message: "test"}

    b.ResetTimer()
    for i := 0; i < b.N; i++ {
        _, err := chatbot.ProcessChat(context.Background(), req)
        if err != nil {
            b.Fatal(err)
        }
    }
}
```

## 🎉 Recognition

### Contributors

We appreciate all contributions! Contributors will be recognized in:

- Project README
- Release notes
- Annual contributor highlights

### Types of Contributions

All contributions are valued:

- **Code contributions**: Features, bug fixes, optimizations
- **Documentation**: Wiki updates, code comments, examples
- **Testing**: Bug reports, test improvements, edge cases
- **Community**: Answering questions, code reviews, mentoring

## 📞 Getting Help

### Communication Channels

- **GitHub Issues**: Bug reports and feature requests
- **Discussions**: General questions and ideas
- **Discord/Slack**: Real-time chat (if available)

### Maintainer Response Times

- **Bug reports**: 48-72 hours
- **Pull requests**: 3-5 business days
- **Feature requests**: 1-2 weeks

### Questions?

Don't hesitate to ask questions! We're here to help:

- Create a GitHub Discussion for general questions
- Comment on issues for specific problems
- Reach out to maintainers for guidance

---

**Thank you for contributing to go-chatbot!** 🚀

Every contribution, no matter how small, helps make this project better for everyone.

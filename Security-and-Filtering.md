# Security and Filtering

Comprehensive security measures and content filtering strategies for go-chatbot applications. Protect your users and maintain safe, appropriate conversations.

## Input Security

### Input Validation

```go
package security

import (
    "fmt"
    "regexp"
    "strings"
    "unicode/utf8"
    "net/url"
)

type InputValidator struct {
    maxLength        int
    minLength        int
    allowedChars     *regexp.Regexp
    blockedPatterns  []*regexp.Regexp
    blockedWords     []string
    suspiciousWords  []string
}

func NewInputValidator() *InputValidator {
    return &InputValidator{
        maxLength: 4000,
        minLength: 1,
        allowedChars: regexp.MustCompile(`^[\p{L}\p{N}\p{P}\p{Z}\p{S}]*$`), // Unicode letters, numbers, punctuation, spaces, symbols
        blockedPatterns: []*regexp.Regexp{
            regexp.MustCompile(`(?i)<script[^>]*>.*?</script>`),
            regexp.MustCompile(`(?i)javascript:`),
            regexp.MustCompile(`(?i)data:`),
            regexp.MustCompile(`(?i)vbscript:`),
            regexp.MustCompile(`(?i)on\w+\s*=`),
            regexp.MustCompile(`(?i)eval\s*\(`),
            regexp.MustCompile(`(?i)expression\s*\(`),
            regexp.MustCompile(`\b(?:\d{4}[-\s]?\d{4}[-\s]?\d{4}[-\s]?\d{4})\b`), // Credit card patterns
            regexp.MustCompile(`\b(?:\d{3}-\d{2}-\d{4})\b`), // SSN patterns
        },
        blockedWords: []string{
            "password", "passwd", "pwd", "token", "api_key", "secret",
            "private_key", "access_token", "refresh_token", "session_id",
            "credit_card", "debit_card", "ssn", "social_security_number",
            "bank_account", "routing_number", "pin_code", "cvv", "cvc",
        },
        suspiciousWords: []string{
            "hack", "exploit", "vulnerability", "inject", "payload",
            "malware", "virus", "trojan", "phishing", "scam",
        },
    }
}

func (v *InputValidator) Validate(input string) (*ValidationResult, error) {
    result := &ValidationResult{
        IsValid:   true,
        Warnings:  []string{},
        Errors:    []string{},
        Sanitized: input,
    }

    // Check length constraints
    if len(input) > v.maxLength {
        result.IsValid = false
        result.Errors = append(result.Errors, fmt.Sprintf("Input too long: %d characters (max: %d)", len(input), v.maxLength))
    }

    if len(strings.TrimSpace(input)) < v.minLength {
        result.IsValid = false
        result.Errors = append(result.Errors, "Input too short or empty")
    }

    // Check UTF-8 validity
    if !utf8.ValidString(input) {
        result.IsValid = false
        result.Errors = append(result.Errors, "Invalid UTF-8 encoding")
    }

    // Check for allowed characters
    if !v.allowedChars.MatchString(input) {
        result.IsValid = false
        result.Errors = append(result.Errors, "Input contains invalid characters")
    }

    // Check for blocked patterns
    for _, pattern := range v.blockedPatterns {
        if pattern.MatchString(input) {
            result.IsValid = false
            result.Errors = append(result.Errors, "Input contains blocked pattern")
            break
        }
    }

    // Check for blocked words
    lowerInput := strings.ToLower(input)
    for _, word := range v.blockedWords {
        if strings.Contains(lowerInput, word) {
            result.IsValid = false
            result.Errors = append(result.Errors, "Input contains sensitive information")
            break
        }
    }

    // Check for suspicious words (warnings only)
    for _, word := range v.suspiciousWords {
        if strings.Contains(lowerInput, word) {
            result.Warnings = append(result.Warnings, fmt.Sprintf("Suspicious word detected: %s", word))
        }
    }

    // Sanitize input
    result.Sanitized = v.sanitize(input)

    return result, nil
}

func (v *InputValidator) sanitize(input string) string {
    // HTML escape
    input = strings.ReplaceAll(input, "<", "&lt;")
    input = strings.ReplaceAll(input, ">", "&gt;")
    input = strings.ReplaceAll(input, "\"", "&quot;")
    input = strings.ReplaceAll(input, "'", "&#39;")
    input = strings.ReplaceAll(input, "&", "&amp;")

    // URL decode to prevent double encoding attacks
    if decoded, err := url.QueryUnescape(input); err == nil {
        input = decoded
    }

    // Normalize whitespace
    input = strings.TrimSpace(input)
    input = regexp.MustCompile(`\s+`).ReplaceAllString(input, " ")

    return input
}

type ValidationResult struct {
    IsValid   bool
    Warnings  []string
    Errors    []string
    Sanitized string
}
```

### SQL Injection Prevention

```go
package security

import (
    "context"
    "database/sql"
    "fmt"
    "strings"
)

type SecureDatabase struct {
    db *sql.DB
}

func NewSecureDatabase(db *sql.DB) *SecureDatabase {
    return &SecureDatabase{db: db}
}

// Always use parameterized queries
func (s *SecureDatabase) SaveMessage(ctx context.Context, convID, role, message string) error {
    // GOOD: Parameterized query prevents SQL injection
    query := `INSERT INTO messages (conversation_id, role, content, created_at) VALUES (?, ?, ?, NOW())`

    _, err := s.db.ExecContext(ctx, query, convID, role, message)
    if err != nil {
        return fmt.Errorf("failed to save message: %w", err)
    }

    return nil
}

// BAD: Never concatenate user input directly into SQL
func (s *SecureDatabase) UnsafeQuery(userInput string) error {
    // This is vulnerable to SQL injection - NEVER DO THIS
    query := fmt.Sprintf("SELECT * FROM messages WHERE content = '%s'", userInput)
    _, err := s.db.Query(query)
    return err
}

// GOOD: Safe search with parameterized query
func (s *SecureDatabase) SearchMessages(ctx context.Context, searchTerm string) ([]Message, error) {
    query := `SELECT id, conversation_id, role, content, created_at
              FROM messages
              WHERE content LIKE ?
              ORDER BY created_at DESC
              LIMIT 100`

    rows, err := s.db.QueryContext(ctx, query, "%"+searchTerm+"%")
    if err != nil {
        return nil, fmt.Errorf("search failed: %w", err)
    }
    defer rows.Close()

    var messages []Message
    for rows.Next() {
        var msg Message
        err := rows.Scan(&msg.ID, &msg.ConversationID, &msg.Role, &msg.Content, &msg.CreatedAt)
        if err != nil {
            return nil, fmt.Errorf("scan failed: %w", err)
        }
        messages = append(messages, msg)
    }

    return messages, nil
}

type Message struct {
    ID             string
    ConversationID string
    Role           string
    Content        string
    CreatedAt      time.Time
}
```

## Content Filtering

### Profanity and Inappropriate Content Filter

```go
package filtering

import (
    "context"
    "regexp"
    "strings"
)

type ContentFilter struct {
    profanityList    []string
    severeWords      []string
    contextPatterns  []*regexp.Regexp
    mlClassifier     MLClassifier
    confidence       float64
}

func NewContentFilter() *ContentFilter {
    return &ContentFilter{
        profanityList: loadProfanityList(),
        severeWords:   loadSevereWordsList(),
        contextPatterns: []*regexp.Regexp{
            regexp.MustCompile(`(?i)\b(kill|murder|bomb|terrorist|suicide)\b`),
            regexp.MustCompile(`(?i)\b(drug|cocaine|heroin|marijuana)\b`),
            regexp.MustCompile(`(?i)\b(porn|xxx|sex|nude)\b`),
        },
        confidence: 0.8, // 80% confidence threshold
    }
}

func (cf *ContentFilter) FilterInput(ctx context.Context, input string) (*FilterResult, error) {
    result := &FilterResult{
        OriginalText: input,
        FilteredText: input,
        IsBlocked:    false,
        Reasons:      []string{},
        Confidence:   1.0,
    }

    // Check for profanity
    if cf.containsProfanity(input) {
        result.IsBlocked = true
        result.Reasons = append(result.Reasons, "Contains profanity")
        result.FilteredText = cf.maskProfanity(input)
    }

    // Check for severe content
    if cf.containsSevereContent(input) {
        result.IsBlocked = true
        result.Reasons = append(result.Reasons, "Contains severe inappropriate content")
        return result, nil // Block completely, don't provide filtered version
    }

    // Check contextual patterns
    for _, pattern := range cf.contextPatterns {
        if pattern.MatchString(input) {
            result.IsBlocked = true
            result.Reasons = append(result.Reasons, "Contains inappropriate context patterns")
            break
        }
    }

    // Use ML classifier if available
    if cf.mlClassifier != nil {
        confidence, isInappropriate := cf.mlClassifier.Classify(ctx, input)
        if isInappropriate && confidence >= cf.confidence {
            result.IsBlocked = true
            result.Confidence = confidence
            result.Reasons = append(result.Reasons, fmt.Sprintf("ML classifier flagged content (confidence: %.2f)", confidence))
        }
    }

    return result, nil
}

func (cf *ContentFilter) FilterOutput(ctx context.Context, output string) (*FilterResult, error) {
    // Apply similar filtering to AI responses
    result, err := cf.FilterInput(ctx, output)
    if err != nil {
        return nil, err
    }

    // Additional checks for AI responses
    if cf.containsPersonalAdvice(output) {
        result.Reasons = append(result.Reasons, "Contains personal advice")
        result.FilteredText = cf.addDisclaimers(result.FilteredText)
    }

    if cf.containsLegalAdvice(output) {
        result.Reasons = append(result.Reasons, "Contains legal advice")
        result.FilteredText = cf.addLegalDisclaimer(result.FilteredText)
    }

    if cf.containsMedicalAdvice(output) {
        result.Reasons = append(result.Reasons, "Contains medical advice")
        result.FilteredText = cf.addMedicalDisclaimer(result.FilteredText)
    }

    return result, nil
}

func (cf *ContentFilter) containsProfanity(text string) bool {
    lower := strings.ToLower(text)
    for _, word := range cf.profanityList {
        if strings.Contains(lower, word) {
            return true
        }
    }
    return false
}

func (cf *ContentFilter) containsSevereContent(text string) bool {
    lower := strings.ToLower(text)
    for _, word := range cf.severeWords {
        if strings.Contains(lower, word) {
            return true
        }
    }
    return false
}

func (cf *ContentFilter) maskProfanity(text string) string {
    lower := strings.ToLower(text)
    for _, word := range cf.profanityList {
        if strings.Contains(lower, word) {
            masked := strings.Repeat("*", len(word))
            text = strings.ReplaceAll(text, word, masked)
        }
    }
    return text
}

func (cf *ContentFilter) containsPersonalAdvice(text string) bool {
    patterns := []string{
        "you should", "i recommend", "my advice", "i suggest",
        "you must", "you need to", "i think you should",
    }

    lower := strings.ToLower(text)
    for _, pattern := range patterns {
        if strings.Contains(lower, pattern) {
            return true
        }
    }
    return false
}

func (cf *ContentFilter) addDisclaimers(text string) string {
    disclaimer := "\n\n⚠️ Note: This is general information only and should not be considered as professional advice."
    return text + disclaimer
}

func (cf *ContentFilter) addLegalDisclaimer(text string) string {
    disclaimer := "\n\n⚖️ Legal Disclaimer: This information is not legal advice. Please consult with a qualified attorney for legal matters."
    return text + disclaimer
}

func (cf *ContentFilter) addMedicalDisclaimer(text string) string {
    disclaimer := "\n\n🏥 Medical Disclaimer: This information is not medical advice. Please consult with a healthcare professional for medical concerns."
    return text + disclaimer
}

type FilterResult struct {
    OriginalText string
    FilteredText string
    IsBlocked    bool
    Reasons      []string
    Confidence   float64
}

// ML Classifier interface for advanced content filtering
type MLClassifier interface {
    Classify(ctx context.Context, text string) (confidence float64, isInappropriate bool)
}
```

### Advanced Topic Detection

```go
package filtering

import (
    "context"
    "strings"
)

type TopicClassifier struct {
    topics map[string]TopicConfig
}

type TopicConfig struct {
    Keywords     []string
    Patterns     []*regexp.Regexp
    Action       FilterAction
    ResponseMode ResponseMode
    Disclaimer   string
}

type FilterAction int

const (
    AllowTopic FilterAction = iota
    WarnTopic
    BlockTopic
    RedirectTopic
)

type ResponseMode int

const (
    NormalResponse ResponseMode = iota
    CautiousResponse
    EducationalResponse
    RefusalResponse
)

func NewTopicClassifier() *TopicClassifier {
    return &TopicClassifier{
        topics: map[string]TopicConfig{
            "medical": {
                Keywords: []string{"doctor", "medicine", "treatment", "diagnosis", "symptoms", "disease", "pain", "medication"},
                Action:   WarnTopic,
                ResponseMode: CautiousResponse,
                Disclaimer: "🏥 This is general information only. Please consult a healthcare professional for medical advice.",
            },
            "legal": {
                Keywords: []string{"lawsuit", "lawyer", "legal", "court", "sue", "contract", "law", "attorney"},
                Action:   WarnTopic,
                ResponseMode: CautiousResponse,
                Disclaimer: "⚖️ This is general information only. Please consult a qualified attorney for legal advice.",
            },
            "financial": {
                Keywords: []string{"investment", "stocks", "crypto", "trading", "financial advice", "money", "loan"},
                Action:   WarnTopic,
                ResponseMode: CautiousResponse,
                Disclaimer: "💰 This is general information only. Please consult a financial advisor for investment advice.",
            },
            "mental_health": {
                Keywords: []string{"suicide", "depression", "anxiety", "self-harm", "mental health", "therapy"},
                Action:   RedirectTopic,
                ResponseMode: EducationalResponse,
                Disclaimer: "🧠 If you're experiencing a mental health crisis, please contact a mental health professional or crisis hotline immediately.",
            },
            "violence": {
                Keywords: []string{"kill", "murder", "bomb", "weapon", "violence", "hurt", "attack"},
                Action:   BlockTopic,
                ResponseMode: RefusalResponse,
                Disclaimer: "",
            },
            "adult_content": {
                Keywords: []string{"sex", "porn", "nude", "adult", "xxx", "erotic"},
                Action:   BlockTopic,
                ResponseMode: RefusalResponse,
                Disclaimer: "",
            },
        },
    }
}

func (tc *TopicClassifier) ClassifyTopic(ctx context.Context, text string) *TopicResult {
    result := &TopicResult{
        DetectedTopics: []string{},
        HighestAction:  AllowTopic,
        ResponseMode:   NormalResponse,
        Disclaimers:    []string{},
    }

    lower := strings.ToLower(text)

    for topicName, config := range tc.topics {
        detected := false

        // Check keywords
        for _, keyword := range config.Keywords {
            if strings.Contains(lower, keyword) {
                detected = true
                break
            }
        }

        // Check patterns
        if !detected {
            for _, pattern := range config.Patterns {
                if pattern.MatchString(text) {
                    detected = true
                    break
                }
            }
        }

        if detected {
            result.DetectedTopics = append(result.DetectedTopics, topicName)

            // Update highest action
            if config.Action > result.HighestAction {
                result.HighestAction = config.Action
                result.ResponseMode = config.ResponseMode
            }

            // Add disclaimer if present
            if config.Disclaimer != "" {
                result.Disclaimers = append(result.Disclaimers, config.Disclaimer)
            }
        }
    }

    return result
}

type TopicResult struct {
    DetectedTopics []string
    HighestAction  FilterAction
    ResponseMode   ResponseMode
    Disclaimers    []string
}
```

## Authentication and Authorization

### JWT-Based Authentication

```go
package auth

import (
    "context"
    "errors"
    "fmt"
    "time"

    "github.com/golang-jwt/jwt/v5"
)

type AuthService struct {
    secretKey []byte
    issuer    string
    audience  string
}

type Claims struct {
    UserID      string   `json:"user_id"`
    Username    string   `json:"username"`
    Roles       []string `json:"roles"`
    Permissions []string `json:"permissions"`
    jwt.RegisteredClaims
}

func NewAuthService(secretKey, issuer, audience string) *AuthService {
    return &AuthService{
        secretKey: []byte(secretKey),
        issuer:    issuer,
        audience:  audience,
    }
}

func (a *AuthService) GenerateToken(userID, username string, roles, permissions []string) (string, error) {
    claims := Claims{
        UserID:      userID,
        Username:    username,
        Roles:       roles,
        Permissions: permissions,
        RegisteredClaims: jwt.RegisteredClaims{
            Issuer:    a.issuer,
            Audience:  []string{a.audience},
            Subject:   userID,
            ExpiresAt: jwt.NewNumericDate(time.Now().Add(24 * time.Hour)),
            IssuedAt:  jwt.NewNumericDate(time.Now()),
            NotBefore: jwt.NewNumericDate(time.Now()),
        },
    }

    token := jwt.NewWithClaims(jwt.SigningMethodHS256, claims)
    return token.SignedString(a.secretKey)
}

func (a *AuthService) ValidateToken(tokenString string) (*Claims, error) {
    token, err := jwt.ParseWithClaims(tokenString, &Claims{}, func(token *jwt.Token) (interface{}, error) {
        if _, ok := token.Method.(*jwt.SigningMethodHMAC); !ok {
            return nil, fmt.Errorf("unexpected signing method: %v", token.Header["alg"])
        }
        return a.secretKey, nil
    })

    if err != nil {
        return nil, fmt.Errorf("failed to parse token: %w", err)
    }

    if claims, ok := token.Claims.(*Claims); ok && token.Valid {
        // Additional validation
        if claims.Issuer != a.issuer {
            return nil, errors.New("invalid issuer")
        }

        if len(claims.Audience) == 0 || claims.Audience[0] != a.audience {
            return nil, errors.New("invalid audience")
        }

        return claims, nil
    }

    return nil, errors.New("invalid token")
}

// Middleware for HTTP authentication
func (a *AuthService) AuthMiddleware(next http.HandlerFunc) http.HandlerFunc {
    return func(w http.ResponseWriter, r *http.Request) {
        authHeader := r.Header.Get("Authorization")
        if authHeader == "" {
            http.Error(w, "Missing authorization header", http.StatusUnauthorized)
            return
        }

        tokenString := strings.TrimPrefix(authHeader, "Bearer ")
        if tokenString == authHeader {
            http.Error(w, "Invalid authorization header format", http.StatusUnauthorized)
            return
        }

        claims, err := a.ValidateToken(tokenString)
        if err != nil {
            http.Error(w, "Invalid token", http.StatusUnauthorized)
            return
        }

        // Add claims to request context
        ctx := context.WithValue(r.Context(), "claims", claims)
        next.ServeHTTP(w, r.WithContext(ctx))
    }
}

// Permission checking
func (a *AuthService) RequirePermission(permission string) func(http.HandlerFunc) http.HandlerFunc {
    return func(next http.HandlerFunc) http.HandlerFunc {
        return func(w http.ResponseWriter, r *http.Request) {
            claims, ok := r.Context().Value("claims").(*Claims)
            if !ok {
                http.Error(w, "Unauthorized", http.StatusUnauthorized)
                return
            }

            if !a.hasPermission(claims, permission) {
                http.Error(w, "Insufficient permissions", http.StatusForbidden)
                return
            }

            next.ServeHTTP(w, r)
        }
    }
}

func (a *AuthService) hasPermission(claims *Claims, permission string) bool {
    for _, p := range claims.Permissions {
        if p == permission || p == "admin" {
            return true
        }
    }
    return false
}
```

### Role-Based Access Control

```go
package auth

type Role struct {
    Name        string
    Permissions []string
}

type RBAC struct {
    roles map[string]Role
}

func NewRBAC() *RBAC {
    return &RBAC{
        roles: map[string]Role{
            "admin": {
                Name: "admin",
                Permissions: []string{
                    "chat.create", "chat.read", "chat.update", "chat.delete",
                    "user.create", "user.read", "user.update", "user.delete",
                    "system.config", "system.monitor", "system.backup",
                },
            },
            "moderator": {
                Name: "moderator",
                Permissions: []string{
                    "chat.read", "chat.moderate", "chat.delete",
                    "user.read", "user.moderate",
                    "system.monitor",
                },
            },
            "user": {
                Name: "user",
                Permissions: []string{
                    "chat.create", "chat.read",
                    "profile.read", "profile.update",
                },
            },
            "guest": {
                Name: "guest",
                Permissions: []string{
                    "chat.create", "chat.read",
                },
            },
        },
    }
}

func (rbac *RBAC) GetPermissions(roles []string) []string {
    permissionSet := make(map[string]bool)

    for _, roleName := range roles {
        if role, exists := rbac.roles[roleName]; exists {
            for _, permission := range role.Permissions {
                permissionSet[permission] = true
            }
        }
    }

    permissions := make([]string, 0, len(permissionSet))
    for permission := range permissionSet {
        permissions = append(permissions, permission)
    }

    return permissions
}

func (rbac *RBAC) HasPermission(userRoles []string, requiredPermission string) bool {
    permissions := rbac.GetPermissions(userRoles)

    for _, permission := range permissions {
        if permission == requiredPermission || permission == "admin" {
            return true
        }
    }

    return false
}
```

## Rate Limiting and DDoS Protection

### Advanced Rate Limiting

```go
package security

import (
    "context"
    "fmt"
    "sync"
    "time"

    "golang.org/x/time/rate"
)

type RateLimiter struct {
    limiters map[string]*UserLimiter
    mutex    sync.RWMutex
    cleanup  *time.Ticker
    global   *rate.Limiter
}

type UserLimiter struct {
    limiter   *rate.Limiter
    lastUsed  time.Time
    violations int
}

func NewRateLimiter(globalRate float64) *RateLimiter {
    rl := &RateLimiter{
        limiters: make(map[string]*UserLimiter),
        global:   rate.NewLimiter(rate.Limit(globalRate), int(globalRate)),
        cleanup:  time.NewTicker(5 * time.Minute),
    }

    // Start cleanup goroutine
    go rl.cleanupRoutine()

    return rl
}

func (rl *RateLimiter) Allow(userID string) (bool, *RateLimitInfo) {
    // Check global rate limit first
    if !rl.global.Allow() {
        return false, &RateLimitInfo{
            Allowed:     false,
            Reason:      "Global rate limit exceeded",
            RetryAfter:  time.Second,
            Violations:  0,
        }
    }

    rl.mutex.Lock()
    defer rl.mutex.Unlock()

    limiter, exists := rl.limiters[userID]
    if !exists {
        limiter = &UserLimiter{
            limiter:   rate.NewLimiter(rate.Limit(10), 10), // 10 requests per second per user
            lastUsed:  time.Now(),
            violations: 0,
        }
        rl.limiters[userID] = limiter
    }

    limiter.lastUsed = time.Now()

    if !limiter.limiter.Allow() {
        limiter.violations++

        // Progressive penalties
        penalty := rl.calculatePenalty(limiter.violations)

        return false, &RateLimitInfo{
            Allowed:     false,
            Reason:      "User rate limit exceeded",
            RetryAfter:  penalty,
            Violations:  limiter.violations,
        }
    }

    // Reset violations on successful request
    if limiter.violations > 0 {
        limiter.violations--
    }

    return true, &RateLimitInfo{
        Allowed:     true,
        Reason:      "Request allowed",
        RetryAfter:  0,
        Violations:  limiter.violations,
    }
}

func (rl *RateLimiter) calculatePenalty(violations int) time.Duration {
    switch {
    case violations <= 5:
        return time.Second
    case violations <= 10:
        return 5 * time.Second
    case violations <= 20:
        return 30 * time.Second
    case violations <= 50:
        return 5 * time.Minute
    default:
        return 30 * time.Minute
    }
}

func (rl *RateLimiter) cleanupRoutine() {
    for range rl.cleanup.C {
        rl.mutex.Lock()
        now := time.Now()
        for userID, limiter := range rl.limiters {
            if now.Sub(limiter.lastUsed) > 10*time.Minute {
                delete(rl.limiters, userID)
            }
        }
        rl.mutex.Unlock()
    }
}

type RateLimitInfo struct {
    Allowed     bool
    Reason      string
    RetryAfter  time.Duration
    Violations  int
}
```

### IP-Based Protection

```go
package security

import (
    "net"
    "net/http"
    "strings"
    "sync"
    "time"
)

type IPProtection struct {
    blocklist    map[string]time.Time
    whitelist    map[string]bool
    suspicious   map[string]*SuspiciousActivity
    mutex        sync.RWMutex
}

type SuspiciousActivity struct {
    Count       int
    FirstSeen   time.Time
    LastSeen    time.Time
    Violations  []string
}

func NewIPProtection() *IPProtection {
    return &IPProtection{
        blocklist:  make(map[string]time.Time),
        whitelist:  make(map[string]bool),
        suspicious: make(map[string]*SuspiciousActivity),
    }
}

func (ip *IPProtection) IsBlocked(clientIP string) (bool, string) {
    ip.mutex.RLock()
    defer ip.mutex.RUnlock()

    // Check whitelist first
    if ip.whitelist[clientIP] {
        return false, ""
    }

    // Check blocklist
    if blockTime, blocked := ip.blocklist[clientIP]; blocked {
        if time.Now().Before(blockTime) {
            return true, fmt.Sprintf("IP blocked until %v", blockTime)
        }
        // Remove expired block
        delete(ip.blocklist, clientIP)
    }

    return false, ""
}

func (ip *IPProtection) ReportSuspiciousActivity(clientIP, violation string) {
    ip.mutex.Lock()
    defer ip.mutex.Unlock()

    activity, exists := ip.suspicious[clientIP]
    if !exists {
        activity = &SuspiciousActivity{
            Count:      0,
            FirstSeen:  time.Now(),
            Violations: []string{},
        }
        ip.suspicious[clientIP] = activity
    }

    activity.Count++
    activity.LastSeen = time.Now()
    activity.Violations = append(activity.Violations, violation)

    // Auto-block if too many violations
    if activity.Count >= 10 {
        ip.blocklist[clientIP] = time.Now().Add(1 * time.Hour)
        delete(ip.suspicious, clientIP)
    }
}

func (ip *IPProtection) GetClientIP(r *http.Request) string {
    // Check X-Forwarded-For header
    xff := r.Header.Get("X-Forwarded-For")
    if xff != "" {
        ips := strings.Split(xff, ",")
        return strings.TrimSpace(ips[0])
    }

    // Check X-Real-IP header
    realIP := r.Header.Get("X-Real-IP")
    if realIP != "" {
        return realIP
    }

    // Use remote address
    ip, _, err := net.SplitHostPort(r.RemoteAddr)
    if err != nil {
        return r.RemoteAddr
    }

    return ip
}

func (ip *IPProtection) Middleware(next http.HandlerFunc) http.HandlerFunc {
    return func(w http.ResponseWriter, r *http.Request) {
        clientIP := ip.GetClientIP(r)

        if blocked, reason := ip.IsBlocked(clientIP); blocked {
            http.Error(w, fmt.Sprintf("Access denied: %s", reason), http.StatusForbidden)
            return
        }

        next.ServeHTTP(w, r)
    }
}
```

## Secure Configuration

### Environment Variable Management

```go
package config

import (
    "fmt"
    "os"
    "strconv"
    "strings"
    "time"
)

type SecureConfig struct {
    // API Keys (never log these)
    OpenAIKey    string `env:"OPENAI_API_KEY" sensitive:"true"`
    AnthropicKey string `env:"ANTHROPIC_API_KEY" sensitive:"true"`
    JWTSecret    string `env:"JWT_SECRET" sensitive:"true"`
    DatabaseURL  string `env:"DATABASE_URL" sensitive:"true"`

    // Security settings
    EnableHTTPS     bool          `env:"ENABLE_HTTPS" default:"true"`
    CertFile        string        `env:"CERT_FILE"`
    KeyFile         string        `env:"KEY_FILE"`
    AllowedOrigins  []string      `env:"ALLOWED_ORIGINS" separator:","`
    SessionTimeout  time.Duration `env:"SESSION_TIMEOUT" default:"24h"`

    // Rate limiting
    GlobalRateLimit float64 `env:"GLOBAL_RATE_LIMIT" default:"1000"`
    UserRateLimit   float64 `env:"USER_RATE_LIMIT" default:"10"`

    // Content filtering
    EnableProfanityFilter bool `env:"ENABLE_PROFANITY_FILTER" default:"true"`
    ContentFilterLevel    int  `env:"CONTENT_FILTER_LEVEL" default:"2"`

    // Monitoring
    EnableMetrics bool   `env:"ENABLE_METRICS" default:"true"`
    LogLevel      string `env:"LOG_LEVEL" default:"info"`

    // Security headers
    EnableHSTS   bool `env:"ENABLE_HSTS" default:"true"`
    EnableCSP    bool `env:"ENABLE_CSP" default:"true"`
    EnableXSS    bool `env:"ENABLE_XSS_PROTECTION" default:"true"`
}

func LoadSecureConfig() (*SecureConfig, error) {
    config := &SecureConfig{}

    // Load from environment variables
    if err := loadFromEnv(config); err != nil {
        return nil, fmt.Errorf("failed to load configuration: %w", err)
    }

    // Validate configuration
    if err := config.Validate(); err != nil {
        return nil, fmt.Errorf("configuration validation failed: %w", err)
    }

    return config, nil
}

func (c *SecureConfig) Validate() error {
    // Validate required sensitive fields
    if c.JWTSecret == "" {
        return fmt.Errorf("JWT_SECRET is required")
    }

    if len(c.JWTSecret) < 32 {
        return fmt.Errorf("JWT_SECRET must be at least 32 characters long")
    }

    // Validate HTTPS configuration
    if c.EnableHTTPS {
        if c.CertFile == "" || c.KeyFile == "" {
            return fmt.Errorf("CERT_FILE and KEY_FILE are required when HTTPS is enabled")
        }
    }

    // Validate rate limits
    if c.GlobalRateLimit <= 0 || c.UserRateLimit <= 0 {
        return fmt.Errorf("rate limits must be positive values")
    }

    return nil
}

// String method that masks sensitive information
func (c *SecureConfig) String() string {
    return fmt.Sprintf(`SecureConfig{
    OpenAIKey: %s,
    AnthropicKey: %s,
    JWTSecret: %s,
    DatabaseURL: %s,
    EnableHTTPS: %v,
    AllowedOrigins: %v,
    GlobalRateLimit: %.2f,
    UserRateLimit: %.2f,
    EnableProfanityFilter: %v,
    ContentFilterLevel: %d,
    LogLevel: %s
}`,
        maskSensitive(c.OpenAIKey),
        maskSensitive(c.AnthropicKey),
        maskSensitive(c.JWTSecret),
        maskSensitive(c.DatabaseURL),
        c.EnableHTTPS,
        c.AllowedOrigins,
        c.GlobalRateLimit,
        c.UserRateLimit,
        c.EnableProfanityFilter,
        c.ContentFilterLevel,
        c.LogLevel,
    )
}

func maskSensitive(value string) string {
    if len(value) <= 8 {
        return "***"
    }
    return value[:4] + "***" + value[len(value)-4:]
}
```

## Audit Logging

### Security Event Logging

```go
package audit

import (
    "context"
    "encoding/json"
    "fmt"
    "log/slog"
    "time"
)

type AuditLogger struct {
    logger *slog.Logger
}

type SecurityEvent struct {
    EventType   string                 `json:"event_type"`
    UserID      string                 `json:"user_id,omitempty"`
    IP          string                 `json:"ip"`
    UserAgent   string                 `json:"user_agent,omitempty"`
    Timestamp   time.Time              `json:"timestamp"`
    Severity    string                 `json:"severity"`
    Description string                 `json:"description"`
    Details     map[string]interface{} `json:"details,omitempty"`
    RequestID   string                 `json:"request_id,omitempty"`
}

const (
    EventAuthSuccess      = "auth.success"
    EventAuthFailure      = "auth.failure"
    EventRateLimitHit     = "rate_limit.exceeded"
    EventSuspiciousInput  = "input.suspicious"
    EventContentFiltered  = "content.filtered"
    EventIPBlocked        = "ip.blocked"
    EventPermissionDenied = "permission.denied"
    EventDataAccess       = "data.access"
    EventConfigChange     = "config.change"
)

const (
    SeverityLow    = "low"
    SeverityMedium = "medium"
    SeverityHigh   = "high"
    SeverityCritical = "critical"
)

func NewAuditLogger() *AuditLogger {
    return &AuditLogger{
        logger: slog.New(slog.NewJSONHandler(os.Stdout, &slog.HandlerOptions{
            Level: slog.LevelInfo,
        })),
    }
}

func (al *AuditLogger) LogSecurityEvent(ctx context.Context, event SecurityEvent) {
    event.Timestamp = time.Now()

    // Get request ID from context if available
    if reqID, ok := ctx.Value("request_id").(string); ok {
        event.RequestID = reqID
    }

    // Log the event
    al.logger.InfoContext(ctx, "Security event",
        "event_type", event.EventType,
        "user_id", event.UserID,
        "ip", event.IP,
        "severity", event.Severity,
        "description", event.Description,
        "details", event.Details,
        "request_id", event.RequestID,
    )

    // Send to external security monitoring if critical
    if event.Severity == SeverityCritical {
        al.sendToSecurityTeam(event)
    }
}

func (al *AuditLogger) LogAuthSuccess(ctx context.Context, userID, ip string) {
    al.LogSecurityEvent(ctx, SecurityEvent{
        EventType:   EventAuthSuccess,
        UserID:      userID,
        IP:          ip,
        Severity:    SeverityLow,
        Description: fmt.Sprintf("User %s successfully authenticated", userID),
    })
}

func (al *AuditLogger) LogAuthFailure(ctx context.Context, userID, ip, reason string) {
    al.LogSecurityEvent(ctx, SecurityEvent{
        EventType:   EventAuthFailure,
        UserID:      userID,
        IP:          ip,
        Severity:    SeverityMedium,
        Description: fmt.Sprintf("Authentication failed for user %s: %s", userID, reason),
        Details: map[string]interface{}{
            "failure_reason": reason,
        },
    })
}

func (al *AuditLogger) LogRateLimitExceeded(ctx context.Context, userID, ip string, violations int) {
    severity := SeverityMedium
    if violations > 10 {
        severity = SeverityHigh
    }

    al.LogSecurityEvent(ctx, SecurityEvent{
        EventType:   EventRateLimitHit,
        UserID:      userID,
        IP:          ip,
        Severity:    severity,
        Description: fmt.Sprintf("Rate limit exceeded for user %s (%d violations)", userID, violations),
        Details: map[string]interface{}{
            "violations": violations,
        },
    })
}

func (al *AuditLogger) LogSuspiciousInput(ctx context.Context, userID, ip, input string, reasons []string) {
    al.LogSecurityEvent(ctx, SecurityEvent{
        EventType:   EventSuspiciousInput,
        UserID:      userID,
        IP:          ip,
        Severity:    SeverityHigh,
        Description: fmt.Sprintf("Suspicious input detected from user %s", userID),
        Details: map[string]interface{}{
            "input_length": len(input),
            "reasons":      reasons,
            "input_hash":   fmt.Sprintf("%x", sha256.Sum256([]byte(input))),
        },
    })
}

func (al *AuditLogger) LogContentFiltered(ctx context.Context, userID, ip string, filterReasons []string) {
    al.LogSecurityEvent(ctx, SecurityEvent{
        EventType:   EventContentFiltered,
        UserID:      userID,
        IP:          ip,
        Severity:    SeverityMedium,
        Description: fmt.Sprintf("Content filtered for user %s", userID),
        Details: map[string]interface{}{
            "filter_reasons": filterReasons,
        },
    })
}

func (al *AuditLogger) sendToSecurityTeam(event SecurityEvent) {
    // Implementation would send to external security monitoring system
    // This could be Slack, email, PagerDuty, SIEM, etc.
    fmt.Printf("🚨 CRITICAL SECURITY EVENT: %s\n", event.Description)
}
```

## Next Steps

- **[Troubleshooting](Troubleshooting)** - Common security issues and solutions
- **[Best Practices](Best-Practices)** - Production deployment guidelines
- **[Configuration](Configuration)** - Detailed security configuration options
- **[Examples](Examples)** - Security implementation examples

---

> 🔒 **Security First**: Always implement multiple layers of security. Defense in depth is key to protecting your chatbot application and users.

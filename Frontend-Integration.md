# Frontend Integration Guide

This guide covers integrating go-chatbot with popular frontend frameworks and provides examples for building modern chat interfaces.

## 🌐 Overview

go-chatbot provides WebSocket and SSE (Server-Sent Events) support for real-time communication with frontend applications. This guide shows how to integrate with:

- React
- Vue.js
- Angular
- Vanilla JavaScript
- WebSocket clients
- SSE (Server-Sent Events) clients

## ⚛️ React Integration

### Basic Chat Component

```jsx
import React, { useState, useEffect, useRef } from 'react';

const ChatBot = () => {
  const [messages, setMessages] = useState([]);
  const [input, setInput] = useState('');
  const [isLoading, setIsLoading] = useState(false);
  const messagesEndRef = useRef(null);

  const scrollToBottom = () => {
    messagesEndRef.current?.scrollIntoView({ behavior: "smooth" });
  };

  useEffect(() => {
    scrollToBottom();
  }, [messages]);

  const sendMessage = async () => {
    if (!input.trim()) return;

    const userMessage = { role: 'user', content: input };
    setMessages(prev => [...prev, userMessage]);
    setInput('');
    setIsLoading(true);

    try {
      const response = await fetch('/api/chat', {
        method: 'POST',
        headers: {
          'Content-Type': 'application/json',
        },
        body: JSON.stringify({
          message: input,
          conversation_id: 'user-123',
        }),
      });

      const data = await response.json();
      const botMessage = { role: 'assistant', content: data.response };
      setMessages(prev => [...prev, botMessage]);
    } catch (error) {
      console.error('Error sending message:', error);
    } finally {
      setIsLoading(false);
    }
  };

  const handleKeyPress = (e) => {
    if (e.key === 'Enter' && !e.shiftKey) {
      e.preventDefault();
      sendMessage();
    }
  };

  return (
    <div className="chat-container">
      <div className="messages">
        {messages.map((message, index) => (
          <div key={index} className={`message ${message.role}`}>
            <div className="message-content">
              {message.content}
            </div>
          </div>
        ))}
        {isLoading && (
          <div className="message assistant">
            <div className="typing-indicator">
              <span></span>
              <span></span>
              <span></span>
            </div>
          </div>
        )}
        <div ref={messagesEndRef} />
      </div>

      <div className="input-area">
        <textarea
          value={input}
          onChange={(e) => setInput(e.target.value)}
          onKeyPress={handleKeyPress}
          placeholder="Type your message..."
          disabled={isLoading}
        />
        <button onClick={sendMessage} disabled={isLoading || !input.trim()}>
          Send
        </button>
      </div>
    </div>
  );
};

export default ChatBot;
```

### Streaming Chat Component

```jsx
import React, { useState, useEffect, useRef } from 'react';

const StreamingChatBot = () => {
  const [messages, setMessages] = useState([]);
  const [input, setInput] = useState('');
  const [isStreaming, setIsStreaming] = useState(false);
  const [currentResponse, setCurrentResponse] = useState('');

  const sendStreamingMessage = async () => {
    if (!input.trim()) return;

    const userMessage = { role: 'user', content: input };
    setMessages(prev => [...prev, userMessage]);
    setInput('');
    setIsStreaming(true);
    setCurrentResponse('');

    try {
      const response = await fetch('/api/chat/stream', {
        method: 'POST',
        headers: {
          'Content-Type': 'application/json',
        },
        body: JSON.stringify({
          message: input,
          conversation_id: 'user-123',
        }),
      });

      const reader = response.body.getReader();
      const decoder = new TextDecoder();
      let fullResponse = '';

      while (true) {
        const { done, value } = await reader.read();
        if (done) break;

        const chunk = decoder.decode(value);
        const lines = chunk.split('\n');

        for (const line of lines) {
          if (line.startsWith('data: ')) {
            try {
              const data = JSON.parse(line.slice(6));
              if (data.content) {
                fullResponse += data.content;
                setCurrentResponse(fullResponse);
              }
            } catch (e) {
              // Ignore malformed JSON
            }
          }
        }
      }

      // Add final message
      const botMessage = { role: 'assistant', content: fullResponse };
      setMessages(prev => [...prev, botMessage]);
      setCurrentResponse('');
    } catch (error) {
      console.error('Error streaming message:', error);
    } finally {
      setIsStreaming(false);
    }
  };

  return (
    <div className="chat-container">
      <div className="messages">
        {messages.map((message, index) => (
          <div key={index} className={`message ${message.role}`}>
            <div className="message-content">
              {message.content}
            </div>
          </div>
        ))}
        {isStreaming && currentResponse && (
          <div className="message assistant streaming">
            <div className="message-content">
              {currentResponse}
              <span className="cursor">|</span>
            </div>
          </div>
        )}
      </div>

      <div className="input-area">
        <textarea
          value={input}
          onChange={(e) => setInput(e.target.value)}
          placeholder="Type your message..."
          disabled={isStreaming}
        />
        <button onClick={sendStreamingMessage} disabled={isStreaming || !input.trim()}>
          {isStreaming ? 'Sending...' : 'Send'}
        </button>
      </div>
    </div>
  );
};

export default StreamingChatBot;
```

## 🟢 Vue.js Integration

### Vue Chat Component

```vue
<template>
  <div class="chat-container">
    <div class="messages" ref="messagesContainer">
      <div
        v-for="(message, index) in messages"
        :key="index"
        :class="['message', message.role]"
      >
        <div class="message-content">
          {{ message.content }}
        </div>
      </div>
      <div v-if="isLoading" class="message assistant">
        <div class="typing-indicator">
          <span></span>
          <span></span>
          <span></span>
        </div>
      </div>
    </div>

    <div class="input-area">
      <textarea
        v-model="input"
        @keypress="handleKeyPress"
        placeholder="Type your message..."
        :disabled="isLoading"
      ></textarea>
      <button @click="sendMessage" :disabled="isLoading || !input.trim()">
        Send
      </button>
    </div>
  </div>
</template>

<script>
export default {
  name: 'ChatBot',
  data() {
    return {
      messages: [],
      input: '',
      isLoading: false,
    };
  },
  methods: {
    async sendMessage() {
      if (!this.input.trim()) return;

      const userMessage = { role: 'user', content: this.input };
      this.messages.push(userMessage);
      const inputText = this.input;
      this.input = '';
      this.isLoading = true;

      try {
        const response = await fetch('/api/chat', {
          method: 'POST',
          headers: {
            'Content-Type': 'application/json',
          },
          body: JSON.stringify({
            message: inputText,
            conversation_id: 'user-123',
          }),
        });

        const data = await response.json();
        const botMessage = { role: 'assistant', content: data.response };
        this.messages.push(botMessage);
      } catch (error) {
        console.error('Error sending message:', error);
      } finally {
        this.isLoading = false;
      }

      this.$nextTick(() => {
        this.scrollToBottom();
      });
    },

    handleKeyPress(e) {
      if (e.key === 'Enter' && !e.shiftKey) {
        e.preventDefault();
        this.sendMessage();
      }
    },

    scrollToBottom() {
      this.$refs.messagesContainer.scrollTop = this.$refs.messagesContainer.scrollHeight;
    },
  },
};
</script>
```

## 🅰️ Angular Integration

### Chat Service

```typescript
import { Injectable } from '@angular/core';
import { HttpClient } from '@angular/common/http';
import { Observable, Subject } from 'rxjs';

export interface ChatMessage {
  role: 'user' | 'assistant';
  content: string;
  timestamp?: Date;
}

@Injectable({
  providedIn: 'root'
})
export class ChatService {
  private messagesSubject = new Subject<ChatMessage[]>();
  public messages$ = this.messagesSubject.asObservable();

  private messages: ChatMessage[] = [];

  constructor(private http: HttpClient) {}

  async sendMessage(message: string, conversationId: string): Promise<void> {
    const userMessage: ChatMessage = {
      role: 'user',
      content: message,
      timestamp: new Date()
    };

    this.messages.push(userMessage);
    this.messagesSubject.next([...this.messages]);

    try {
      const response = await this.http.post<{response: string}>('/api/chat', {
        message,
        conversation_id: conversationId
      }).toPromise();

      const botMessage: ChatMessage = {
        role: 'assistant',
        content: response!.response,
        timestamp: new Date()
      };

      this.messages.push(botMessage);
      this.messagesSubject.next([...this.messages]);
    } catch (error) {
      console.error('Error sending message:', error);
    }
  }

  clearMessages(): void {
    this.messages = [];
    this.messagesSubject.next([]);
  }
}
```

### Chat Component

```typescript
import { Component, OnInit, OnDestroy, ViewChild, ElementRef } from '@angular/core';
import { ChatService, ChatMessage } from './chat.service';
import { Subscription } from 'rxjs';

@Component({
  selector: 'app-chat',
  template: `
    <div class="chat-container">
      <div class="messages" #messagesContainer>
        <div
          *ngFor="let message of messages"
          [class]="'message ' + message.role"
        >
          <div class="message-content">
            {{ message.content }}
          </div>
        </div>
        <div *ngIf="isLoading" class="message assistant">
          <div class="typing-indicator">
            <span></span>
            <span></span>
            <span></span>
          </div>
        </div>
      </div>

      <div class="input-area">
        <textarea
          [(ngModel)]="input"
          (keypress)="handleKeyPress($event)"
          placeholder="Type your message..."
          [disabled]="isLoading"
        ></textarea>
        <button
          (click)="sendMessage()"
          [disabled]="isLoading || !input.trim()"
        >
          Send
        </button>
      </div>
    </div>
  `
})
export class ChatComponent implements OnInit, OnDestroy {
  @ViewChild('messagesContainer') messagesContainer!: ElementRef;

  messages: ChatMessage[] = [];
  input = '';
  isLoading = false;
  private subscription!: Subscription;

  constructor(private chatService: ChatService) {}

  ngOnInit(): void {
    this.subscription = this.chatService.messages$.subscribe(
      messages => {
        this.messages = messages;
        setTimeout(() => this.scrollToBottom(), 100);
      }
    );
  }

  ngOnDestroy(): void {
    if (this.subscription) {
      this.subscription.unsubscribe();
    }
  }

  async sendMessage(): Promise<void> {
    if (!this.input.trim()) return;

    this.isLoading = true;
    const message = this.input;
    this.input = '';

    try {
      await this.chatService.sendMessage(message, 'user-123');
    } catch (error) {
      console.error('Error sending message:', error);
    } finally {
      this.isLoading = false;
    }
  }

  handleKeyPress(event: KeyboardEvent): void {
    if (event.key === 'Enter' && !event.shiftKey) {
      event.preventDefault();
      this.sendMessage();
    }
  }

  private scrollToBottom(): void {
    if (this.messagesContainer) {
      this.messagesContainer.nativeElement.scrollTop =
        this.messagesContainer.nativeElement.scrollHeight;
    }
  }
}
```

## 🟨 Vanilla JavaScript

### Basic Implementation

```javascript
class ChatBot {
  constructor(containerId, apiEndpoint = '/api/chat') {
    this.container = document.getElementById(containerId);
    this.apiEndpoint = apiEndpoint;
    this.messages = [];
    this.isLoading = false;

    this.init();
  }

  init() {
    this.container.innerHTML = `
      <div class="chat-messages" id="chat-messages"></div>
      <div class="chat-input">
        <textarea id="chat-textarea" placeholder="Type your message..."></textarea>
        <button id="chat-send">Send</button>
      </div>
    `;

    this.messagesContainer = this.container.querySelector('#chat-messages');
    this.textarea = this.container.querySelector('#chat-textarea');
    this.sendButton = this.container.querySelector('#chat-send');

    this.bindEvents();
  }

  bindEvents() {
    this.sendButton.addEventListener('click', () => this.sendMessage());
    this.textarea.addEventListener('keypress', (e) => {
      if (e.key === 'Enter' && !e.shiftKey) {
        e.preventDefault();
        this.sendMessage();
      }
    });
  }

  async sendMessage() {
    const message = this.textarea.value.trim();
    if (!message || this.isLoading) return;

    this.addMessage('user', message);
    this.textarea.value = '';
    this.setLoading(true);

    try {
      const response = await fetch(this.apiEndpoint, {
        method: 'POST',
        headers: {
          'Content-Type': 'application/json',
        },
        body: JSON.stringify({
          message: message,
          conversation_id: 'user-123'
        })
      });

      const data = await response.json();
      this.addMessage('assistant', data.response);
    } catch (error) {
      console.error('Error sending message:', error);
      this.addMessage('assistant', 'Sorry, I encountered an error. Please try again.');
    } finally {
      this.setLoading(false);
    }
  }

  addMessage(role, content) {
    const messageDiv = document.createElement('div');
    messageDiv.className = `message ${role}`;
    messageDiv.innerHTML = `<div class="message-content">${this.escapeHtml(content)}</div>`;

    this.messagesContainer.appendChild(messageDiv);
    this.scrollToBottom();
  }

  setLoading(loading) {
    this.isLoading = loading;
    this.sendButton.disabled = loading;
    this.textarea.disabled = loading;

    if (loading) {
      const loadingDiv = document.createElement('div');
      loadingDiv.className = 'message assistant loading';
      loadingDiv.innerHTML = `
        <div class="typing-indicator">
          <span></span>
          <span></span>
          <span></span>
        </div>
      `;
      loadingDiv.id = 'loading-message';
      this.messagesContainer.appendChild(loadingDiv);
    } else {
      const loadingMessage = document.getElementById('loading-message');
      if (loadingMessage) {
        loadingMessage.remove();
      }
    }

    this.scrollToBottom();
  }

  scrollToBottom() {
    this.messagesContainer.scrollTop = this.messagesContainer.scrollHeight;
  }

  escapeHtml(unsafe) {
    return unsafe
      .replace(/&/g, "&amp;")
      .replace(/</g, "&lt;")
      .replace(/>/g, "&gt;")
      .replace(/"/g, "&quot;")
      .replace(/'/g, "&#039;");
  }
}

// Usage
const chatBot = new ChatBot('chat-container');
```

### WebSocket Integration

```javascript
class WebSocketChatBot {
  constructor(containerId, wsEndpoint = 'ws://localhost:8080/ws') {
    this.container = document.getElementById(containerId);
    this.wsEndpoint = wsEndpoint;
    this.ws = null;
    this.init();
    this.connect();
  }

  connect() {
    this.ws = new WebSocket(this.wsEndpoint);

    this.ws.onopen = () => {
      console.log('WebSocket connected');
    };

    this.ws.onmessage = (event) => {
      const data = JSON.parse(event.data);
      this.addMessage('assistant', data.content);
    };

    this.ws.onclose = () => {
      console.log('WebSocket disconnected');
      // Attempt to reconnect after 3 seconds
      setTimeout(() => this.connect(), 3000);
    };

    this.ws.onerror = (error) => {
      console.error('WebSocket error:', error);
    };
  }

  sendMessage() {
    const message = this.textarea.value.trim();
    if (!message || this.ws.readyState !== WebSocket.OPEN) return;

    this.addMessage('user', message);
    this.textarea.value = '';

    this.ws.send(JSON.stringify({
      type: 'message',
      content: message,
      conversation_id: 'user-123'
    }));
  }

  // ... rest of the implementation similar to basic ChatBot
}
```

## 🎨 CSS Styling

### Modern Chat Interface

```css
.chat-container {
  display: flex;
  flex-direction: column;
  height: 600px;
  max-width: 800px;
  margin: 0 auto;
  border: 1px solid #e1e1e1;
  border-radius: 8px;
  background: #f9f9f9;
}

.messages {
  flex: 1;
  overflow-y: auto;
  padding: 20px;
  display: flex;
  flex-direction: column;
  gap: 16px;
}

.message {
  display: flex;
  max-width: 70%;
}

.message.user {
  align-self: flex-end;
}

.message.assistant {
  align-self: flex-start;
}

.message-content {
  padding: 12px 16px;
  border-radius: 18px;
  word-wrap: break-word;
}

.message.user .message-content {
  background: #007bff;
  color: white;
}

.message.assistant .message-content {
  background: white;
  border: 1px solid #e1e1e1;
  color: #333;
}

.input-area {
  display: flex;
  padding: 20px;
  gap: 12px;
  border-top: 1px solid #e1e1e1;
  background: white;
}

.input-area textarea {
  flex: 1;
  min-height: 40px;
  max-height: 120px;
  padding: 12px;
  border: 1px solid #e1e1e1;
  border-radius: 20px;
  resize: none;
  outline: none;
  font-family: inherit;
}

.input-area textarea:focus {
  border-color: #007bff;
}

.input-area button {
  padding: 12px 24px;
  background: #007bff;
  color: white;
  border: none;
  border-radius: 20px;
  cursor: pointer;
  font-weight: 500;
}

.input-area button:hover:not(:disabled) {
  background: #0056b3;
}

.input-area button:disabled {
  background: #ccc;
  cursor: not-allowed;
}

.typing-indicator {
  display: flex;
  gap: 4px;
  padding: 8px 0;
}

.typing-indicator span {
  width: 8px;
  height: 8px;
  border-radius: 50%;
  background: #999;
  animation: typing 1.4s infinite ease-in-out;
}

.typing-indicator span:nth-child(2) {
  animation-delay: 0.2s;
}

.typing-indicator span:nth-child(3) {
  animation-delay: 0.4s;
}

@keyframes typing {
  0%, 60%, 100% {
    transform: translateY(0);
  }
  30% {
    transform: translateY(-10px);
  }
}

.streaming .cursor {
  animation: blink 1s infinite;
}

@keyframes blink {
  0%, 50% { opacity: 1; }
  51%, 100% { opacity: 0; }
}
```

## 🔧 Advanced Features

### File Upload Support

```javascript
// Add file upload to your chat component
const handleFileUpload = async (file) => {
  const formData = new FormData();
  formData.append('file', file);
  formData.append('conversation_id', 'user-123');

  try {
    const response = await fetch('/api/chat/upload', {
      method: 'POST',
      body: formData
    });

    const data = await response.json();
    addMessage('assistant', data.response);
  } catch (error) {
    console.error('Error uploading file:', error);
  }
};
```

### Voice Input Integration

```javascript
class VoiceChatBot extends ChatBot {
  constructor(containerId) {
    super(containerId);
    this.recognition = null;
    this.initVoiceRecognition();
  }

  initVoiceRecognition() {
    if ('webkitSpeechRecognition' in window) {
      this.recognition = new webkitSpeechRecognition();
      this.recognition.continuous = false;
      this.recognition.interimResults = false;
      this.recognition.lang = 'en-US';

      this.recognition.onresult = (event) => {
        const transcript = event.results[0][0].transcript;
        this.textarea.value = transcript;
      };

      // Add voice button to UI
      this.addVoiceButton();
    }
  }

  addVoiceButton() {
    const voiceBtn = document.createElement('button');
    voiceBtn.innerHTML = '🎤';
    voiceBtn.onclick = () => this.startVoiceRecognition();
    this.sendButton.parentNode.insertBefore(voiceBtn, this.sendButton);
  }

  startVoiceRecognition() {
    if (this.recognition) {
      this.recognition.start();
    }
  }
}
```

## 📱 Mobile Considerations

### Responsive Design

```css
@media (max-width: 768px) {
  .chat-container {
    height: 100vh;
    border-radius: 0;
    border: none;
  }

  .messages {
    padding: 16px;
  }

  .message {
    max-width: 85%;
  }

  .input-area {
    padding: 16px;
  }

  .input-area textarea {
    min-height: 44px; /* Better for mobile touch */
  }
}
```

### iOS Safari Viewport Fix

```javascript
// Fix for iOS Safari viewport issues
const setVH = () => {
  const vh = window.innerHeight * 0.01;
  document.documentElement.style.setProperty('--vh', `${vh}px`);
};

window.addEventListener('resize', setVH);
setVH();
```

```css
.chat-container {
  height: calc(var(--vh, 1vh) * 100);
}
```

## 🚀 Performance Optimization

### Message Virtualization

For applications with long conversation histories, implement message virtualization:

```javascript
// Example with React Window
import { FixedSizeList as List } from 'react-window';

const VirtualizedMessages = ({ messages }) => {
  const Row = ({ index, style }) => (
    <div style={style}>
      <MessageComponent message={messages[index]} />
    </div>
  );

  return (
    <List
      height={400}
      itemCount={messages.length}
      itemSize={60}
      itemData={messages}
    >
      {Row}
    </List>
  );
};
```

### Debounced Input

```javascript
// Debounce typing indicators
const useDebounce = (value, delay) => {
  const [debouncedValue, setDebouncedValue] = useState(value);

  useEffect(() => {
    const handler = setTimeout(() => {
      setDebouncedValue(value);
    }, delay);

    return () => {
      clearTimeout(handler);
    };
  }, [value, delay]);

  return debouncedValue;
};
```

## 🔐 Security Considerations

- Always sanitize user input before displaying
- Implement rate limiting on the frontend
- Use HTTPS for all API communications
- Validate file uploads before sending
- Implement proper authentication headers

---

**Next Steps**: Check out the [Examples](Examples) page for complete working implementations!

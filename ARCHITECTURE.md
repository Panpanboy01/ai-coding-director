# Architecture Overview

## System Design

```
┌─────────────────────────────────────────────────────────────┐
│                      User Browser                           │
├─────────────────────────────────────────────────────────────┤
│  ┌──────────────────────────────────────────────────────┐   │
│  │          Stitch UI (Next.js React App)              │   │
│  ├──────────────────────────────────────────────────────┤   │
│  │ • DirectionInput - Send coding directions           │   │
│  │ • CodePreview - Display generated code in real-time │   │
│  │ • SessionViewer - Manage session history            │   │
│  └────────────────────────┬─────────────────────────────┘   │
│                           │ WebSocket                        │
│                           │ (Socket.io)                      │
└───────────────────────────┼──────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────┐
│                   Direction Bridge                          │
│                  (Node.js + Express)                        │
├─────────────────────────────────────────────────────────────┤
│  ┌──────────────────────────────────────────────────────┐   │
│  │          WebSocket Server (Socket.io)               │   │
│  │  • Receives directions from Stitch UI               │   │
│  │  • Manages session lifecycle                        │   │
│  │  • Streams tokens to connected clients              │   │
│  └──────────────────────┬───────────────────────────────┘   │
│                         │                                    │
│  ┌──────────────────────┴───────────────────────────────┐   │
│  │         StreamHandler                               │   │
│  │  • Pauses/resumes streams                           │   │
│  │  • Manages concurrent sessions                      │   │
│  │  • Builds system prompts                            │   │
│  └──────────────────────┬───────────────────────────────┘   │
│                         │                                    │
│  ┌──────────────────────┴───────────────────────────────┐   │
│  │         AIConnector                                 │   │
│  │  • Connects to AI providers (OpenAI, Anthropic)     │   │
│  │  • Handles streaming responses                      │   │
│  │  • Manages API keys and models                      │   │
│  └──────────────────────┬───────────────────────────────┘   │
└───────────────────────────┼──────────────────────────────────┘
                            │ HTTP/REST
                            │ Streaming
                            ▼
┌─────────────────────────────────────────────────────────────┐
│                    AI Vibe Coding                           │
│                  (External AI Service)                      │
├─────────────────────────────────────────────────────────────┤
│  • OpenAI GPT-4 / GPT-3.5                                   │
│  • Anthropic Claude 3 (Opus/Sonnet)                         │
│  • Other LLM providers                                      │
└─────────────────────────────────────────────────────────────┘
```

## Data Flow

### 1. Direction Request
```
User enters directive in Stitch UI
    ↓
DirectionInput component captures input
    ↓
Emit 'direction:send' via Socket.io
    ↓
Server receives message
```

### 2. Stream Processing
```
Server receives direction
    ↓
Build system prompt (framework, style, language context)
    ↓
Call AI Connector → OpenAI/Anthropic API
    ↓
AI returns streaming response
    ↓
StreamHandler buffers and forwards tokens
```

### 3. Real-Time Delivery
```
For each token from AI:
    ↓
Emit 'stream:token' event via Socket.io
    ↓
Stitch UI receives and appends to code preview
    ↓
Monaco Editor updates with syntax highlighting
    ↓
User sees code appearing in real-time
```

## Key Components

### Frontend (Next.js)

**Pages:**
- `/` - Main dashboard with direction input and code preview

**Components:**
- `DirectionInput.tsx` - Form for sending directions
- `CodePreview.tsx` - Monaco Editor for displaying code
- `SessionViewer.tsx` - List of past sessions

**State Management:**
- Zustand for client-side state
- Socket.io for server communication

### Backend (Node.js)

**Core Modules:**
- `websocket.ts` - Socket.io server setup
- `streamHandler.ts` - Manages stream lifecycle
- `aiConnector.ts` - Connects to AI providers
- `routes.ts` - REST API endpoints

**Data Models:**
- Session: { id, directive, code, status, context }
- Direction: { sessionId, directive, context, stream }
- StreamEvent: { type, sessionId, content, ... }

## Message Protocol

### Client → Server
```json
{
  "type": "direction:send",
  "payload": {
    "sessionId": "session-1234567890",
    "directive": "Create a React component for user auth",
    "context": {
      "framework": "React",
      "style": "Tailwind",
      "language": "TypeScript"
    },
    "stream": true
  }
}
```

### Server → Client (Streaming)
```json
{"type": "stream:start", "sessionId": "session-..."}
{"type": "stream:token", "sessionId": "...", "content": "function"}
{"type": "stream:token", "sessionId": "...", "content": " UserAuth"}
...
{"type": "stream:complete", "sessionId": "...", "code": "..."}
```

## Scalability Considerations

1. **Load Balancing**: Use Redis pub/sub for multi-server setups
2. **Rate Limiting**: Implement per-user/session rate limits
3. **Caching**: Cache common directives and responses
4. **Database**: Move session history to PostgreSQL
5. **Workers**: Use background jobs for long-running tasks
6. **CDN**: Serve static assets via CDN

## Security

- Environment variables for API keys
- CORS configuration for frontend
- Rate limiting on endpoints
- Input validation for directives
- Session isolation

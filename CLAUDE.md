# CLAUDE.md

This file provides guidance for AI assistants working with this codebase.

## Project Overview

This is a **demo MCP (Model Context Protocol) server** built with FastAPI. It implements the JSON-RPC 2.0 protocol for MCP communication and provides demo tools for testing and integration purposes, specifically showcasing FAFSA student profile lookups.

## Repository Structure

```
agenticed-mcp-demo/
├── main.py           # Primary MCP server implementation (FastAPI)
├── server.py         # Alternative MCP server implementation (FastAPI)
├── requirements.txt  # Python dependencies
├── runtime.txt       # Python version specification (3.11.9)
└── render.yaml       # Render deployment configuration
```

## Tech Stack

- **Language**: Python 3.11.9
- **Framework**: FastAPI 0.115.0
- **Server**: Uvicorn 0.30.6
- **Protocol**: JSON-RPC 2.0 over HTTP (MCP)
- **Deployment**: Render (web service)

## Key Files

### `main.py` and `server.py`
Both files implement the MCP server with slight variations. The `server.py` is used in production (per `render.yaml`). Key components:

- **CORS Middleware**: Configured for open access (testing purposes)
- **Session Management**: In-memory `SESSIONS` dictionary for tracking client sessions
- **JSON-RPC Handlers**: Handle MCP protocol methods

### MCP Protocol Methods Supported

| Method | Description |
|--------|-------------|
| `initialize` | Start new session, return protocol version & capabilities |
| `notifications/initialized` | Mark session as ready |
| `tools/list` | Return available tools |
| `tools/call` | Execute a specific tool |

### Available Tools

1. **`ping`** - Simple health check/echo tool
   - Input: `{ "message": string }`
   - Returns: `pong: <message>`

2. **`get_student_profile`** - Demo FAFSA student profile lookup
   - Input: `{ "student_id": string }`
   - Valid IDs: `student_en_001`, `student_es_001`
   - Returns: Student profile object with FAFSA-related fields

## Development Commands

### Install Dependencies
```bash
pip install -r requirements.txt
```

### Run Development Server
```bash
# Using server.py (production entrypoint)
uvicorn server:app --reload --host 0.0.0.0 --port 8000

# Using main.py
uvicorn main:app --reload --host 0.0.0.0 --port 8000
```

### Health Check
```bash
curl http://localhost:8000/health
# Expected: {"ok": true}
```

## API Endpoints

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/health` | GET | Health check endpoint |
| `/mcp` | POST | Main MCP JSON-RPC endpoint |
| `/mcp` | OPTIONS | CORS preflight handler |

## MCP Session Flow

1. Client sends `initialize` request (no session header needed)
2. Server creates session and returns `mcp-session-id` in response header
3. Client sends `notifications/initialized` with session header
4. Client can now call `tools/list` and `tools/call` with session header

## Code Conventions

- **Error Handling**: Use JSON-RPC error codes (-32700 parse error, -32600 invalid request, -32601 method not found, -32602 invalid params, -32000 session errors)
- **JSON Encoding**: Use `ensure_ascii=False` for proper UTF-8 handling (supports accented characters)
- **Session IDs**: Generated using `uuid.uuid4().hex`
- **Response Format**: All MCP responses follow JSON-RPC 2.0 structure with `jsonrpc`, `id`, and `result`/`error` fields

## Testing the MCP Server

### Initialize Session
```bash
curl -X POST http://localhost:8000/mcp \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":"1","method":"initialize","params":{"protocolVersion":"2024-11-05","clientInfo":{},"capabilities":{}}}'
```

### List Tools (requires session)
```bash
curl -X POST http://localhost:8000/mcp \
  -H "Content-Type: application/json" \
  -H "mcp-session-id: <session-id>" \
  -d '{"jsonrpc":"2.0","id":"2","method":"tools/list"}'
```

### Call Tool (requires session)
```bash
curl -X POST http://localhost:8000/mcp \
  -H "Content-Type: application/json" \
  -H "mcp-session-id: <session-id>" \
  -d '{"jsonrpc":"2.0","id":"3","method":"tools/call","params":{"name":"get_student_profile","arguments":{"student_id":"student_en_001"}}}'
```

## Deployment

The application is configured for Render deployment via `render.yaml`:
- **Service Type**: Web service
- **Build Command**: `pip install -r requirements.txt`
- **Start Command**: `uvicorn server:app --host 0.0.0.0 --port $PORT`
- **Health Check**: `/health` endpoint
- **Auto Deploy**: Enabled

## Important Notes for AI Assistants

1. **Two Server Files**: Both `main.py` and `server.py` exist with similar functionality. Production uses `server.py`.
2. **In-Memory Sessions**: Sessions are stored in memory and will be lost on restart. This is intentional for demo purposes.
3. **CORS Wide Open**: CORS is configured permissively for testing. Lock down for production use.
4. **Demo Data**: Student profiles are hardcoded with specific IDs (`student_en_001`, `student_es_001`).
5. **No Authentication**: This is a demo server with no auth. Do not add sensitive data.
6. **UTF-8 Support**: The server properly handles Unicode characters (Spanish accents, etc.).

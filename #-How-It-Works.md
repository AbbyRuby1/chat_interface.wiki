
# be aware I don't have plans to update this project if there's something you would like to change or take the inspiration just Fork.


# How It Works

**chat_interface** is a lightweight, Claude-desktop-style chat UI powered by a FastAPI backend. It is designed to be simple, fast, and require no complex build steps.

## 🔄 Request Flow
1. **User Input**: You type a message in the frontend UI (`static/app.js`).
2. **API Call**: The frontend sends a POST request to the FastAPI backend at `/api/chat`, including your selected provider, model, and message history.
3. **Routing**: `main.py` receives the request and delegates it to the appropriate adapter in `providers.py`.
4. **Streaming**: The provider adapter connects to the AI service (local or hosted) and streams the response back to the backend using Server-Sent Events (SSE).
5. **Real-time UI Update**: The frontend reads the SSE stream and types out the response in real-time, just like a native desktop app.

## 📁 File Structure
- `main.py` – The FastAPI application entry point. Handles `/api/chat` (SSE streaming) and `/api/models` (model discovery).
- `providers.py` – Adapter logic that formats and routes requests specifically for Ollama, LM Studio, OpenAI, or Anthropic.
- `static/` – The frontend assets (HTML, CSS, JS). No Node.js or build step required; it runs directly in the browser.
- `run.bat` / `run.sh` – Automated scripts that handle environment setup and server startup for Windows and Linux/macOS, respectively.
- `requirements.txt` – Python dependencies (e.g., `fastapi`, `uvicorn`, `httpx`).
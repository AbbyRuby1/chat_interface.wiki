
---

### 📄 Page 3: `Capabilities & Troubleshooting`
*(Create a new Wiki page named `Capabilities-and-Troubleshooting`)*

```markdown
# Capabilities & Troubleshooting

## ✨ What You Can Do
- **Switch Providers Easily**: Use the **⚙ Settings** modal to switch between:
  - **Ollama** (`http://localhost:11434`) – Auto-loads your local models.
  - **LM Studio** (`http://localhost:1234/v1`) – Just enable "Local Server" in the app.
  - **OpenAI-compatible** – Works with any OpenAI-style endpoint (requires API key).
  - **Anthropic** – Connects to Claude models via streaming (requires API key).
- **Connect to Remote Machines**: Change the Base URL in settings to point to a local runtime on another machine (e.g., `http://192.168.1.20:11434`).
- **Stay Private**: Your API keys are stored *only* in your browser's `localStorage`. They are forwarded per-request and never saved to the server's disk.

---

## 🔧 Something Not Working?

### ❌ Error: `Error loading ASGI app. Could not import module "main"`
**Cause**: You are running `uvicorn` from outside the project folder.  
**Fix**: Always run the server from inside the folder that contains `main.py`. The `run.bat` and `run.sh` scripts do this automatically.

### ❌ Error: `python -m venv` fails (Linux/Debian)
**Cause**: The Python virtual environment package is missing.  
**Fix**: Run `sudo apt install python3-venv python3-pip` and try again.

### ❌ Models are not loading for Ollama or LM Studio
**Cause**: The local runtime isn't running, or the URL is wrong.  
**Fix**: 
1. Make sure Ollama or LM Studio is actively running in the background.
2. In LM Studio, ensure the "Local Server" toggle is turned on.
3. Verify the Base URL in the Settings modal matches your runtime.

### ❌ CORS or Network Errors when connecting to another computer
**Cause**: The target machine's firewall is blocking the connection, or the runtime isn't configured to accept external requests.  
**Fix**: Ensure the target machine allows traffic on the required port (e.g., `11434` or `1234`). For Ollama, you may need to set the environment variable `OLLAMA_HOST="0.0.0.0:11434"` to allow network connections.
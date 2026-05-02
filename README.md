# 🎙️ LiveKit Voice AI Workflow Tutorial

This tutorial shows how to use the **LiveKit Python library** to build a
voice AI agent.

------------------------------------------------------------------------

## 📌 1. Install LiveKit CLI

Install the LiveKit CLI using Homebrew (macOS):

``` bash
brew install livekit-cli
```

On Windows:

``` bash
winget install LiveKit.LiveKitCLI
```

------------------------------------------------------------------------

## 📌 2. Authenticate LiveKit Cloud

``` bash
lk cloud auth
```

------------------------------------------------------------------------

## 📌 3. Create Environment File

``` bash
lk app env -w
```

------------------------------------------------------------------------

## 📌 4. Add Required API Keys

``` env
DEEPGRAM_API_KEY=your_deepgram_api_key
CARTESIA_API_KEY=your_cartesia_api_key
GOOGLE_API_KEY=your_gemini_api_key

LIVEKIT_API_KEY=your_livekit_api_key
LIVEKIT_API_SECRET=your_livekit_api_secret
LIVEKIT_URL=wss://your-project.livekit.cloud
```

------------------------------------------------------------------------

## 📌 5. Install Dependencies

``` bash
uv pip install livekit-agents livekit-plugins deepgram cartesia google silero
```

------------------------------------------------------------------------

## 📌 6. Run the Agent

``` bash
uv run agent.py console
```

------------------------------------------------------------------------

## 🚀 Architecture

User Voice → STT (Deepgram) → LLM (Gemini) → TTS (Cartesia) → Response

------------------------------------------------------------------------

## 🧩 MCP Server Setup

``` bash
uv init mcp-server-demo
cd mcp-server-demo
uv add "mcp[cli]"
uv run mcp
uv run mcp install main.py
uv run main.py
```

------------------------------------------------------------------------

## Example main.py

``` python
from mcp.server.fastmcp import FastMCP

mcp = FastMCP("Demo", json_response=True)

@mcp.tool()
def add(a: int, b: int) -> int:
    return a + b

@mcp.resource("greeting://{name}")
def get_greeting(name: str) -> str:
    return f"Hello, {name}!"

@mcp.prompt()
def greet_user(name: str, style: str = "friendly") -> str:
    styles = {
        "friendly": "Please write a warm, friendly greeting",
        "formal": "Please write a formal, professional greeting",
        "casual": "Please write a casual, relaxed greeting",
    }
    return f"{styles.get(style, styles['friendly'])} for someone named {name}."

if __name__ == "__main__":
    mcp.run(transport="streamable-http")
```

# LLM passthrough endpoint

A lightweight FastAPI application that acts as a **faithful passthrough proxy** for OpenAI-compatible chat models. It supports multiple back-end providers (OpenAI, OpenRouter, Azure OpenAI, LM Studio, and Ollama) and allows you to map alias model names to provider-specific model identifiers. Streaming responses are forwarded as Server-Sent Events.

Faithful means faithful: unmodeled request fields (tool_calls, tool_call_id, top_p, response_format, ...) pass through intact, tool-call round-trips work in both directions, the client's system prompt is never touched unless you explicitly opt in (`SYSTEM_PROMPT_OVERRIDE`), and backend errors are mirrored with their original status and body instead of collapsing into opaque proxy 500s. `tests/test_passthrough.py` pins that contract.

Use it as-is for provider routing, or as a clean base to inject your own inference-time scaffolding: expand `server/agent/graph.py` to add structure and capabilities between your application and the model, behind the same OpenAI API surface on both sides.

## Features
- **Multi‑provider support** – Configure any of the supported AI providers via environment variables.
- **Model mapping** – Define aliases that map to provider‐specific names using the `MODEL_MAP` environment variable.
- **Streaming** – `POST /v1/chat/completions?stream=true` returns an SSE stream of raw data.
- **Simple API surface** – Mirrors the OpenAI Chat Completions API.

## Installing
```bash
cd server
pip install -r requirements.txt
```

## Environment variables
| Variable | Description | Example |
|---|---|---|
| `DEFAULT_PROVIDER` | Default provider key (e.g., `ollama`) | `ollama` |
| `MODEL_MAP` | JSON mapping of alias → `provider:model` | `{"gpt4all": "ollama:gpt4all-falcon"}` |
| `OPENAI_BASE_URL` | Base URL for OpenAI compatible endpoint | `https://api.openai.com/v1` |
| `OPENAI_API_KEY` | API key for OpenAI | `sk-...` |
| `OPENROUTER_BASE_URL` | Base URL for OpenRouter | `https://openrouter.ai/api/v1` |
| `OPENROUTER_API_KEY` | API key for OpenRouter | `or-...` |
| `AZURE_OPENAI_BASE_URL` | Azure OpenAI endpoint | `https://YOUR_RESOURCE.openai.azure.com/` |
| `AZURE_OPENAI_API_KEY` | Azure key | `...` |
| `AZURE_OPENAI_API_VERSION` | Azure API version | `2024-02-01` |
| `LMSTUDIO_BASE_URL` | LM Studio URL | `http://localhost:1234` |
| `OLLAMA_BASE_URL` | Ollama URL | `http://localhost:11434` |

## Running
Start the development server:
```bash
# From project root
PYTHONPATH=. uvicorn server.main:app --reload --host 0.0.0.0 --port 8000
```
Or run with Docker:
```bash
docker-compose up --build
```

## Tests
```bash
pytest tests/
```

## Usage examples
```http
POST /v1/chat/completions
Content-Type: application/json

{
  "model": "gpt4all",
  "messages": [{"role": "user", "content": "Say hi"}],
  "stream": true
}
```
The response will be sent as an SSE stream.

## License
MIT © 2025

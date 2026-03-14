# AI_local

Run a local AI environment with **Ollama** (LLM backend) and **Open WebUI** (browser-based chat interface) using Docker Compose.

## Requirements

- [Docker](https://docs.docker.com/get-docker/) with the Compose plugin (v2+)

## Getting Started

1. **Start the containers**

   ```bash
   docker compose up -d
   ```

2. **Pull a model** (e.g. Llama 3)

   ```bash
   docker exec -it ollama ollama pull llama3
   ```

3. **Open the Web UI**

   Navigate to [http://localhost:3000](http://localhost:3000) in your browser.

4. **Stop the containers**

   ```bash
   docker compose down
   ```

## Services

| Service      | Image                              | Port                        |
|--------------|------------------------------------|-----------------------------|
| `ollama`     | `ollama/ollama:latest`             | `11434` (API)               |
| `open-webui` | `ghcr.io/open-webui/open-webui:latest` | `3000` → container `8080` |

## Data Persistence

Both services use named Docker volumes so your models and chat history survive container restarts:

- `ollama_data` – Ollama models and configuration
- `open_webui_data` – Open WebUI settings and history

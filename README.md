# Local‑RAG

A lightweight Docker‑based environment for running a **Local Retrieval‑Augmented Generation (RAG)** stack.  
The stack includes:

- **Open‑WebUI** – a web UI for interacting with LLMs and RAG pipelines.  
- **OpenAI‑Edge‑TTS** – optional text‑to‑speech service.  
- **Docker Compose** – orchestrates the services.

> **NOTE**: The `open-webui` directory is ignored by Git (`.gitignore`) because it contains large data files that are regenerated at runtime.

---

## Prerequisites

| Item | Version | Notes |
|------|---------|-------|
| Docker Engine | ≥ 20.10 | Install from [Docker Desktop](https://www.docker.com/products/docker-desktop) |
| Docker Compose | ≥ 1.29 | Included with Docker Desktop |
| macOS | 12+ | Tested on macOS Ventura (13.4) |
| **Ollama** | running locally | The stack expects an Ollama instance listening on `http://localhost:11434` |

> **Tip**: If you haven’t installed Ollama yet, run `brew install ollama` and start it with `ollama serve`.

---

## Getting Started

```bash
# Clone the repository
git clone https://github.com/kyohei/local-rag.git
cd local-rag
```

### Running the Stack with Docker‑Compose

```bash
# Start services in detached mode
docker compose up -d
```

> The Open‑WebUI will be available at `http://localhost:3333`.  
> The optional TTS service listens on `http://localhost:5050`.

---

## Environment Variables

The following variables can be set in the `compose.yml` file.

```yaml
WEBUI_AUTH=False          # Disable authentication for local use
OLLAMA_BASE_URL=http://host.docker.internal:11434
ENABLE_OLLAMA_API=True
HF_HUB_OFFLINE=1
ENABLE_RAG_WEB_SEARCH=False
DOCS_DIR=/data/docs
```

Feel free to adjust these values to match your local setup.

---

## Troubleshooting

| Issue | Possible Cause | Fix |
|-------|----------------|-----|
| `docker compose up` fails with “permission denied” | Docker daemon not running | Start Docker Desktop or run `sudo systemctl start docker` |
| Open‑WebUI shows “Connection refused” | Ollama not running | Ensure `ollama serve` is active and listening on `11434` |
| TTS service returns 500 | Missing dependencies | Re‑build the TTS image: `docker compose build tts` |
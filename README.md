# hieroglyphic-chatbot

A minimal FastAPI-based prototype for a Hieroglyphic Chatbot. This initial commit provides a simple web UI and a backend API that can be extended to integrate with an LLM provider (OpenAI, Anthropic, etc.).

## Goals
- Provide a small, extendable FastAPI app that serves a web UI and a chat API.
- Make it easy to swap in real LLM providers.
- Include Dockerfile for containerized runs.

## Quickstart
1. Create a Python 3.11 virtual environment and activate it.
2. Install dependencies: `pip install -r requirements.txt`
3. Run the app: `uvicorn app.main:app --reload --port 8000`
4. Open `http://localhost:8000` in your browser.

## Environment
- `OPENAI_API_KEY` (optional) — API key for your LLM provider if you integrate one.

## Development
This repository is intentionally minimal. Next steps: integrate an LLM backend, persist chat history, add tests and CI.

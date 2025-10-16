
# Chatbot

A small example chatbot project demonstrating a minimal conversational loop. The repository contains simple scripts that show how to compose message history, build prompt templates, and invoke a chat model using a ChatOpenAI-like client.

This repo is intended as a learning/demo project rather than a production-ready system.

## Features

- Interactive REPL-style chatbot (`chatbot.py`)
- Prompt template examples (`chat_prompt_template.py`, `message_placeholder.py`)
- Example message invocation (`message.py`)

## Requirements

- Python 3.8+
- An OpenAI-style API key stored in `OPENAI_API_KEY` (the scripts use `python-dotenv` to load it)
- The project imports `langchain_openai` and `langchain_core` in the examples. If those packages are unavailable in your environment, adapt the imports to your client (for example `openai` or `langchain`).

## Quick setup (PowerShell)

```powershell
python -m venv .venv; .\.venv\Scripts\Activate.ps1
pip install python-dotenv
# pip install langchain openai  # uncomment or replace as appropriate
```

Create a `.env` file in the repository root and add:

```text
OPENAI_API_KEY=sk-...
```

## Usage

- Run the interactive chatbot:

```powershell
python chatbot.py
```

Type messages at the prompt. Enter `exit` to quit.

- Run the example scripts to see prompt/template usage:

```powershell
python chat_prompt_template.py
python message_placeholder.py
python message.py
```

## Files overview

- `chatbot.py` — small REPL that collects messages and invokes the chat model
- `chat_prompt_template.py` — builds and invokes a chat prompt template
- `message.py` — simple example of building messages and reading model output
- `message_placeholder.py` — shows `MessagesPlaceholder` usage and reading `chat_history.txt`
- `chat_history.txt` — optional file with persisted chat history

## Notes & troubleshooting

- The example code assumes a `ChatOpenAI.invoke(messages)` API returning an object with a `content` attribute. Adjust to match your client library.
- If you encounter import errors, install the appropriate packages or change the imports to the libraries you have.
- For local development without an API key, consider adding a dry-run mode that simulates model responses.






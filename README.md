# Gemini Pro Streamlit Chatbot

A minimal Streamlit chat UI backed by Google's Gemini (via the `google-generativeai` Python SDK).

## What this app does

- Loads `GOOGLE_API_KEY` from `.env`
- Starts a Gemini chat session and keeps history in `st.session_state`
- Renders a chat-style interface using `st.chat_input()` / `st.chat_message()`

## Project structure

See `PROJECT_STRUCTURE.md` for the current tree.

## Prerequisites

- Python 3.9+ (recommended)
- A Google AI API key set as `GOOGLE_API_KEY`

## Quickstart (Windows / PowerShell)

This repo has an outer folder and an inner app folder (the inner one contains `main.py`).

If you're in the outer folder, first run:

```powershell
cd .\gemini-pro-streamlit-chatbot-main\
```

Then run:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
copy .env.example .env
notepad .env
streamlit run .\main.py
```

If port `80` fails (the repo's `streamlit/config.toml` sets `server.port = 80`), run:

```powershell
streamlit run .\main.py --server.port 8501
```

## Configuration

### Environment variables

- `GOOGLE_API_KEY`: required. Put it in `.env` (copy from `.env.example`).

### Model selection

The model name is set in `main.py` via `gen_ai.GenerativeModel(...)`. If you get a "model not found" error, switch to a model name supported by your account and SDK version.

## Deployment notes (Streamlit Community Cloud)

- Add `GOOGLE_API_KEY` in the Streamlit app's Secrets/Environment settings (do not commit real keys).
- Make sure the working directory contains `main.py` (this repo has an outer and inner folder with the same name).
- If you keep `server.port = 80`, your platform must allow binding to that port; otherwise override the port at runtime.

More details: `docs/DEPLOYMENT.md`.

## Security

- Do not commit real secrets in `.env`.
- Treat `streamlit/credentials.toml` as sensitive if you later add emails/passwords there.

## Troubleshooting

See `docs/TROUBLESHOOTING.md`.

# Deployment

This app is a single Streamlit script (`main.py`) that needs one environment variable: `GOOGLE_API_KEY`.

## Streamlit Community Cloud

1. Create a new Streamlit app from your GitHub repo.
2. Set `GOOGLE_API_KEY` in the app's Secrets/Environment settings.
3. Ensure the app entrypoint points at the folder that contains `main.py`.

Notes:
- This repo contains an outer and inner folder named `gemini-pro-streamlit-chatbot-main`. The Streamlit entrypoint must use the inner folder (the one that contains `main.py` and `requirements.txt`).
- The included `streamlit/config.toml` sets `server.port = 80`. Many platforms expect Streamlit to run on a provided port; if your platform rejects port 80, override it when launching Streamlit (or change the config for your deployment).

## Other platforms

- Provide `GOOGLE_API_KEY` as an environment variable.
- Run: `streamlit run main.py`
- If you can't bind to port 80, set `--server.port` (or adjust Streamlit config).

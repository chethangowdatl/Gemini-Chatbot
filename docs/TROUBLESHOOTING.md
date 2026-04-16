# Troubleshooting

## "GOOGLE_API_KEY is None" / authentication errors

- Confirm `.env` exists next to `main.py`.
- Confirm `.env` contains `GOOGLE_API_KEY=...` (no extra quotes needed).
- Restart Streamlit after changing `.env`.

## Port 80 errors (permission denied / address already in use)

This repo's `streamlit/config.toml` sets Streamlit to use port `80`.

Try running on the default Streamlit port instead:

```powershell
streamlit run .\main.py --server.port 8501
```

## "Model not found" / invalid model name

The model name is set in `main.py` with `gen_ai.GenerativeModel(...)`.

- Update the model name to one that is available for your API key and supported by your installed `google-generativeai` SDK.
- If you change the SDK version in `requirements.txt`, re-install dependencies and restart Streamlit.

## UI title shows weird characters

If the page title renders garbled characters, change the `st.title(...)` string in `main.py` to plain ASCII.

## Dependency install issues

- Ensure you're using the virtual environment you created.
- Recreate the venv if needed: delete `.venv`, then run `python -m venv .venv` and reinstall.

# Birthday Note Studio

A Streamlit app that helps you write a personal, heartfelt birthday message for your girlfriend, using the Gemini Flash API. The message is based only on the details you provide; nothing is invented.

## Folder structure

```
birthday-note-studio/
├── app.py
├── requirements.txt
├── .gitignore
└── .streamlit/
    ├── config.toml              # pink theme
    └── secrets.toml.example     # copy to secrets.toml and add your key
```

## Run locally

1. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
2. Create your secrets file:
   ```bash
   cp .streamlit/secrets.toml.example .streamlit/secrets.toml
   ```
   Open `.streamlit/secrets.toml` and replace the placeholder with your Gemini API key
   (get one free in Google AI Studio).
3. Start the app:
   ```bash
   streamlit run app.py
   ```

## Deploy on Streamlit Community Cloud

1. Push the project to GitHub (`secrets.toml` is git-ignored, so your key stays private).
2. Create a new app from the repo and set the main file to `app.py`.
3. Open **Settings → Secrets** and paste:
   ```toml
   GEMINI_API_KEY = "your-key-here"
   ```
4. Save and reboot the app.

## Optional settings

| Secret | Purpose | Default |
|---|---|---|
| `GEMINI_API_KEY` | Your Gemini API key (required) | none |
| `GEMINI_MODEL` | Pin a specific model, e.g. `gemini-2.5-flash` (optional; the app auto-falls back if it is not found) | auto |

## Troubleshooting

- **"The Gemini API key is missing"**: add `GEMINI_API_KEY` to `.streamlit/secrets.toml` (local) or Settings → Secrets (cloud), then restart.
- **"Gemini didn't accept the API key"**: check for typos or extra spaces, and that the key is enabled for the Gemini API.
- **"No Gemini Flash model was available"**: the app already tries several Flash models automatically. Make sure your key comes from Google AI Studio and the Gemini API is enabled for it.
- **Quota or busy errors**: wait a minute and try again.
- **Copy button doesn't work on a phone**: some mobile browsers restrict clipboard access; press and hold the message text to copy it instead.

## Privacy

Your details are sent to Gemini only to write the message. The app doesn't save them.

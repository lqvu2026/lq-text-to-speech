# LQ Text to Speech

Paste text, pick a voice (Vietnamese male/female or English), then play or download an MP3.

## Files
- `index.html` — the whole app
- `lq-text-to-speech-icon.png` — your 180x180 Home Screen icon (add it yourself; `index.html` already links to it)

## One-time Azure setup
1. Create a free Azure account and a **Speech** resource (free tier F0: 500,000 characters/month).
2. Open the resource → **Keys and Endpoint** → copy **KEY 1** and the **Location/Region** (e.g. `eastus`).
3. Open the app, paste both into "Azure Speech key", tap **Save on this device**.

The key is stored only in your browser on that device (never in the repo). Do not put it in `index.html`.

## Publish (GitHub Pages)
1. Put `index.html` and the icon in the repo and **commit** them.
2. Wait 1–2 minutes for Pages.
3. On iPhone: delete any old shortcut, quit Safari, reload the page, Add to Home Screen.

## Voices
Vietnamese: Nam Minh (male), Hoài My (female). English: Guy, Andrew, Jenny, Aria.

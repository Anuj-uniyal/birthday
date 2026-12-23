# Deployment Guide

This project is 100% static — no build step, no server, no API keys needed.

## Option 1: GitHub Pages (Recommended — Free HTTPS)
Microphone candle-blowing requires HTTPS, which GitHub Pages provides automatically:

1. Go to **https://github.com/Anuj-uniyal/birthday/settings/pages**
2. Under **Build and deployment → Source**, select **Deploy from a branch**.
3. Choose Branch **`main`** and folder **`/ (root)`**, then click **Save**.
4. Wait ~1 minute and share **`https://anuj-uniyal.github.io/birthday/`**.

## Option 2: Netlify Drop
1. Open [app.netlify.com/drop](https://app.netlify.com/drop).
2. Drag and drop this folder onto the page.
3. Share the generated `https://...netlify.app` link.

## Local Preview
```bash
python3 -m http.server 8765 --bind 127.0.0.1
```
Then open `http://127.0.0.1:8765/`.

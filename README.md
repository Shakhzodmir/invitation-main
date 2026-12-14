# Wedding invitation: Shakhzod & Madina

An online wedding invitation in three languages: Uzbek, English and Korean. 10 October 2026, Tashkent.

**[Open the invitation](https://shakhzodmir.github.io/invitation-main/)**

<p align="center">
  <img src="docs/screens/languages.jpg" width="30%" alt="Choosing a language" />
  <img src="docs/screens/envelope.jpg" width="30%" alt="The envelope with a seal: tap to open" />
</p>

## What is inside

- **A language page**, then an envelope with a gold seal that opens the invitation.
- **Three versions:** Uzbek, English and Korean, each with its own texts.
- Photos, video and music, with gentle animation.
- **A reply form** in the Uzbek version: the answer is kept on the guest's device and sent to Telegram.

## Structure

```
index.html        language page
uz/index.html     Uzbek (with the reply form)
en/index.html     English
kor/index.html    Korean
assets/           photos, video, music
support.js        envelope and animation
main.py           reply server (optional)
```

Each language folder has `<base href="../">`, so all three pages take `assets/` and `support.js` from the root.

## Run locally

```bash
python -m http.server 8000
```

Then open http://127.0.0.1:8000/. To try the reply form as well, run the FastAPI server:

```bash
pip install -r requirements.txt
uvicorn main:app --reload --port 8000
```

The server needs `TELEGRAM_BOT_TOKEN` and `TELEGRAM_CHAT_ID` in its environment. GitHub Pages is static, so the server is hosted separately; its address is in `uz/index.html` (`const api = ...`), and the Pages domain must be in the CORS list of `main.py`.

## Editing

Texts are written directly in the HTML, there is no separate translation file. When you change a date or an address, change it in all three language files.

# To'y taklifnomasi — Shakhzod & Madina

10.10.2026 · Toshkent

Onlayn taklifnoma uch tilda: o'zbekcha, ingliz va koreys.

## Tuzilishi

```
index.html        til tanlash sahifasi
uz/index.html     o'zbekcha (RSVP formasi bilan)
en/index.html     ingliz
kor/index.html    koreys
assets/           surat, video, musiqa
support.js        sahifa mexanikasi (konvert, animatsiya)
main.py           RSVP serveri (ixtiyoriy)
```

Har bir til papkasida `<base href="../">` bor — shuning uchun uchala sahifa
`assets/` va `support.js` fayllarini ildizdan oladi, nusxalash shart emas.

## Mahalliy ishga tushirish

Oddiy statik server yetarli:

```bash
python -m http.server 8000
```

Keyin brauzerda: http://127.0.0.1:8000/

RSVP javoblarini ham sinash uchun FastAPI serveri:

```bash
pip install -r requirements.txt
uvicorn main:app --reload --port 8000
```

## GitHub Pages

Repo Pages uchun tayyor (`.nojekyll` bor). Settings → Pages → Source: `main`
branch, papka `/ (root)`. Manzil: https://shakhzodmir.github.io/invitation-main/

## RSVP (tashrifni tasdiqlash)

Faqat o'zbekcha versiyada. Javob ikki joyga yoziladi:

1. `localStorage` — mehmon sahifani qayta ochsa, javobi saqlanib qoladi;
2. `POST /rsvp` — serverga, u yerdan `rsvps.jsonl` fayliga va Telegramga.

Telegram uchun server muhitida ikki o'zgaruvchi kerak:

```
TELEGRAM_BOT_TOKEN=...
TELEGRAM_CHAT_ID=...
```

GitHub Pages statik bo'lgani uchun server alohida joylashadi (masalan Render).
Manzili `uz/index.html` ichida, `const api = ...` qatorida ko'rsatilgan.
`main.py` dagi CORS ro'yxatida Pages domeni bo'lishi shart.

## Tahrirlash

Matnlar to'g'ridan-to'g'ri HTML ichida — alohida tarjima fayli yo'q.
Bir narsani o'zgartirsangiz (sana, manzil, karta raqami), uchala faylda
ham o'zgartirishni unutmang.

Karta raqamlari:

| Til | Karta |
|-----|-------|
| uz | `uz/index.html` ichida, `copyCard1` / `copyCard2` |
| en, kor | 토스뱅크 · 1000-2706-3511 |

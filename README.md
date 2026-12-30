# Gadgets Mankind Automation Pipeline

End-to-end Python automation service that pulls videos from Telegram in chronological order, handles AI audio dubbing/transcription, manages affiliate links, and publishes to Instagram and Facebook.

## Key Modules

- `telegram_extractor.py` — Fetches queued videos via Telethon.
- `ai_dubber.py` — AI transcription, LLM processing, and voice synthesis (`groq`, `edge-tts`).
- `affiliate_manager.py` & `auto_dm.py` — Affiliate link mapping and messaging automation helpers.
- `publisher.py` — Meta Graph API publishing for Facebook and Instagram.
- `db_mongo.py` & `ist_time.py` — MongoDB tracking and Indian Standard Time (IST) logging.
- `app.py` & `log_streamer.py` — FastAPI web dashboard with live log streaming.

## Tech Stack

Python · FastAPI · Uvicorn · Telethon · Groq SDK · Edge TTS · PyMongo · Requests · Docker

## Setup

```bash
git clone https://github.com/lets-make-ashwani/gadgetsmankindautobot.git
cd gadgetsmankindautobot
pip install -r requirements.txt
cp .env.example .env
uvicorn app:app --host 0.0.0.0 --port 8000
```

## Environment Variables

See `.env.example`: `TELEGRAM_API_ID`, `TELEGRAM_API_HASH`, `TELEGRAM_CHANNEL`, `TELEGRAM_STRING_SESSION`, `GROQ_API_KEY`, `GROQ_TRANSCRIPTION_MODEL`, `GROQ_LLM_MODEL`, `GROQ_TTS_VOICE`, `META_PAGE_ID`, `META_PAGE_NAME`, `META_PAGE_TOKEN`, `META_INSTAGRAM_ID`, `META_INSTAGRAM_USERNAME`, `PIPELINE_ORDER`, `PIPELINE_INTERVAL_HOURS`, `AUTO_DUB_ENGLISH`, `POST_TO_INSTAGRAM`, `POST_TO_FACEBOOK`, `MONGODB_URI`, `MONGODB_DATABASE`.

## License

No license file is currently included in this repository. All rights reserved by the author unless otherwise specified.

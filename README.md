🌐 [Português (BR)](README.pt_BR.md) | [Español](README.es.md)

# Soc Ops — Social Bingo for Real-World Mixers

A lightweight FastAPI + Jinja2 app that turns networking into a simple, playful bingo: meet people who match the prompts and complete a line to win.

Why it matters
- Great icebreaker for meetups, workshops, and conferences
- Fully local, privacy-friendly; runs offline in a dev environment
- Easy to extend: questions, UI, and game rules are all editable

Quick demo
1. Start the app:

```bash
uv run uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
```

2. Open `http://localhost:8000` in your browser and click "Start Game".

Development checklist (required)
- lint
- build
- test

Features
- Generates a shuffled 5x5 bingo board with a free center
- Toggle squares via htmx-powered endpoints
- Server-side templates (Jinja2) and lightweight CSS/JS

Contributing
- Edit questions in `app/data.py` or add new templates in `app/static/templates`
- Run lint and tests before submitting PRs:

```bash
uv run ruff check . && uv run pytest
```

Docs & workshop
- Step-by-step workshop materials live in the `workshop/` folder for instructors and offline use.

License
- This project is MIT-licensed — see the `LICENSE` file.

Enjoy! If you'd like, I can add a preview GIF, badges, or a short demo script next.

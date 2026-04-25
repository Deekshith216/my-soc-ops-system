<div align="center">

🌐 [Português (BR)](README.pt_BR.md) | [Español](README.es.md)

# 🎱 Soc Ops

**Social Bingo for in-person mixers.**  
Find people who match the prompts, tap a square, and get 5 in a row to win!

[![Python](https://img.shields.io/badge/Python-3.13-3776ab?logo=python&logoColor=white)](https://www.python.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.115-009688?logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![HTMX](https://img.shields.io/badge/HTMX-2.x-36c?logo=htmx&logoColor=white)](https://htmx.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

</div>

---

## ✨ What is Soc Ops?

Soc Ops turns awkward icebreakers into an addictive game. Each player gets a unique **5×5 bingo board** packed with fun social prompts — *"has a pet"*, *"speaks 3+ languages"*, *"has been skydiving"*. Mingle, find matches, tap your board, and shout **BINGO!**

Perfect for:
- 🏢 Team all-hands & company mixers
- 🎓 Classroom icebreakers
- 🎉 Parties and social events
- 🤝 Networking events and conferences

---

## 🛠️ Tech Stack

| Layer | Technology |
|-------|-----------|
| Backend | [FastAPI](https://fastapi.tiangolo.com/) + [Uvicorn](https://www.uvicorn.org/) |
| Templating | [Jinja2](https://jinja.palletsprojects.com/) |
| Interactivity | [HTMX](https://htmx.org/) (no heavy JS framework) |
| Styling | Custom CSS utility classes |
| Session | Cookie-based sessions via [Starlette](https://www.starlette.io/) |
| Testing | [pytest](https://pytest.org/) + [httpx](https://www.python-httpx.org/) |
| Linting | [Ruff](https://docs.astral.sh/ruff/) |

---

## 🚀 Quick Start

```bash
# 1. Clone the repo
git clone https://github.com/Deekshith216/my-soc-ops-system.git
cd my-soc-ops-system

# 2. Install dependencies
pip install -e ".[dev]"

# 3. Run the app
soc-ops
```

Open your browser at **http://localhost:8000** and start playing!

---

## 🎮 How to Play

1. **Start a game** — each player gets a uniquely shuffled bingo board
2. **Mingle** — walk around and find people who match the prompts on your squares
3. **Tap a square** — mark it off when you find a match
4. **Get 5 in a row** — complete a row, column, or diagonal to win
5. **BINGO!** 🎉 — a celebration modal pops up for the winner

> The center square is always a **FREE SPACE** — already marked for you!

---

## 🔧 Development

```bash
# Lint
ruff check .

# Test
pytest

# Run with hot-reload
uvicorn app.main:app --reload
```

---

## 📚 Lab Guide

This project is also used in the **GitHub Copilot Dev Days** workshop. Follow the steps below to build it from scratch using AI-assisted development:

| Part | Title | Description |
|------|-------|-------------|
| [**00**](https://copilot-dev-days.github.io/agent-lab-python/docs/step.html?step=00-overview) | Overview & Checklist | Prerequisites and what you'll build |
| [**01**](https://copilot-dev-days.github.io/agent-lab-python/docs/step.html?step=01-setup) | Setup & Context Engineering | Dev container, instructions, and Copilot context |
| [**02**](https://copilot-dev-days.github.io/agent-lab-python/docs/step.html?step=02-design) | Design-First Frontend | Build the UI with GitHub Copilot |
| [**03**](https://copilot-dev-days.github.io/agent-lab-python/docs/step.html?step=03-quiz-master) | Custom Quiz Master | Add a custom agent for quiz prompts |
| [**04**](https://copilot-dev-days.github.io/agent-lab-python/docs/step.html?step=04-multi-agent) | Multi-Agent Development | Orchestrate multiple Copilot agents |

> 📝 Lab guides are also available in the [`workshop/`](workshop/) folder for offline reading.

---

## 🤝 Contributing

Contributions are welcome! Please read [CONTRIBUTING.md](CONTRIBUTING.md) before opening a pull request.

---

## 📄 License

[MIT](LICENSE) © Deekshith216

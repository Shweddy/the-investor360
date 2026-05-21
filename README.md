<div align="center">

# 📈 The Investor360

**An Obsidian-based investment journal where Claude acts as your senior analyst.**

Track companies, earnings, thesis evolution, and trades with a structured framework that prevents emotional decisions.

[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Built for Obsidian](https://img.shields.io/badge/built%20for-Obsidian-7c3aed)](https://obsidian.md)
[![Powered by Claude](https://img.shields.io/badge/powered%20by-Claude-d97757)](https://claude.com/claude-code)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)
![Status: alpha](https://img.shields.io/badge/status-alpha-orange)

[Quick Start](#-quick-start) · [Features](#-features) · [How It Works](#-how-it-works) · [Roadmap](#-roadmap) · [Contributing](#-contributing)

</div>

---

## 🚀 Quick Start

```bash
# 1. Clone into your Obsidian vaults folder
git clone https://github.com/YOUR_USERNAME/the-investor360.git
cd the-investor360

# 2. Open as a vault in Obsidian
#    File → Open Vault → select this folder

# 3. Install Claude Code
npm install -g @anthropic-ai/claude-code
claude

# 4. Try a workflow
> ingest this Q1 transcript for $TICKER   # paste a transcript
> prep me for $TICKER earnings
> what should I buy with $500 new capital?
```

> 💡 **No Claude Code?** You can also use Claude Desktop and point it at this folder, or call the API directly. See [docs/how-to-use.md](docs/how-to-use.md).

---

## 💡 The Pitch

Most investors track positions in a spreadsheet and forget the *reasoning* behind every trade three months later. **The Investor360** is an opinionated knowledge system that makes Claude do the boring-but-essential work: ingesting earnings, maintaining thesis trackers, flagging risk-register changes, and forcing a written decision *before* any buy or trim.

Think of it as **GitHub for your investment thinking** — every decision is committed, every thesis evolution is logged, every quarter you can grade your own process.

---

## ✨ Features

- 🧠 **Claude as senior analyst** — [`CLAUDE.md`](CLAUDE.md) defines workflows, decision frameworks, and behavioral rules. Claude reads it at every session start.
- 📂 **8 battle-tested templates** — master company notes, thesis trackers, earnings archives, risk registers, decision journals, portfolio dashboards, daily logs.
- 🗳️ **Structured decision framework** — buy / add / hold / trim / exit with conviction scores, action triggers written *before* earnings, and a 3-month process scorecard.
- 📊 **Live portfolio dashboard** — cost basis, P&L, sector/risk concentration flags, position-level action triggers.
- 📞 **Pre-earnings prep automation** — Claude pulls last 4 quarters, last thesis state, and active risks; outputs a 5-point watch list with positive/negative surprise definitions.
- 🚨 **Risk register kill-switches** — defined exit conditions per position so panic doesn't drive trades.
- 📓 **Append-only activity log** — `ACTIVITY_LOG.md` is the source of truth for what happened and when.

---

## 📸 Screenshots

> Drop screenshots into `docs/screenshots/` and reference them here once you have your own data.

| Portfolio Dashboard | Decision Journal | Earnings Archive |
|:---:|:---:|:---:|
| ![Dashboard](docs/screenshots/dashboard.png) | ![Decision](docs/screenshots/decision.png) | ![Earnings](docs/screenshots/earnings.png) |

---

## 🧭 How It Works

```
┌──────────────────────────────────────────────────────────┐
│  CLAUDE.md (the brain) ◀── Claude reads at every session │
└──────────────────────────────────────────────────────────┘
                          │
   ┌──────────────────────┼──────────────────────┐
   ▼                      ▼                      ▼
templates/           vault folders         ACTIVITY_LOG.md
(blueprints)         (your data)           (audit trail)
```

1. **Set up your universe** — drop a company into `01-universe/` using `templates/01-master-company-note.md`
2. **Move to active or watchlist** — `02-active-positions/` or `03-watchlist/`
3. **Each earnings:** ask Claude to ingest the transcript → updates Earnings Archive + Thesis Tracker + Risk Register + Daily Log + Activity Log in one pass
4. **Each trade:** write a Decision Journal entry *before* clicking buy; review the scorecard 3 months later

Read [docs/how-to-use.md](docs/how-to-use.md) for the full ingest / pre-call / decision / lint flows.

---

## 📁 Repo Structure

```
the-investor360/
├── CLAUDE.md                    # Operating schema — the brain
├── docs/
│   ├── how-to-use.md            # Onboarding + workflows
│   └── screenshots/             # README screenshots
├── templates/                   # 8 markdown blueprints
├── examples/                    # Filled-in fictitious "DEMO Corp"
├── vault-structure/             # Empty folders for your data
│   ├── 01-universe/
│   ├── 02-active-positions/
│   ├── 03-watchlist/
│   ├── 04-earnings-archive/
│   ├── 05-sector-maps/
│   ├── 06-portfolio/
│   └── 07-daily-log/
└── .github/                     # Issue + PR templates
```

When you start using it, your real data goes into `vault-structure/*` — those folders are **gitignored** so your personal portfolio never leaks.

---

## 🛠️ Tech Stack

- **[Obsidian](https://obsidian.md)** — vault host (free, local-first, markdown)
- **[Claude](https://claude.com)** via Claude Code, Claude Desktop, or API — the analyst
- *(Optional)* **[financial-datasets MCP](https://financialdatasets.ai)** — for live prices and fundamentals
- *(Optional)* **Obsidian Calendar plugin** — for daily-log navigation
- *(Optional)* **Obsidian Dataview plugin** — for portfolio queries

---

## 🗺️ Roadmap

- [ ] Dataview query library for portfolio analytics
- [ ] Pre-built sector map templates (Cloud, GLP-1, Semis, etc.)
- [ ] Optional MCP server for broker cost-basis sync
- [ ] CLI tool: `investor360 ingest <pdf>` → auto-update vault
- [ ] Backtest harness for the decision framework
- [ ] Community-contributed sector maps & thesis libraries

---

## 🤝 Contributing

Contributions welcome — see [CONTRIBUTING.md](CONTRIBUTING.md).

Good first issues are tagged [`good first issue`](https://github.com/YOUR_USERNAME/the-investor360/labels/good%20first%20issue). Some ideas:
- Add a sector map template for a sector you know
- Translate `CLAUDE.md` to another language
- Improve a template (PR with rationale)
- Add Dataview queries for portfolio analytics

---

## ⚠️ Disclaimer

**This is not financial advice.** The author is not a registered investment advisor. The frameworks and templates here are personal knowledge-management tools, not recommendations. Investing involves risk of loss. Do your own research.

---

## 📜 License

[MIT](LICENSE) — free for personal and commercial use.

---

## ⭐ Star History

[![Star History Chart](https://api.star-history.com/svg?repos=YOUR_USERNAME/the-investor360&type=Date)](https://star-history.com/#YOUR_USERNAME/the-investor360&Date)

---

<div align="center">
Built with ❤️ by investors, for investors. Not financial advice.
</div>

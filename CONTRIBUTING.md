# Contributing to The Investor360

Thanks for your interest! This project is built by investors, for investors. PRs, issues, and discussions are all welcome.

---

## 🎯 What's in Scope

We're building a **knowledge-management framework**, not a stock-picking tool. Good contributions:

- **New templates** for things we don't cover (sector maps, banking-specific metrics, REIT models, etc.)
- **Improvements to existing templates** with a written rationale
- **Workflow documentation** — better explanations of how to use Claude with the vault
- **Dataview query libraries** for portfolio analytics
- **Translations** of `CLAUDE.md` and `docs/how-to-use.md`
- **Bug fixes** in markdown formatting, broken links, etc.

Out of scope:
- Specific stock recommendations
- Backtests on personal portfolios
- Anything that requires uploading personal financial data

---

## 🚀 How to Contribute

### 1. Found a bug or have a small fix?

Open a PR directly. Reference the file you changed and why in the description.

### 2. Want to add a new template?

1. Open an issue first describing the use case
2. Wait for a maintainer 👍 (avoids duplicate work)
3. Use the existing templates as style reference (frontmatter, headers, callout boxes)
4. Add to the README features list
5. Open the PR

### 3. Want to improve `CLAUDE.md`?

`CLAUDE.md` is the operating schema — changes here affect everyone's Claude behavior. Be specific:
- What workflow / decision / output does this change?
- Why is the new version better?
- Have you tested it in a real Claude session? Paste the before/after if possible.

---

## 🧪 Testing Your Changes

There's no automated test suite (markdown can't really be tested), but we ask that you:

1. **Open the vault in Obsidian** and verify all internal links still resolve
2. **Run one Claude session** and ask it to use your new template — confirm it produces sensible output
3. **Check for accidental personal data** — `git diff` before pushing

---

## 🔒 Security & Privacy

- **Never** commit real portfolio data
- **Never** commit API keys, tokens, or credentials
- All examples must use fictitious tickers (`DEMO`, `EXAMPLE`, etc.)
- If you spot a leak in a PR, ping a maintainer immediately — don't merge

---

## 💬 Style

- Markdown: keep lines wrapped around 100 chars (loose; don't fight your editor)
- Headings: use sentence case in body, Title Case in section headers
- Emojis: sparingly, for visual scanning (📂, ⚠️, ✅, 🔴)
- Numbers: always specific. "Revenue grew 28% YoY to $430M" beats "strong revenue growth"

---

## 📜 Code of Conduct

By participating, you agree to abide by the [Code of Conduct](CODE_OF_CONDUCT.md).

---

## ❓ Questions

Open a [GitHub Discussion](https://github.com/YOUR_USERNAME/the-investor360/discussions) — chat is better than 5 small issues.

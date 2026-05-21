# Workflows

The four standard workflows you'll use with Claude. Each one references `CLAUDE.md` for the canonical definitions.

---

## 1. Ingest a New Source

When you have an earnings transcript, press release, or filing:

```
ingest this [Q1 2026 transcript / press release / 10-K] for $TICKER

[paste content]
```

Claude will:
1. Update `04-earnings-archive/$TICKER — Earnings Archive.md` with the new quarter
2. Update the master note (`01-universe/` or `02-active-positions/`)
3. Update the Thesis Tracker if the bull/bear balance shifted
4. Update the Risk Register if new risks emerged
5. Append to `ACTIVITY_LOG.md`

---

## 2. Pre-Earnings Preparation

Before an earnings call:

```
prep me for $TICKER earnings on [date]
```

Claude will produce a structured brief:
- What management promised last quarter
- 5 things to watch (with good / bad thresholds)
- Positive and negative surprise definitions
- Decision framework per outcome
- A smart analyst question to ask
- Cross-print implications for other positions

---

## 3. Buy / Sell / Hold Decision

Before any trade:

```
should I [buy / add / trim / exit] $TICKER? I have $X to deploy.
```

Claude will:
1. Read the master note, Thesis Tracker, Risk Register, last 2 earnings
2. Apply the decision framework
3. Output: signal, conviction (1-10), sizing guidance, key risks, what would change the view

**You then write a Decision Journal entry before clicking buy.**

---

## 4. Wiki Lint (Health Check)

Quarterly or on demand:

```
run a wiki lint
```

Claude will check for:
- Stale `last-updated` frontmatter
- Orphan notes (not linked anywhere)
- Contradictions between master note / Thesis Tracker / Risk Register
- Missing cross-links

---

## The Append-Only Activity Log

Every workflow ends with an entry in `ACTIVITY_LOG.md` in the format:

```
## [YYYY-MM-DD] <action> | <description>
```

Actions: `ingest` | `pre-call` | `decision` | `lint` | `query` | `update` | `init`

This is the audit trail. Never edit past entries — only append new ones.

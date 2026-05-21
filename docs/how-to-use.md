# How to Use — The Investor360

> Your personal fund management second brain. Claude maintains the wiki. You direct the analysis and make the decisions.

---

## 🚀 Starting a Session

Open Claude Code in this vault directory. Claude will read `CLAUDE.md` and `index.md` automatically to orient itself. You don't need to explain the system each time — just say what you want to do.

---

## 📌 The 6 Things You'll Do Most Often

### 1. Add a New Stock

**You say:**
```
Add $TICKER to the watchlist. Here's what I know about them: [brief description]
```
or just:
```
Add $TSLA to the watchlist
```

**Claude does:**
- Creates master note in `03-watchlist/`
- Creates Earnings Archive in `04-earnings-archive/`
- Creates Thesis Tracker and Risk Register in `06-portfolio/`
- Updates `index.md` and appends to `log.md`

---

### 2. Ingest an Earnings Transcript or Press Release

**You do:** Paste the transcript or press release text directly into the chat.

**You say:**
```
Ingest this for $TICKER Q1 2026
```

**Claude does:**
- Scores the earnings call (beat quality, guidance, tone, demand signals, margins, narrative)
- Updates `04-earnings-archive/$TICKER — Earnings Archive.md`
- Updates the master company note
- Checks if the bull/bear balance shifted → updates Thesis Tracker
- Flags any new or resolved risks → updates Risk Register
- Gives you a clear signal: Add / Hold / Trim / Exit

---

### 3. Prepare for an Upcoming Earnings Call

**You say:**
```
Prep me for $TICKER earnings
```
or
```
What should I watch for in NET's Q1 2026 call?
```

**Claude does:**
- Reads the last 4 quarters from Earnings Archive
- Reads Thesis Tracker (what's the current bull/bear balance?)
- Reads Risk Register (what risks are active?)
- Outputs a structured Pre-Earnings Brief:
  - What management promised last quarter
  - 5 specific things to watch (with thresholds for good/bad)
  - What would be a positive surprise
  - What would be a negative surprise
  - The smart analyst question to ask

---

### 4. Get a Buy / Sell / Hold Decision

**You say:**
```
Should I buy NET here at $95?
```
or
```
I'm thinking of trimming my NVDA position. What does the thesis say?
```

**Claude does:**
- Reads master note, Thesis Tracker, Risk Register, last 2 earnings
- Applies the Decision Framework from `CLAUDE.md`
- Outputs: Signal | Conviction (1–10) | Sizing guidance | Key risks | What would change the view

**Signal scale:**

| Signal | Meaning |
|--------|---------|
| STRONG BUY | Risk/reward >3:1, catalyst visible, thesis intact |
| BUY | Risk/reward >2:1, thesis intact, reasonable valuation |
| ADD | Already own, thesis confirmed, opportunistic add |
| HOLD | Thesis intact, no near-term catalyst or valuation full |
| WATCH | On radar, thesis forming, not ready |
| TRIM | Position oversized or valuation at full value |
| EXIT | Thesis broken or kill switch triggered |
| AVOID | Bear case clearly dominant |

---

### 5. Log a Trade Decision

**You say:**
```
I bought 200 shares of NET at $92. Log this decision.
```

**Claude does:**
- Creates a Decision Journal entry in `06-portfolio/Decision Journal.md`
- Prompts you for the emotion check and reasoning
- Moves the stock from Watchlist to Active Positions if it's a new buy
- Updates frontmatter tags across all linked notes

---

### 6. Run a Portfolio Review

**You say:**
```
Run a monthly portfolio review
```
or
```
Which of my positions has the weakest thesis right now?
```

**Claude does:**
- Reads all Active Position notes
- Reads all Thesis Trackers (bull/bear balance, signpost status)
- Checks for concentration risk, sector overlap, weakest links
- Outputs a ranked list by thesis strength + recommended actions

---

## 🗓️ Ritual Calendar

### Weekly (10 minutes)
- [ ] Check upcoming earnings: *"What earnings do I have coming up this week?"*
- [ ] Any position moved >5%: *"NET dropped 8% today. What does the thesis say?"*
- [ ] Write a daily log note if something notable happened

### Before Each Earnings Call
- [ ] *"Prep me for $TICKER earnings"* → Read the pre-call brief
- [ ] Have the transcript or press release ready to paste on earnings day

### Earnings Day
- [ ] Paste transcript → *"Ingest this for $TICKER Q_ YYYY"*
- [ ] Read Claude's summary in the Earnings Archive
- [ ] Make a position decision: Add / Hold / Trim / Exit

### Monthly (30 minutes)
- [ ] *"Run a monthly portfolio review"*
- [ ] Update thesis strength scores manually if anything changed
- [ ] Review your Decision Journal entries

### Quarterly (1 hour)
- [ ] *"Run a lint pass on the vault"* — Claude checks for stale data, gaps, contradictions
- [ ] Read through your Decision Journal pattern review section
- [ ] Thesis rewrites for any positions where the story changed

---

## 💬 Useful Prompts

### Earnings Analysis
```
Ingest this earnings transcript for $TICKER Q1 2026. Give me:
1. Beat/miss on EPS and revenue
2. The 3 most important things management said
3. Guidance direction
4. Management tone (confident / cautious / defensive)
5. Biggest risk mentioned
6. What the market might be missing
7. Your signal: Add / Hold / Trim / Exit
```

### Thesis Stress Test
```
Challenge my thesis on $TICKER. What assumptions am I making that
could be wrong? What data would disprove this thesis? Grade it A–F.
```

### Competitor Compare
```
Compare $TICKER with [Competitor 1] and [Competitor 2].
Who is winning and why? Where is $TICKER's competitive advantage
weakest?
```

### Valuation Check
```
$TICKER trades at $__ today. EV/NTM revenue is __x, NTM P/E is __x.
Growth is ~__% YoY. Is this cheap, fair, or expensive? What price
would represent a good entry?
```

### Risk Scan
```
Play devil's advocate on my $TICKER position. What are the top 3 risks
I might be underestimating? For each: how likely, early warning signs,
what to do if it happens.
```

---

## 📂 Where Everything Lives

| What | Where |
|------|-------|
| Master company notes | `01-universe/` (researched) or `02-active-positions/` (owned) |
| Watchlist | `03-watchlist/` |
| Earnings history | `04-earnings-archive/` |
| Sector landscapes | `05-sector-maps/` |
| Thesis Trackers + Risk Registers + Decision Journal | `06-portfolio/` |
| Daily market observations | `07-daily-log/` |
| Copy-paste Claude prompts | `templates/08-Claude-Prompts-Cheat-Sheet.md` |

---

## 🔌 Obsidian Plugins Worth Installing

| Plugin | Why |
|--------|-----|
| **Dataview** | Auto-generates tables from your note frontmatter (Portfolio Dashboard uses this) |
| **Templater** | One keystroke to create a new company note from the master template |
| **Calendar** | Visual calendar view linked to your Daily Log notes |
| **Obsidian Web Clipper** | Browser extension — clips web articles to markdown in one click |
| **Graph view** (built-in) | See how your notes connect — great for spotting orphan pages |

---

## ⚙️ How Claude Keeps the Wiki Healthy

Every session, Claude:
- Reads `CLAUDE.md` (operating rules) and `index.md` (what exists) before acting
- Updates the relevant notes after every ingest or decision
- Appends to `log.md` so there's always an audit trail
- Updates frontmatter (ticker, signal, conviction, last-updated) so Dataview dashboards stay current

Periodically ask: *"Run a lint pass"* — Claude will flag stale notes, missing cross-links, contradictions between Thesis Trackers and Earnings Archives, and suggest what to research next.

---

> **The rule:** Every good analysis should end up in the wiki, not disappear into chat history. If Claude gives you a useful answer, say *"file that as a note"* and it will be saved.

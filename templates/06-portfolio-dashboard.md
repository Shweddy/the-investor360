# 📊 Portfolio Dashboard

> **Last Updated:**
> **Next Full Review:**
> **Total Positions:**

---

## 🟢 Active Positions Overview

_This table auto-populates if you use the Dataview plugin and tag your notes with #active._

```dataview
TABLE conviction, sector, last-updated
FROM #active
SORT conviction DESC
```

---

## 👀 Watchlist

```dataview
TABLE sector, bull-case-strength, bear-case-strength
FROM #watchlist
SORT bull-case-strength DESC
```

---

## 📅 Upcoming Earnings

```dataview
TABLE next-earnings-date, pre-call-prep-done
FROM #active OR #watchlist
WHERE next-earnings-date
SORT next-earnings-date ASC
```

---

## 📈 Recent Earnings Results

```dataview
TABLE quarter, beat-or-miss, guidance-direction, action-taken
FROM #earnings-2025
SORT date DESC
LIMIT 10
```

---

## ⚠️ Risk Heat Map

```dataview
TABLE overall-risk-level, biggest-risk, position-size
FROM #active
SORT overall-risk-level DESC
```

---

## 🗓️ Weekly Checklist

- [ ] Write daily log entry
- [ ] Check upcoming earnings calendar
- [ ] Review any stock that moved more than 5%
- [ ] Update watchlist with new ideas
- [ ] Read one earnings transcript with Claude

## 🗓️ Monthly Checklist

- [ ] Full portfolio review with Claude
- [ ] Update all risk registers
- [ ] Review decision journal entries
- [ ] Check sector allocation balance
- [ ] Update thesis strength scores

## 🗓️ Quarterly Checklist

- [ ] Pattern review across all earnings
- [ ] Thesis rewrite for any changed stories
- [ ] Decision journal pattern analysis
- [ ] Position sizing review
- [ ] Watchlist cleanup

---

## 📝 Quick Notes

_Drop random thoughts and market observations here during the week._

-


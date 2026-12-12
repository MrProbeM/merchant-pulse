# Merchant Pulse

**Survey builder for merchant financing.**

Merchant Pulse helps financing teams assess merchants who have little formal documentation. It turns a short Bangla/English survey into a consistent risk signal that credit teams can act on, without ever showing the score to the merchant or the agent collecting it.

**Live prototype:** https://yeasinahammed.com/merchant-pulse/
**One-page product note:** https://yeasinahammed.com/merchant-pulse/note/

## What it does

- **Dashboard** of surveys, responses, and scoring outcomes
- **Create from template** so a new financing survey starts in minutes
- **Builder** with 10 Bangla/English questions designed for merchants with limited formal records
- **Scoring engine** with weighted criteria (25/25/20/15/15) and clear bands: 70+ proceed, 40-69 review, below 40 decline
- **Audience targeting** (for example, 18,420 of 200,000 merchants matched)
- **Delivery preview** showing exactly what the merchant sees on their phone
- **Review and test** before publish, so scoring mistakes are caught before real merchants answer

## Design principles

- **Scores are never visible to merchants or agents.** The survey feels like a conversation, not an exam, which keeps answers honest.
- **Bangla first.** Questions are written the way merchants speak, with English alongside for the credit team.
- **Built for thin-file merchants.** The questions probe business reality (stock, sales rhythm, supplier relationships) instead of documents many merchants do not have.

## Repository contents

| File | What it is |
| --- | --- |
| `index.html` | The full interactive prototype (single file, open in a browser) |
| `docs/one-page-note.html` | The one-page A4 product note: problem, solution, scoring model, rollout |
| `docs/one-page-note-outline.md` | Note outline |

## Tech stack

- Single-file HTML/CSS/JavaScript prototype, no build step
- Bilingual Bangla/English interface

---

Built by **Yeasin Ahammed**, Product Manager, Dhaka.
[yeasinahammed.com](https://yeasinahammed.com) · [LinkedIn](https://www.linkedin.com/in/yeasin-ahammed)

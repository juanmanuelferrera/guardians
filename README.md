# Guardians — Paper & Oral Preservation of Śrīla Prabhupāda’s Books

A decentralized, non-hierarchical network of people preserving Śrīla Prabhupāda’s original printed books in real homes across generations—trusting good people to carry it forward without central control, anchored by the immutable [Vedabase Nickel Medallion](https://medallion.vedabase.cc).

- **Website:** https://guardians.vedabase.cc
- **Repository:** https://github.com/juanmanuelferrera/guardians

## How it works

1. **Get an original printed book:** an unedited printing from Śrīla Prabhupāda’s time, a verified faithful reprint, or a local print from `vedabase.cc`.
2. **Check the edition & tuck the 1-page sheet inside:** another Guardian checks your copy in person (emailing 2–3 photos is only temporary at launch until local guardians exist).
3. **Keep it safe & open it once a year:** dry place out of direct sun; check the pages and recite daily mantras + 3–5 favorite verses with the book open.
4. **Pass it on — and welcome others:** name your successor, never sell or throw the book away, and once your own copy is checked you can check another person’s copy too.

Beneath the paper layer sits the immutable [Vedabase Nickel Medallion](https://medallion.vedabase.cc) (2.6 cm *Bhagavad-gītā* disc and 2.8 cm double-sided 22-book disc) as the multi-millennia reference whenever a reading is in doubt.

## Contents

| File | Description |
|---|---|
| `index.html` | Self-contained bilingual (EN/ES) overview with 4 illustrated steps and initial photo-check form. |
| `manual.html` | Bilingual (EN/ES), printable 1-page Guardian’s Sheet (`/manual`). |
| `GUARDIAN-MANUAL.md` | 1-page Guardian’s Sheet (English). |
| `MANUAL-DEL-GUARDIAN.md` | 1-page Guardian’s Sheet (Spanish). |
| `PROGRESS.md` | Current status and simplified model notes. |

## Usage & deployment

No build step or dependencies are required.

- **Local preview:** open `index.html` in any web browser (use `?lang=es` or the top toggle for Spanish).
- **Deploy to Cloudflare Pages:**

```bash
npx wrangler pages deploy . --project-name paper-guardians --branch main --commit-dirty=true
```

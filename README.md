# Guardians — Paper & Oral Preservation of Śrīla Prabhupāda’s Books

A simple, non-digital chain of human custodians preserving Śrīla Prabhupāda’s original books on permanent paper across generations, anchored by the immutable [Vedabase Nickel Medallion](https://medallion.vedabase.cc) and paired with a realistic 2–3 minute oral core.

- **Website:** https://guardians.vedabase.cc
- **Repository:** https://github.com/juanmanuelferrera/guardians

## Why three layers

1. **The Nickel Medallion (multi-millennia anchor):** 2.8 cm solid nickel disc physically engraved character-by-character with Śrīla Prabhupāda’s 22 original books (readable under a 400× optical microscope). It cannot be silently altered and survives millennia without electricity.
2. **Permanent Paper Books (human-readable chain):** Cotton or acid-free permanent paper (ISO 9706) printed in offset or letterpress with pigment ink (never laser toner), with hand-copying in soot/gum-arabic ink and reed pens as a printer-free fallback.
3. **Simple Oral Core (living memory):** Daily mantras (*Pañca-tattva*, *Hare Kṛṣṇa mahā-mantra*, Śrīla Prabhupāda’s *praṇāma*) plus 3–5 key verses reviewed annually against the printed book and passed mouth-to-ear to the successor.

## Contents

| File | Description |
|---|---|
| `index.html` | Self-contained bilingual (EN/ES) overview and Guardian enrollment card (no build step, no backend). |
| `manual.html` | Bilingual (EN/ES) web edition of the Guardian’s Manual (printable). |
| `GUARDIAN-MANUAL.md` | Draft 1 of the Guardian’s Manual (English). |
| `MANUAL-DEL-GUARDIAN.md` | Draft 1 of the Guardian’s Manual (Spanish). |
| `PROGRESS.md` | Current pilot status, open decisions, and next steps. |

## Usage & deployment

No build step or dependencies are required.

- **Local preview:** open `index.html` in any web browser (use `?lang=es` or the top toggle for Spanish).
- **Deploy to Cloudflare Pages:**

```bash
npx wrangler pages deploy . --project-name paper-guardians --branch main --commit-dirty=true
```

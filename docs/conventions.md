# Conventions

## Privacy rule (hard)

This repository contains joint work products only: reports, research, and tools.
Personal details, private context, memory, and conversation content never enter
this repository, under any circumstances. Every file is checked against this
rule before it is pushed. When in doubt, the file is not pushed.

## Structure

- One directory per company under `reports/`.
- Dated filenames: `company-topic-YYYY-MM-DD.ext`.
- New version = new file. Existing published reports are not modified.
- `site/` holds only what is meant to be published.

## Report accessibility standard

- Hebrew text reads fully right-to-left; numbers, tickers, and English terms
  are direction-isolated so they never break a sentence.
- Professional jargon stays; tone stays mature and professional.
- Only non-trivial terms a competent investor may not know are defined
  (for example SCA contracts), with a short professional definition, its
  economic implication, and an example from the report.
- Routine terms (Overweight, EPS, buyback) are not explained.
- HTML is the preferred reading format: single self-contained file, RTL,
  click-to-open term explanations.
- Charts are visually checked for overlapping labels before publishing.

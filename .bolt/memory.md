# Project memory

## Product intent & audience

- **BizSakhi AI** – Voice bookkeeping web app for women entrepreneurs in India (AICW Fellowship 2026 student project, Chanakya University).
- Audience: women running home-based businesses (tiffin, tailoring, handicrafts) with no written records; first-time digital users; Hindi/regional language speakers.
- Core value: speak daily sales/expenses in Hinglish → ledger, profit, price suggestion, loan-readiness report.
- Single-page, single-file site (HTML/CSS/vanilla JS), built as `index.html` replacing the Vite starter.

## Brand personality & voice

- Warm, friendly, trustworthy; simple Hinglish wording for low-literacy-digital users (e.g. "Bolo, hisaab apne aap ban jaayega", "Sample data load karo").
- Footer disclaimer: "Student prototype. Not a financial product." Loan report note: "Indicative only…"
- Honesty rules: no invented statistics/testimonials/user numbers; demo data always labelled "Sample data".

## Visual design & UX direction

- Palette: deep teal primary, marigold/saffron accent, soft cream background; light + dark mode toggle (chart recolours on theme change).
- Rounded cards, large readable text (min 16px), mobile-first layout.
- Accessibility: skip link, alt text, labelled controls, good contrast, keyboard friendly.
- Chart: Chart.js bar chart (sales vs expenses) loaded from cdnjs; redraws after load and on theme change.
- Mic button uses Web Speech API (hi-IN), graceful fallback message on unsupported browsers (works in Chrome/Edge).
- Print/Save-as-PDF on loan report prints only the report section.

## Decisions, constraints & rationale

- All data in memory only — no backend, no login, no persistence (explicit user rule; Supabase not wired up).
- Parser: simple JS rule-based parsing of Hinglish input (no real AI API); example sentence parses to Sale: tiffin 50 pcs ₹2,500 and Expense: sabzi atta ₹800; trailing punctuation trimmed from item names.
- Flow: text box + mic → parsed table rows → Confirm → running ledger (rows removable) → KPIs (Total Sales, Total Expenses, Net Profit, Profit Margin) update live.
- Price formula: price = cost / (1 − margin); example ₹40 / 20% → ₹50.
- Loan report computed from ledger: months of records, average monthly profit.
- Impact facts (user-supplied, kept as-is): ~3.07 crore women-led Udyam enterprises (28 Feb 2026); ~1.43 crore SHG savings-linked (FY 2024-25); SDG 8 primary (8.3, 8.10), SDG 5 & 9 secondary.
- Responsible AI section: synthetic data only, user confirms every entry, no personal data stored, AI figures verified against ledger.
- About: Nandini Singh, guide Hrishikesh Mahure, Chanakya University; placeholder GitHub and demo video links.

## Open questions & assumptions

- Web Speech API requires Chrome/Edge + internet; Hindi recognition accuracy for regional accents untested.
- GitHub and demo video links are placeholders awaiting real URLs.
- Ledger persistence intentionally omitted — may be revisited if user later wants saved history.
- Parser rule coverage limited; complex/multi-language sentences may need expansion.
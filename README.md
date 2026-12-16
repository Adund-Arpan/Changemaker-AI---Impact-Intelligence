# ImpactLens — intelligence for good

**AI Changemaker Cohort 2 | Option 1D: Impact Intelligence | Adund Arpan**

ImpactLens is a static, local-first decision-support prototype for a fictional education NGO, Udaan Learning Collective. It helps programme managers discover gaps between reach, activity and measured outcomes; investigate evidence; and choose practical next steps. It is not a claim of real social impact.

## Deploy on GitHub Pages (no build step)

1. Extract the ZIP. Create a new repository on GitHub (e.g. `impactlens`).
2. Upload the **contents** of the `ImpactLens` folder to the repository root, including `index.html`, `assets/`, `data/`, `.nojekyll`, `submission-note.pdf` and `README.md`. Do not upload a folder containing another folder with `index.html` inside it. Do not commit private NGO data.
3. Commit to `main`. In the repository go to **Settings → Pages → Build and deployment → Deploy from a branch**. Choose `main` and `/ (root)`, then Save.
4. Open the URL shown by GitHub Pages (normally `https://<username>.github.io/<repository>/`). Check the dashboard, upload the demo workbook and verify the archive. The site works without Node, npm, API keys or any paid service. GitHub Pages is static: imported files are stored only in each visitor's browser.
5. Submit the published URL and the separate one-page PDF at https://forms.gle/4DidwrGLYTV2Ziwm6. If hosting is not ready, the brief accepts a short screen recording instead.

Local preview: from the extracted folder run `python -m http.server 8000` and open `http://localhost:8000`. Opening `index.html` directly also works for core data analysis in a current browser, but persistence and browser AI may not work for `file://` URLs. For best results use current Chrome/Edge on HTTPS. No dependencies are fetched from a CDN.

## User journey

1. Story: a fictional NGO needs to understand if growing reach corresponds to better reading outcomes.
2. Intelligence: choose district, centre and focus month, then inspect trend charts and centre attention signals. Click chart dots or a centre row to change scope.
3. Understand: every signal shows a metric, evidence limitation and proposed investigation. The local question router is deterministic, not an LLM. Optional browser Prompt API (`LanguageModel`) can generate a narrative on compatible devices; if unavailable, copy the anonymised aggregate prompt into an AI assistant. Verify output against metrics. No AI results are prewritten or presented as generated.
4. Act: mark investigation actions complete, export an action plan and simulate additional attendance visits using a slider. This scenario is arithmetic, not a forecast.
5. Data lab: download `data/demo.xlsx` (1,200 synthetic cohort-month records; Guide worksheet included), edit it in Excel, then upload. Accepted data becomes active and recalculates every chart. Archive entries can be opened, renamed, exported and deleted; uploads create independent snapshots. View/search accepted rows, export active Excel or CSV, download a blank template or validation issues. Rejected rows are not part of the normalised archive; keep the original workbook for audit/recovery.

## Data contract

First row must contain the following columns (case-insensitive, order-independent). Use a worksheet named `Data` or the first worksheet. `field_note` is optional. Each row is one distinct district / centre / cohort / month; mutually exclusive cohorts within a month. Use anonymous IDs, not names, phone numbers or other personal data. Date values must be text in `YYYY-MM` format, not Excel date serials. Formulas must have cached values; use paste-as-values when possible. The lightweight XLSX parser supports standard tabular OOXML (ZIP stored/deflated, shared/inline strings), not password-protected workbooks, legacy `.xls`, macros or formula evaluation. CSV is an alternative. Limit: 15 MB, 50,000 data rows.

| Column | Meaning |
|---|---|
| month | YYYY-MM |
| district, centre, cohort_id | Anonymous group identifiers |
| enrolled | Monthly cohort enrolment |
| sessions | Cohort sessions delivered |
| expected_visits, attended_visits | Planned and attended learner-session visits; attended <= expected |
| assessed, proficient | Assessed learners and learners meeting a consistent reading threshold; proficient <= assessed <= enrolled; blank pair = unknown |
| volunteers | Cohort volunteer assignments, not unique volunteers |
| expense_inr | Allocated non-negative INR expenditure |
| field_note | Optional anonymised observation, not verified causal evidence |

Attendance = sum(attended visits) / sum(expected visits). Proficiency = sum(proficient) / sum(assessed) on complete pairs. Coverage = sum(assessed from complete pairs) / sum(enrolled). Zero denominator displays unknown. Monthly enrolment is not unique reach across multiple months. Cohort sessions are not unique centre sessions. Previous-month deltas require an immediately preceding calendar month. Reach and proficiency comparison uses the earliest available month before focus. Assessment comparisons require >=75% coverage and >=20 assessed learners in both periods. Illustrative centre attention thresholds: attendance <70%, coverage <75% or unknown, proficiency <40% with sufficient coverage and assessed count. Two or more signals = High. Thresholds are not validated or causal models.

## Privacy, persistence and limitations

All core processing happens in the browser. Dataset archives use IndexedDB; action checks use localStorage. No shared backend, login, synchronization, access controls or encrypted storage. Clear site data to delete archives; download snapshots for durability. Do not use sensitive or personal data in the demo or commit them to a public repo. Browser storage can be unavailable in private browsing and some local file contexts; in that case uploads work for the session only. The optional on-device LLM is browser-dependent and may need a model download. The copied prompt includes aggregate data and the typed question, so review it before sharing externally. Raw field notes are excluded from the AI prompt. No outcome or causal claims should be made from aggregate comparisons; assess comparability, missingness and possible confounders. For production, validate with programme teams, introduce configurable thresholds, mapping of arbitrary workbook schemas, secure multi-user storage, audit history, validated longitudinal assessments and a vetted AI service.

## Files

- `index.html` — responsive experience
- `assets/style.css` — visual design and animations
- `assets/engine.js` — validation, weighted KPI computation, signals
- `assets/workbook.js` — local Excel/CSV read, write, export
- `assets/app.js` — filters, interactions, archive, action plan, optional AI
- `data/demo.xlsx`, `data/demo.csv`, `data/demo.js` — same 1,200 synthetic records
- `submission-note.pdf` — required one-page reflection (review and personalize before submission)
- `demo-script.md` — optional recording script


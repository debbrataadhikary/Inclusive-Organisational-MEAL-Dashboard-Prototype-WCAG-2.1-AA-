# Inclusive Organisational MEAL System Prototype (WCAG 2.1 Level AA)

**Author:** Debbrata Kumar Adhikary (Organisational MEAL & Microsoft Power BI Data Architect)
**GitHub Repository:** https://github.com/debbrataadhikary/Inclusive-Organisational-MEAL-Dashboard-Prototype-WCAG-2.1-AA-
**Live Accessible Web Prototype (GitHub Pages):** https://debbrataadhikary.github.io/Inclusive-Organisational-MEAL-Dashboard-Prototype-WCAG-2.1-AA-/

> **Synthetic Data Notice:** All quantitative counts, stories, and audit figures in this repository are 100% synthetic demonstration data created to showcase inclusive organisational MEAL architecture, qualitative feminist learning, WCAG 2.1 Level AA engineering, Dynamic RLS, Separate Semantic Models (A & B), WG-SS (18+) and CFM (2 to 17) disaggregation, Unique ID deduplication, and small-cell privacy protection (`n < 5`). Zero real beneficiary records are included.

---

## Live 5-View Enterprise Prototype Features (`index.html`)

1. **Tab 1 — Programme Master & WG-SS/CFM Disaggregation (Model A):** Interactive slicers across Project Module, Geography/Setting (Urban/Rural/Char/Haor), Gender, WG-SS (18+) & CFM (2 to 17) / Infants (0 to 1), and Participant Type (preventing caregiver-child conflation); cross-module HMAC deduplication proof; `Show Data Table` toggles; live `<5 (Suppressed)` privacy masking; and UTF-8 BOM accessible CSV export.
2. **Tab 2 — Qualitative Outcomes, Feminist Voice & Participatory Learning Cycle:** Filterable **Advocacy Outcome Harvesting Register** pairing structural power shifts (Union Parishad budget seats, Upazila Hospital BdSL focal point, peer-led CFRM safety) with bilingual English/Bangla constituency quotes, plus a **Quarterly Participatory Sense-Making & Action Tracker** with community feedback formats (Easy-Read, Audio, BdSL).
3. **Tab 3 — Executive Org Dev & CFRM Firewall (Separate Semantic Model B):** Live **Power BI "View As Role" RLS Simulator** in the top bar. Switching from *Senior Management / ED* to *Programme & MEAL Staff* or *Field Staff (Khulna)* immediately locks Model B behind an access-restriction screen and filters Khulna geography, demonstrating physical workspace isolation and `<5 (Suppressed)` safeguarding protection.
4. **Tab 4 — Data Quality Assurance (DQA) & 7-Day Stability Monitor:** 7-day automated refresh stability tracker (`6/6 daily refreshes OK, 0 errors`), `0.00%` snapshot reconciliation scorecard, `5%` monthly back-check log, and automated Power Query/Kobo DQA exception rules.
5. **Tab 5 — Interactive 12-Field Indicator Reference Sheet (IRS) Explorer:** Inspect all 12 standardised IRS specification fields across Impact, Output, and CFRM indicators.
6. **Built-In Accessibility Controls:** Full WAI-ARIA keyboard tab navigation (`ArrowLeft/Right/Home/End`), `Skip to main content`, live `aria-live="polite"` Dynamic Alt-Text banner, bilingual **English / বাংলা** toggle (`Noto Sans Bengali` + `Nirmala UI`), dynamic text zoom (`100%` / `125%` / `150%`), and **Ultra High Contrast** mode.

---

## Companion Production Engineering Artifacts

| Path | Description |
|---|---|
| `index.html` | Zero-dependency, 5-tab accessible web prototype (offline & GitHub Pages ready). |
| `powerbi/DCF_Accessible_Theme_WCAG_AA.json` | Importable **Microsoft Power BI Desktop** custom theme JSON enforcing `Nirmala UI` Bangla typography and WCAG AAA/AA contrast ratios (`7.60:1` to `14.68:1`). |
| `powerbi/DAX_Accessible_MEAL_Measures.dax` | Production DAX measures: HMAC Unique ID `DISTINCTCOUNT`, WG-SS (18+) & CFM (2 to 17) bridge-safe logic, universal `n < 5` suppression, Dynamic DAX Alt-Text, and Dynamic RLS (`USERPRINCIPALNAME()`). |
| `kobo/Inclusive_MEAL_WGSS_CFM_Bilingual_XLSForm.xlsx` | Upload-ready bilingual (**English + Bangla**) linear TalkBack-safe **KoboToolbox XLSForm** with automatic age routing (`0 to 1` not classified, `2 to 4` CFM, `5 to 17` CFM, `18+` WG-SS) and informed consent / child assent logic. |
| `ACCESSIBILITY_STATEMENT.md` | Formal WCAG 2.1 Level AA Accessibility Statement with mathematically verified contrast ratios, keyboard controls, and third-party platform boundary documentation. |

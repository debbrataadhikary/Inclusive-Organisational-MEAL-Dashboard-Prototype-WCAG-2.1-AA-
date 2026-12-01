# WCAG 2.1 Level AA Accessible Inclusive MEAL System Prototype (Power BI, KoboToolbox & Web)

**Author:** Debbrata Kumar Adhikary (Organisational MEAL & Microsoft Power BI Data Architect)
**Live Accessible Demo (GitHub Pages):** `https://debbrataadhikary.github.io/wcag-inclusive-meal-powerbi-demo/`

> **Synthetic Data Notice:** All figures in this repository are 100% synthetic demonstration records created to showcase inclusive MEAL architecture, WCAG 2.1 Level AA engineering, WG-SS (18+) and CFM (2 to 17) disaggregation, Unique ID deduplication, and small-cell privacy protection (`n < 5`). Zero real beneficiary data is included.

---

## What Is Inside This Repository

| Path | Description |
|---|---|
| `index.html` | Interactive, keyboard-accessible, bilingual (**English / Bangla**) Inclusive MEAL Dashboard prototype demonstrating Dynamic ARIA Alt-Text, `Show Accessible Data Table` toggles, `n < 5` small-cell suppression, and multi-project deduplication. |
| `powerbi/DCF_Accessible_Theme_WCAG_AA.json` | Importable **Microsoft Power BI Desktop** JSON theme enforcing `Nirmala UI` Bangla-safe typography and WCAG AAA/AA contrast ratios (`>= 7.6:1` primary palette). |
| `powerbi/DAX_Accessible_MEAL_Measures.dax` | Production DAX measures: HMAC Unique ID `DISTINCTCOUNT`, WG-SS (18+) & CFM (2 to 17) bridge-safe disaggregation, universal `n < 5` suppression, Dynamic DAX Alt-Text, and Dynamic RLS. |
| `kobo/Inclusive_MEAL_WGSS_CFM_Bilingual_XLSForm.xlsx` | Upload-ready bilingual (**English + Bangla**) linear TalkBack-safe **KoboToolbox XLSForm** with automatic age routing (`0 to 1` not classified, `2 to 4` CFM, `5 to 17` CFM, `18+` WG-SS) and informed consent/assent logic. |
| `ACCESSIBILITY_STATEMENT.md` | Formal WCAG 2.1 Level AA Accessibility Statement with mathematically verified contrast ratios, keyboard controls, and platform boundary documentation. |

---

## Quick Verification Guide

1. **Test Keyboard & Screen-Reader Accessibility:** Open `index.html` (or the live GitHub Pages link), press `Tab` from the top of the page to trigger the **Skip to main content** link, switch between **English (EN)** and **বাংলা (BN)**, filter to **Hijra / Gender-Diverse** or **Infants Ages 0 to 1** to see live `<5 (Suppressed)` privacy masking, and toggle **Show Accessible Data Table** on either chart.
2. **Import Power BI Accessible Theme:** In Power BI Desktop, go to `View -> Themes -> Browse for themes` and select `powerbi/DCF_Accessible_Theme_WCAG_AA.json`.
3. **Import KoboToolbox XLSForm:** Upload `kobo/Inclusive_MEAL_WGSS_CFM_Bilingual_XLSForm.xlsx` directly into KoboToolbox (`New Project -> Upload an XLSForm`) to test bilingual Enketo and Android KoboCollect (TalkBack-safe) rendering.

# WCAG 2.1 Level AA Accessibility Statement

**Project:** Inclusive Organisational MEAL Dashboard Prototype & Power BI / KoboToolbox Accessibility Kit
**Author:** Debbrata Kumar Adhikary (Organisational MEAL & Microsoft Power BI Data Architect)
**Standard Target:** Web Content Accessibility Guidelines (WCAG) 2.1 Level AA
**Dataset Notice:** 100% Synthetic Demonstration Dataset (zero real beneficiary records)

---

## 1. Scope of This Accessibility Kit

This repository provides verifiable, open-source engineering artifacts demonstrating how gender-responsive and disability-inclusive MEAL systems are engineered for WCAG 2.1 Level AA accessibility from inception:

1. **Interactive 5-View Web Prototype (`index.html`):** Semantic HTML5 + WAI-ARIA Tabs implementation covering Programme Master (Model A), Qualitative Outcome Harvesting & Participatory Learning, Isolated Executive Org Dev & CFRM Firewall (Model B with live Power BI "View As Role" RLS simulator), DQA & 7-Day Stability Monitor, and Interactive 12-Field IRS Explorer — featuring bilingual English/Bangla switching, dynamic text scaling (`100%` / `125%` / `150%`), Ultra High Contrast mode, live screen-reader summaries, accessible CSV export, and `n < 5` small-cell suppression.
2. **Power BI Custom Accessible Theme (`powerbi/DCF_Accessible_Theme_WCAG_AA.json`):** Importable Power BI Desktop theme enforcing `Nirmala UI` Bangla-safe typography and high-contrast visual styling.
3. **Production DAX Measures (`powerbi/DAX_Accessible_MEAL_Measures.dax`):** Concise Dynamic DAX Alt-Text, deduplicated Unique ID counts, WG-SS (18+) and CFM (2 to 17) bridge-safe logic, `n < 5` suppression, and Dynamic RLS.
4. **Bilingual TalkBack-Safe KoboToolbox XLSForm (`kobo/Inclusive_MEAL_WGSS_CFM_Bilingual_XLSForm.xlsx`):** Linear, non-matrix XLSForm with automated age routing across `0 to 1` (not classified), `2 to 4` (CFM), `5 to 17` (CFM), and `18+` (WG-SS).

---

## 2. Verified Contrast Ratios (WCAG 2.1 Success Criteria 1.4.3 & 1.4.11)

All primary foreground and data-series colors in both `index.html` and `powerbi/DCF_Accessible_Theme_WCAG_AA.json` exceed the WCAG 2.1 Level AA minimum of **4.5:1** for normal text and **3.0:1** for graphical objects against a `#FFFFFF` surface:

| Element / Role | Hex Code | Background | Calculated Ratio | WCAG 2.1 Rating |
|---|---|---|---|---|
| Primary Charcoal Body Text | `#1F2937` | `#FFFFFF` | **14.68 : 1** | Level AAA Pass |
| Primary Navy Headings & Series 1 | `#003A70` | `#FFFFFF` | **11.42 : 1** | Level AAA Pass |
| Plum Accent Series 4 | `#5B2168` | `#FFFFFF` | **11.28 : 1** | Level AAA Pass |
| Muted Secondary Text | `#374151` | `#FFFFFF` | **10.31 : 1** | Level AAA Pass |
| Teal Subheadings & Series 2 | `#0F5132` | `#FFFFFF` | **9.36 : 1** | Level AAA Pass |
| Rust Accent Series 3 | `#8A2C0F` | `#FFFFFF` | **8.58 : 1** | Level AAA Pass |
| Safeguarding Firewall Crimson | `#991B1B` | `#FEF2F2` | **7.60 : 1** | Level AAA Pass |
| Keyboard Focus Indicator | `#B45309` | `#FFFFFF` | **5.02 : 1** | Level AA Pass |

In addition, chart bars use distinct diagonal stripe patterns alongside direct numeric data labels so meaning is never conveyed by color alone (WCAG 1.4.1).

---

## 3. Implemented WCAG 2.1 Level AA Controls

- **1.1.1 Non-Text Content:** Every chart carries dynamic ARIA labels (`index.html`) and a corresponding Power BI Dynamic DAX Alt-Text formula (`DAX_Accessible_MEAL_Measures.dax`).
- **1.3.1 Info & Relationships:** Semantic landmarks (`header`, `main`, `section`, `footer`), explicit `<label for="...">` bindings on every slicer, and accessible data tables (`<caption>`, `<th scope="col">`, `<th scope="row">`).
- **1.4.4 & 1.4.10 Resize Text & Reflow:** Responsive CSS grid reflows cleanly at 200% browser zoom and 320px mobile viewports without horizontal scrolling.
- **2.1.1, 2.4.1, 2.4.3 & 2.4.7 Keyboard Accessibility:** 100% keyboard operable via `Tab`, `Shift+Tab`, `Enter`, `Space`, and arrow keys, with a visible `Skip to main content` link and 3px high-contrast focus outlines.
- **2.5.5 Touch Targets:** All interactive buttons and dropdown slicers enforce `min-height: 44px` for motor-impairment and mobile TalkBack usability.
- **3.1.1 Language of Page:** Switching between English and Bangla dynamically updates the document `lang` attribute (`en` / `bn`) so Bangla and English Text-to-Speech (TTS) voices switch correctly.
- **4.1.3 Status Messages:** Filter changes announce updated KPI counts through an ARIA live region (`role="status" aria-live="polite"`).

---

## 4. Verification Status & Known Platform Boundaries

- **Automated & Engineering Checks Completed:** Mathematical WCAG 2.1 contrast verification across all theme colors, semantic HTML5/ARIA landmark structure verification, keyboard-only tab-order walkthrough, and valid XLSForm schema validation.
- **Assistive-Technology Testing Protocol:** For live organisational deployments (such as Disabled Child Foundation's MEAL system), all consultant-authored Power BI canvases, KoboToolbox forms, and tagged manuals undergo independent testing with practising screen-reader users across **NVDA**, **JAWS**, and **Android TalkBack** (including Bangla TTS voices) during both shift-left wireframe review and formal OPD User Acceptance Testing (UAT).
- **Third-Party Platform Chrome Boundary:** While 100% of consultant-authored report canvases, themes, visual tab order, DAX alt-text, Kobo XLSForms, and tagged PDF/Word/HTML manuals conform to WCAG 2.1 Level AA, residual interface limitations inside third-party platform chrome (Microsoft Power BI Service navigation chrome and Enketo/KoboCollect wrappers) lie outside consultant code control and are mitigated via Power BI's `Show Data Table` (`Alt+Shift+F11`), live-connected accessible Excel templates, and semantic HTML equivalents.

# Adult Immunization & Vaccinology Bedside Studio

[![Launch Live Workbench](https://img.shields.io/badge/Launch-Live_Workbench-0f172a?style=for-the-badge)](https:/AdilK83.github.io/Adult_Immunization_Vaccinology/)
![Offline First](https://img.shields.io/badge/Execution-100%25_Local_Offline-047857?style=for-the-badge)
![Provenance](https://img.shields.io/badge/Evidence_Verified-2026--12--12-3730a3?style=for-the-badge)

A single-file, zero-dependency clinical decision-support workbench for adult immunization, transplant and biologic washout timing, primary immunodeficiency (IEI/PID) arm stratification, post-exposure prophylaxis (PEP), and vaccine monographs.

> **Privacy & Offline Execution:** Runs 100% locally in the browser as a self-contained HTML bundle with zero external CDNs, zero network calls, and zero patient data transmitted.

---

## Live Launch

**[Open Adult Immunization & Vaccinology Bedside Studio](https://AdilK83.github.io/Adult_Immunization_Vaccinology/)**

*(Replace `<your-username>` and `<your-repo>` with your GitHub handle and repository name. If you keep the versioned filename instead of renaming to `index.html`, append `adult_immunization_studio_v4.6.html` to the URL.)*

---

## Policy Overlays & Care Settings

* **4 Policy Sources (2026–27):** `CDC-Current`, `AAFP–ACOG–IDSA`, `WHO SAGE`, and `India (IMA 2026 / NCDC / NTEP)`
* **5 Care Settings:** Inpatient / Pre-Discharge, ID / Transplant Clinic, Travel / Outbreak, PEP / Acute Exposure, and Healthcare Personnel (HCP)

---

## Workbench Modules (7 Tabs)

1. **Consult, Pilgrimage & Taxonomy**
   * Blank-patient baseline plus **9 one-click bedside presets** (Pre-Eculizumab + Splenectomy, Pre-Rituximab RA on MTX + CKD-HD, Pregnancy 33 wk India, HIV CD4 110 + Mpox, YF Travel + Thymoma, Hajj 1448H Dialysis, Lactating HCP Umrah + YF, Allo-HSCT Day +210, and Adult IEI/PID CVID Pre-IgRT Workup).
   * Multi-host precedence engine covering HIV CD4/6-month gates, Pre/Post-SOT, HSCT/CAR-T clock handoff, anti-CD20/bispecific washouts, molecule-specific complement blockade, biologics/JAKi/S1P/steroids, **8 adult IEI/PID subtypes** (live viral vs. live bacterial arm stratification + household cocooning), asplenia, pregnancy, lactation, CKD-HD, and cirrhosis.
   * Per-antigen dose-history ledger (including structured 2026–27 COVID-19 dose history), dynamic Hijri (`1447H` / `1448H`) Saudi Hajj & Umrah clearance, travel feasibility planner, `.ics` catch-up calendar export, printable patient summary card (with Emergency Fever Action Plan for asplenia/complement blockade), EMR consult note copy, and full adult vaccine taxonomy.
2. **Vaccine Monographs (Pandora's Box)**
   * **23 structured pathogen dossiers** synced live with the active host profile, policy, and setting.
   * Each dossier includes a formulation comparison table, 7 collapsible clinical blocks, and a color-coded excipient strip (Egg, Yeast, Gelatin, PEG, Polysorbate 80, Latex, Neomycin).
3. **Transplant, IS & Washout**
   * Pre-IS lead-time and post-therapy reconstitution SVG timeline.
   * Post-HSCT & CAR-T Re-Immunization Clock with the 2-1-8 live-vaccine safety gate (synced with dose-dependent IVIG washout).
   * IDSA High-Level vs. Low-Level Immunosuppression Calculator, Split Complement Inhibitor Matrix (C5 vs. C3 vs. Factor B vs. Factor D), and Drug-Class / MS DMT / Bispecific Washout Ledger.
4. **Solvers, Spacing & Co-Admin**
   * Pneumococcal legacy prior-dose solver (ACIP ≥50 y, PCV20 vs. PCV21 serotype-4 regional logic, India/global options).
   * Meningococcal brand-lock (GSK vs. Pfizer) and booster solver.
   * 3-date minimum-interval & 4-day grace period evaluator, IVIG/blood-product/monoclonal MMR & VAR deferral calculator, pairwise co-administration checker, antimicrobial/antiviral spacing rules, and deltoid needle-length & route-error guide.
5. **PEP, Passive IG & HCP**
   * Rabies PEP, RIG infiltration, and re-exposure engine (7-day post-Dose-1 RIG window, ACIP/WHO/India NCDC regimens, Rabishield vs. Twinrab contrast).
   * Wound Tetanus Triage Matrix, Percutaneous/Mucocutaneous Hepatitis B PEP Matrix, Weight-Based Passive Immunoprophylaxis Dosing Engine (Measles, VZV, HAV, HBIG/TIG/RIG/mAbs), outbreak PEP protocols, and HCP immunity/furlough checklist.
6. **Adjuvants, Serology & AEFI**
   * Interactive serology interpretation & diagnostic challenge trees (anti-HBs non-responder, isolated anti-HBc, equivocal measles/rubella, PPSV23 challenge, tetanus antitoxin).
   * Prior-reaction, Arthus, and PEG/Polysorbate 80 cross-reactivity triage, modern adjuvant systems biology, and serious AEFI differential/management matrix.
7. **Evidence & PMID Ledger**
   * Vaccine trial biostatistics appraisal framework plus a searchable primary literature, PMID/DOI, and agency provenance ledger with direct in-app citation jumping.

---

## Deploying on GitHub Pages

1. Upload `adult_immunization_studio_v4.6.html` to your repository root (rename to `index.html` if you want the workbench to open directly at the root GitHub Pages URL, while archiving prior versions in a `versions/` folder).
2. Go to **Settings → Pages → Build and deployment**, set **Source** to `Deploy from a branch`, select `main` and `/ (root)`, and click **Save**.

---

## Clinical Disclaimer

This tool is intended as an educational and clinical decision-support reference for licensed healthcare professionals. Always verify final vaccine orders against local regulatory labeling, institutional protocols, and current national immunization circulars.

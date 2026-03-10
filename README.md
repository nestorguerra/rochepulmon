# NSCLC Clinical Navigator

> Clinical decision support tool for Non-Small Cell Lung Cancer diagnosis and follow-up, based on **NCCN Guidelines v3.2023**.

![Version](https://img.shields.io/badge/version-1.0.0-blue)
![NCCN](https://img.shields.io/badge/NCCN-v3.2023-green)
![License](https://img.shields.io/badge/license-MIT-orange)

## 🩺 Overview

A mobile-first, single-page web application designed for oncologists and clinical teams to navigate NSCLC staging, treatment pathways, biomarker-driven therapy, diagnostic evaluation, and surveillance protocols — all aligned with the NCCN Clinical Practice Guidelines in Oncology (v3.2023).

**Built with AI in ~3 minutes** as a demonstration of AI-augmented clinical tool development.

## 📱 Features

### 1. TNM Staging Calculator
- Interactive T, N, M descriptor selection
- Automatic stage calculation (AJCC 8th Edition)
- Stage-specific pretreatment evaluation checklist
- Initial treatment options stratified by NCCN preference categories

### 2. Treatment Pathways (NSCL-1 → NSCL-37)
- 11 clinical scenarios covering Stage IA through IVB
- Special scenarios: Superior sulcus, multiple primaries, pleural effusion
- Preferred / Other Recommended / Useful in Certain Circumstances hierarchy
- Adjuvant therapy guidance including immunotherapy and targeted agents

### 3. Molecular & Biomarker Panel
- 10 actionable biomarkers: EGFR, ALK, KRAS G12C, ROS1, BRAF V600E, NTRK 1/2/3, METex14, RET, ERBB2/HER2, PD-L1
- Toggle-based status tracking (Not tested / Positive / Negative)
- Auto-generated targeted therapy plans per NSCL-19 through NSCL-37
- Includes first-line, subsequent therapy, and resistance mechanisms

### 4. Diagnostic Evaluation
- **Pulmonary Nodule Assessment** — Fleischner Society criteria (DIAG-2, DIAG-3) for solid, ground-glass, part-solid, and multiple subsolid nodules
- **ECOG Performance Status** — Treatment eligibility implications
- **Initial Workup Checklist** — Interactive NSCL-1 evaluation requirements

### 5. Surveillance Protocols (NSCL-16)
- Post-surgery (Stage I–II) follow-up schedule
- Post-RT / Stage III / Oligometastatic surveillance
- Recurrence workup requirements
- Survivorship care (NSCL-G): immunizations, lifestyle monitoring

## 🚀 Quick Start

This is a **zero-dependency, single-file HTML application**. No build step, no framework, no server required.

### Option A: Open directly
```bash
# Just open the file in your browser
open index.html
```

### Option B: GitHub Pages
1. Push this repo to GitHub
2. Go to **Settings → Pages**
3. Source: **Deploy from a branch** → `main` / `root`
4. Your app will be live at `https://<username>.github.io/nsclc-nccn-app/`

### Option C: Any static hosting
Upload `index.html` to Netlify, Vercel, Cloudflare Pages, or any web server.

## 🏗️ Tech Stack

- **HTML5** — Semantic markup
- **CSS3** — Custom properties, Grid, Flexbox, animations, backdrop-filter
- **Vanilla JavaScript** — Zero dependencies, ~400 lines of clinical logic
- **Google Fonts** — Instrument Serif, DM Sans, JetBrains Mono
- **Mobile-first** — Optimized for 430px viewport with responsive scaling

## 📋 Clinical References

- NCCN Clinical Practice Guidelines in Oncology: Non-Small Cell Lung Cancer, Version 3.2023 (April 13, 2023)
- Fleischner Society Guidelines: MacMahon H, Naidich DP, Goo JM, et al. Radiology 2017;284:228-243
- AJCC Cancer Staging Manual, 8th Edition

## ⚠️ Disclaimer

**This tool is for educational and clinical decision support purposes only.** It does not replace independent medical judgment. All treatment decisions should be made by qualified healthcare professionals in the context of individual patient circumstances. Refer to the complete NCCN Guidelines at [nccn.org](https://www.nccn.org) for full recommendations.

## 📄 License

MIT License — See [LICENSE](LICENSE) for details.

## 👤 Author

Built by [NCompany](https://nestorguerra.com) — AI Consulting & Training.

---

*Powered by AI-assisted development. Clinical content derived from NCCN Guidelines v3.2023.*

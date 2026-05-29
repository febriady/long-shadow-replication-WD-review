# Code and Output Snapshot — *The Long Shadow: Childhood Poverty and the Returns to Education*

This repository accompanies the manuscript *The Long Shadow: Childhood Poverty and the Returns to Education*. It contains:

1. The **custom Stata package `kvpara`** that implements the parametric Klein–Vella control function estimator used in the paper.
2. The **production output** (tables and figures) referenced in the manuscript and its appendix.

**Note on anonymization.** This repository is provided to support double-blind peer review. Author names, affiliations, contact details, and project URLs have been withheld throughout. They will be restored upon acceptance.

The Stata do-files that reproduce the output from the IFLS source data are not included in this snapshot. They will be released alongside the published version of the paper.

---

## Contents

```
.
├── README.md
├── LICENSE
├── packages/
│   └── kvpara/                       # Custom Stata package
│       ├── kvpara.ado                # Main program
│       ├── kvpara.sthlp              # Stata help file
│       ├── kvpara_documentation.pdf  # Method documentation with worked examples
│       ├── README.md                 # Package README
│       └── LICENSE                   # MIT
└── output/
    ├── tables/                       # 15 .tex tables referenced in the paper
    └── figures/                      # 5 figures (PDF + PNG)
```

### Tables included (15)

All tables referenced by `\input{...}` in the manuscript:

- `tab1_main_results_v2.tex`, `tab1_main_results_full.tex` — Table 1 (main results)
- `tab2_robust_hetfunc.tex` — Robustness: heteroskedasticity functions
- `tab3_nonlinear.tex` — Robustness: nonlinear returns
- `tab4_robust_depvar.tex` — Robustness: dependent-variable treatment
- `tab5_robust_povline.tex` — Robustness: poverty-line definition
- `tabA6_first_stage.tex` — First-stage diagnostics
- `tabA7_two_cf.tex` — Two control functions
- `tabA8_het_sv.tex`, `tabA9_het_su.tex` — Heteroskedasticity function estimates
- `tab_sample_flow.tex`, `tab_baseline_summary_v2.tex` — Sample construction
- `tab_attrition_baseline.tex` — Attrition diagnostics
- `tab_appendix_2535_b500.tex` — Age 25–35 robustness (B = 500)
- `tab_selfemp_selection.tex` — Self-employment selection

### Figures included (5, PDF + PNG)

- `fig_educ_wage_by_years` — Figure 1: Mean log hourly wage by years of schooling
- `fig_raven_vhat_byeduc` — Raven's z-scores against education residuals
- `fig_numeracy_interaction_panel` — Numeracy returns interaction
- `fig_earlylife_poverty_gaps` — Early-life poverty gaps
- `fig_labormarket_swapped` — Labor market outcomes

---

## About `kvpara`

`kvpara` is a Stata implementation of the parametric Klein–Vella (2010) control function estimator, following the variance specification of Farré, Klein, and Vella (2013). It estimates linear models with one or more endogenous regressors when no credible instrument is available; identification comes from conditional heteroskedasticity in the first-stage residuals.

See `packages/kvpara/README.md` for installation and quick-start instructions, and `packages/kvpara/kvpara_documentation.pdf` for the full method documentation.

### Installation (for reviewers)

```stata
* From a local checkout of this repository:
adopath ++ "packages/kvpara"
```

Or copy the contents of `packages/kvpara/` into your Stata personal ado directory.

---

## Data

The empirical analysis in the paper uses the **Indonesia Family Life Survey (IFLS)**, waves 1–5 (1993–2014). IFLS data are publicly available from RAND upon free registration:

<https://www.rand.org/well-being/social-and-behavioral-policy/data/FLS/IFLS.html>

The raw IFLS data are *not* included in this repository (RAND license terms preclude redistribution).

---

## License

The code and documentation in this repository are released under the **MIT License**; see `LICENSE` for details. IFLS data are governed by RAND's data use agreement.

---

## Contact (after acceptance)

Contact details will be provided once the manuscript is accepted and the anonymization is lifted.

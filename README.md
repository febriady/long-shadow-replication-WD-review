# `kvpara` — Parametric Klein–Vella Control Function Estimation for Stata

This repository provides the **Stata package `kvpara`** used in the manuscript currently under double-blind peer review. The package implements the parametric Klein–Vella control function estimator following Klein and Vella (2010) with the variance specification of Farré, Klein, and Vella (2013).

**Note on anonymization.** This repository is provided to support double-blind peer review. Author names, affiliations, contact details, and links to author-identifying resources have been withheld throughout. They will be restored upon acceptance.

---

## Contents

```
.
├── README.md
├── LICENSE
└── packages/
    └── kvpara/
        ├── kvpara.ado                # Main program
        ├── kvpara.sthlp              # Stata help file
        ├── kvpara_documentation.pdf  # Method documentation with worked examples
        ├── README.md                 # Package README
        └── LICENSE                   # MIT
```

The companion manuscript's tables and figures are reproduced in the submitted PDF and are not included here; they will be released alongside the published version of the paper.

---

## What `kvpara` does

`kvpara` estimates linear models with one or more endogenous regressors when no credible instrument is available. Identification comes from conditional heteroskedasticity in the first-stage residuals rather than an exclusion restriction.

It is appropriate when:

- You have an endogenous regressor (for example, years of schooling in a wage equation).
- You cannot find a credible instrument satisfying the exclusion restriction.
- The first-stage residual variance varies meaningfully across observable cells of your data (testable via Breusch–Pagan / White).
- You are willing to assume the correlation between the structural errors is constant conditional on observables.

Compared to instrumental variables, `kvpara` trades the exclusion restriction for a restriction on the second moments of the error structure. Compared to OLS, it absorbs the correlated component of the unobservables through a control function term whose form is identified by the heteroskedasticity.

See `packages/kvpara/README.md` for installation, quick-start, and the option reference, and `packages/kvpara/kvpara_documentation.pdf` for the full method derivation and worked examples.

---

## Installation (for reviewers)

```stata
* From a local checkout of this repository:
adopath ++ "packages/kvpara"
```

Or copy the contents of `packages/kvpara/` into your Stata personal ado directory.

---

## License

Released under the **MIT License**; see `LICENSE` for details.

---

## Contact (after acceptance)

Contact details will be provided once the manuscript is accepted and the anonymization is lifted.

# HLTH-20479: Lean 4 Elementary Ordered-Field Quantitative Model Inspired by HLTH-20479: Bedside Ultrasound Triage and Biosafety Governance in the COVID-19 Pandemic Era

[![Verify Lean 4](https://github.com/sntntHb/hlth-20479-covid-ultrasound-triage-lean4/actions/workflows/verify-lean4.yml/badge.svg)](https://github.com/sntntHb/hlth-20479-covid-ultrasound-triage-lean4/actions/workflows/verify-lean4.yml) [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25522234.svg)](https://doi.org/10.5281/zenodo.25522234)

Machine-checked, standalone **Lean 4** (`leanprover/lean4:v4.36.0`, zero external dependencies, `Init`-only) theoretical model formalization inspired by **HLTH-20479** (Fabio Piscaglia, Federico Stefanini, Vito Cantisani, Paul S. Sidhu, et al., *"Benefits, Open questions and Challenges of the use of Ultrasound in the COVID-19 pandemic era. The views of a panel of worldwide international experts"*, *Ultraschall in der Medizin (European Journal of Ultrasound)*, 2020, `doi:10.1055/a-1149-9872`).

## Verification
```bash
lean -o CovidUltrasoundTriageResolution.olean CovidUltrasoundTriageResolution.lean
python3 verify_all.py
```

## Citation & Permanent Archive
- **Zenodo Version DOI (`v1.0.0`):** [`10.5281/zenodo.25522234`](https://doi.org/10.5281/zenodo.25522234)
- **Zenodo Concept DOI (all versions):** [`10.5281/zenodo.25522233`](https://doi.org/10.5281/zenodo.25522233)

## Scope & Limitations (Archived)

This archived repository provides an elementary ordered-field quantitative formalization (partially template-based) inspired by the cited literature. The machine-checked proofs establish elementary algebraic and order-theoretic properties of the formal model and **do not resolve the underlying empirical, clinical, or public-health policy open problems** discussed in the referenced work.

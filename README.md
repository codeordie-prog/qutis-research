# Qutis Health — Research

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24920783.svg)](https://doi.org/10.5281/zenodo.24920783)
[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)

Open research repository for [**Qutis Health**](https://qutis-health.africa) — East Africa's WhatsApp-native skincare audit platform built for **Fitzpatrick IV–VI (melanin-rich) skin**, with human-reviewed reports and clinical escalation when needed.

<p align="center">
  <img src="images/skin-audit-01.jpeg" alt="Melanin-rich skin — representative audit imagery" width="32%" />
  <img src="images/skin-audit-02.jpeg" alt="Clinical skincare context" width="32%" />
  <img src="images/skin-audit-03.jpeg" alt="Healthy skin radiance" width="32%" />
</p>

## About Qutis

Qutis delivers structured skincare audits on WhatsApp — no separate app or login. Members send product labels or concern photos; every ingredient is cross-checked against a safety database tuned for darker skin tones (PIH risk, irritation thresholds, sunscreen interaction). Qualified human reviewers validate outputs, and cases that need in-person care are referred to licensed clinicians.

| Capability | Description |
|------------|-------------|
| **Ingredient Safety Audit** | Product-level ingredient review for melanin-rich skin |
| **Routine Rebuild** | Morning/evening routines by Fitzpatrick type, concerns, and budget |
| **Skin Concern Review** | Photo-based review with urgency flags and plain-language guidance |
| **Medical Referral** | Escalation to licensed professionals when warranted |

Learn more at [qutis-health.africa](https://qutis-health.africa).

<p align="center">
  <img src="images/portrait-team.jpeg" alt="Qutis Health team" width="280" />
</p>

## Featured publication

**A Unified Confidence Framework for Skincare Audits: From Token Log-Probabilities to Decision Calibration**  
Kelvin Ndeti (Qutis Health) — Zenodo preprint, December 2026

We introduce a unified framework for calibrating classification confidence in automated skin health audits. By moving from raw softmax probabilities to log-space representations, we reduce numerical underflow and stabilize sequence-level scoring via geometric log-probability averages. The framework supports **escalation gating**: low-confidence or high-risk cases route to human dermatologists while confident assessments stay on the automated path.

- **DOI (concept):** [10.5281/zenodo.24920783](https://doi.org/10.5281/zenodo.24920783)  
- **Latest version:** [10.5281/zenodo.24920784](https://doi.org/10.5281/zenodo.24920784)  
- **PDF:** [`publications/A_Unified_Confidence_Framework_for_Skincare_Audits_-_Kelvin_Ndeti.pdf`](publications/A_Unified_Confidence_Framework_for_Skincare_Audits_-_Kelvin_Ndeti.pdf)

### Cite

```bibtex
@misc{ndeti2026unified,
  author       = {Ndeti, Kelvin},
  title        = {A Unified Confidence Framework for Skincare Audits From Token Log-Probabilities to Decision Calibration},
  year         = {2026},
  publisher    = {Zenodo},
  doi          = {10.5281/zenodo.24920783},
  url          = {https://doi.org/10.5281/zenodo.24920783}
}
```

## Repository layout

```
qutis_research/
├── README.md                 # Project overview (this file)
├── CITATION.cff              # Machine-readable citation metadata
├── LICENSE                   # CC BY 4.0
├── publications/             # Papers and preprints
├── images/                   # Figures and media for docs
├── docs/                     # Extended documentation
└── research/
    ├── notes/                # Research notes and drafts
    ├── experiments/          # Experiment configs, scripts, results summaries
    └── datasets/             # Dataset manifests (large files stay local; see .gitignore)
```

Add new work under `publications/` (finished outputs) or `research/` (work in progress). Keep sensitive or large datasets out of git; document them in `research/datasets/` with README stubs when needed.

## Related projects

- **Product & audits:** [qutis-health.africa](https://qutis-health.africa)
- **Application codebase:** [github.com/codeordie-prog/Nova](https://github.com/codeordie-prog/Nova) (linked from the Zenodo record)

## License

Research materials in this repository are released under [Creative Commons Attribution 4.0 International](https://creativecommons.org/licenses/by/4.0/) unless otherwise noted. See [`LICENSE`](LICENSE).

## Contact

Research inquiries: Kelvin Ndeti · Qutis Health  
Website: [https://qutis-health.africa](https://qutis-health.africa)
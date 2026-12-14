# Qutis — Research

[![DOI — Confidence framework](https://zenodo.org/badge/DOI/10.5281/zenodo.24920783.svg)](https://doi.org/10.5281/zenodo.24920783)
[![DOI — System architecture](https://zenodo.org/badge/DOI/10.5281/zenodo.25169736.svg)](https://doi.org/10.5281/zenodo.25169736)

Research publications for **Qutis**: skincare audits and decision systems calibrated for **Fitzpatrick IV–VI (melanin-rich) skin** — ingredient safety, routine design, concern review, and human-in-the-loop escalation when model confidence is low or risk is high.

<p align="center">
  <img src="images/skin-audit-01.jpeg" alt="Melanin-rich skin — representative audit imagery" width="32%" />
  <img src="images/skin-audit-02.jpeg" alt="Clinical skincare context" width="32%" />
  <img src="images/skin-audit-03.jpeg" alt="Healthy skin radiance" width="32%" />
</p>

<p align="center">
  <img src="images/portrait-team.jpeg" alt="Qutis research" width="280" />
</p>

## Publications

| Title | Author | Year | Links |
|-------|--------|------|-------|
| *A Unified Confidence Framework for Skincare Audits: From Token Log-Probabilities to Decision Calibration* | Kelvin Ndeti | 2026 | [Zenodo](https://doi.org/10.5281/zenodo.24920783) · [PDF](publications/A_Unified_Confidence_Framework_for_Skincare_Audits_-_Kelvin_Ndeti.pdf) |
| *Qutis Health System Architecture: Dual-Stream Redis Queues, Serverless Modal Inference, and Multi-Signal Rules Engine* (working draft v1.1, revised) | Kelvin Ndeti | 2026 | [Zenodo](https://doi.org/10.5281/zenodo.25181474) · [PDF](publications/Qutis_Health_System_Architecture_Whitepaper.pdf) |

### Confidence framework

**Abstract (summary):** A unified framework for calibrating classification confidence in automated skin health audits. Raw softmax outputs are represented in log-space to limit underflow; sequence-level scores use geometric log-probability averages. The design supports **escalation gating** — uncertain or high-risk cases go to human reviewers; confident cases stay on the automated path.

- **DOI (all versions):** [10.5281/zenodo.24920783](https://doi.org/10.5281/zenodo.24920783)
- **This version:** [10.5281/zenodo.24920784](https://doi.org/10.5281/zenodo.24920784)

### System architecture

**Abstract (summary):** The distributed architecture of Qutis Health — Redis stream topology for conversational orchestration, decoupled MedGemma inference on Modal, CIR-backed rules engine, consent-gated specialist review, and multi-channel delivery (WhatsApp, Telegram, Agent API).

- **DOI (all versions):** [10.5281/zenodo.25169736](https://doi.org/10.5281/zenodo.25169736)
- **This version (revised):** [10.5281/zenodo.25181474](https://doi.org/10.5281/zenodo.25181474)
- **Local PDF:** [publications/Qutis_Health_System_Architecture_Whitepaper.pdf](publications/Qutis_Health_System_Architecture_Whitepaper.pdf) — mirror of the Zenodo release; download from Zenodo for the canonical corrected file.

<p align="center">
  <img src="images/qutis-stream-topology.png" alt="Qutis Health stream topology (text turn, image-share turn, consent-gated specialist loop)" width="95%" />
</p>

### Cite

**Confidence framework:**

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

**System architecture:**

```bibtex
@misc{ndeti2026qutisarchitecture,
  author       = {Ndeti, Kelvin},
  title        = {Qutis Health System Architecture: Dual-Stream Redis Queues, Serverless Modal Inference, and Multi-Signal Rules Engine},
  year         = {2026},
  publisher    = {Zenodo},
  doi          = {10.5281/zenodo.25181474},
  url          = {https://doi.org/10.5281/zenodo.25181474}
}
```

Add new papers under [`publications/`](publications/).

## Related projects

- [qutis-cir-ingredients-database](https://github.com/codeordie-prog/qutis-cir-ingredients-database) — CIR-aligned ingredient data for skincare audits on melanin-rich skin
- [Nova](https://github.com/codeordie-prog/Nova) — Qutis application codebase
- [clawtis](https://github.com/codeordie-prog/clawtis) — OpenClaw plugin for Qutis agent integration
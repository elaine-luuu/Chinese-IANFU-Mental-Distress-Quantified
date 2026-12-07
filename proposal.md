# Final Project Proposal: ianfu_distress — Quantifying Mental Distress in Chinese "Comfort Women" (IANFU) Testimonies

## 1. Project Title

**ianfu_distress**: A Python package for quantifying mental distress in the published testimonies of Chinese "comfort women" (IANFU) — survivors of the Imperial Japanese Army's system of military sexual slavery during WWII.

## 2. Project Description and Goals

This package is built for my QMSS master's thesis, *Mental Distress Quantified: The Sexual Exploitation of Chinese "Comfort Women" (IANFU) during WWII*. The historical literature on Chinese survivors is extensive, but it has been read almost entirely qualitatively: their psychological suffering has never been measured systematically or compared against clinical standards. This package turns testimony text into countable, comparable evidence.

The package takes published testimony passages as input and produces, for each survivor, (a) symptom-category scores per passage, (b) **criteria coverage** — the share of DSM-5 PTSD and ICD-11 complex PTSD symptom clusters for which her testimony contains supporting evidence — and (c) an overall distress profile that can be compared across survivors, life phases, and sources. A core design principle is that coding is done **by symptom criterion, not by generic sentiment**: flat affect and silence are themselves clinically meaningful in this corpus, and sentiment tools systematically miss them.

Goals:

- Provide a reproducible pipeline from raw testimony text to per-survivor distress measures.
- Make the coding scheme (codebook) explicit, documented, and reusable by other researchers working on testimony corpora.
- Demonstrate the course's core skills — data acquisition and cleaning, modular package design, unit testing, documentation, and visualization — on a real research problem in my field.

## 3. Data Sources

The corpus consists of three published testimony collections on Chinese survivors:

1. **Qiu Peifang, Su Zhiliang & Chen Lifei, *Chinese Comfort Women* (UBC Press 2013 / Oxford UP 2014)** — 12 survivor narratives selected from 100+ documented cases, with accounts of postwar lives and redress.
2. **Zhang Shuangbing, 《炮楼里的女人》 (2011)** — testimonies of 123 survivors from Shanxi, collected over roughly 30 years of fieldwork.
3. **Su Zhiliang & Chen Lifei, 《日军"慰安妇"全史》 (2025)** — a comprehensive history (2.16 million characters; 300+ interviews across 20+ provinces; 358 mainland survivors located), from which direct testimony passages are extracted.

The published books are the data source; the texts are currently being digitized. The package therefore ships with a small **clearly labeled SAMPLE dataset** of illustrative passages in the package's data folder, together with documentation of the full corpus, its provenance, and how the real data are obtained and structured, so that all functionality can be run and tested end-to-end.

## 4. Package Features and Functionality

The package is organized into four modules:

- **`corpus`** — data acquisition and cleaning: load testimony texts or annotated CSV files, segment narratives into passages, and tag each passage by survivor, source, speaker (survivor vs. collector), and life phase (prewar, capture, captivity, postwar, redress).
- **`codebook`** — the coding scheme: 11 symptom categories (DSM-5 PTSD clusters — intrusion, avoidance, negative cognition/mood, arousal; ICD-11 complex PTSD additions — affect dysregulation, negative self-concept, relational disturbance; and two categories outside both frameworks — somatic complaint and social exclusion; plus shame/self-blame and fear of men), each mapped to its clinical framework, with a Chinese symptom-marker lexicon that scores passages 0/1/2 per category. This lexicon scorer also serves as the baseline against which symptom-based coding is evaluated.
- **`coverage`** — analysis: compute per-survivor criteria coverage for DSM-5 PTSD vs. ICD-11 complex PTSD vs. outside-both categories, an overall distress-level summary, and aggregations by life phase and by collector/source.
- **`visualize`** — plotting: criteria-coverage bar charts by framework and survivor, and a symptom × life-phase heatmap.

Engineering components, following the course toolchain (Python 3.13, uv): a `pyproject.toml` for installation; pytest unit tests covering all major functions, including edge cases and error handling, with GitHub Actions CI; Sphinx documentation plus docstrings throughout; an example script demonstrating the full pipeline on the sample data; and an MIT LICENSE.

## 5. Timeline

- **Dec 7–8** — Repository/package skeleton (`pyproject.toml`, module layout, LICENSE); implement `corpus` and `codebook`.
- **Dec 9–10** — Implement `coverage` and `visualize`; write pytest unit tests and set up CI; draft Sphinx documentation.
- **Dec 11–12** — Example script on the sample data; data-folder documentation (sources, provenance, how to obtain the full corpus); README.
- **Dec 13** — Full self-check: clean-environment install, full test run, documentation build, end-to-end example.
- **Dec 14** — Final review and submission via GitHub Issue before the 5:00 PM EST deadline.

*Note: I am submitting this proposal late due to illness earlier in the term and appreciate the teaching team's understanding.*

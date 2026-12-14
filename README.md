# Documents Archive

A centralized archive of documents produced from long-running research, engineering, and software projects: papers, theses, technical reports, user manuals, bibliographies, and other written outputs.

This repository contains **documents only**. It does not contain source code, datasets, or build artifacts. Its purpose is to be a single, stable place to find the written outputs of each project, organized by project.

New documents are added over time, so the contents below are grouped by project. Each project folder follows the same convention: the main deliverable in PDF, plus a `.txt` file holding its **bibliographic reference** (BibTeX entry and plain-text citation) so that the document can be cited without opening it.

## Projects

| Project | Documents | Topic |
|---------|-----------|-------|
| [0001: CONIITI 2020 Paper](./0001) | 1 PDF + 1 bibliographic reference (`.txt`) | *Preliminary approach to assess the seismic hazard on the Moon* |
| [0002: SMG User Manual](./0002) | 1 PDF | User manual for the *Synthetic Moonquake Generator* (SMG) |
| [0003: Undergraduate Thesis (Spanish)](./0003) | 1 PDF + 1 bibliographic reference (`.txt`) | *Generación de acelerogramas sintéticos para la Luna basados en la metodología de Kanai-Tajimi* |
| [0004: Undergraduate Thesis (English Translation)](./0004) | 1 PDF + 1 bibliographic reference (`.txt`) | English translation of the undergraduate thesis |

*More projects will be listed here as they are added.*

---

## Background

The Apollo Passive Seismic Experiment (1969–1977) recorded thousands of lunar seismic events, but only a small number of shallow moonquakes are available, and their records are of limited quality. This is a significant obstacle for seismic hazard assessment and structural design of future lunar habitats.

The documents in this archive describe a workflow that addresses this gap:

1. **Record processing**: extraction and preprocessing of Apollo long-period (LP) horizontal records from DARTS/JAXA.
2. **Calibration**: instrument-response removal via water-level regularized deconvolution.
3. **Characterization**: fitting a Kanai–Tajimi-type filter and a temporal envelope to each record using particle swarm optimization.
4. **Generation**: producing synthetic moonquake accelerograms and response spectra for three moment-magnitude ranges (2.7–3.2, 3.3–3.6, 3.7–4.1).
5. **Software**: the *Synthetic Moonquake Generator* GUI that automates generation and export of results.

### Scope of the archive

The archive is intended for:

- researchers working on lunar seismology and planetary seismic hazard;
- structural engineers designing habitats and infrastructure for the Moon;
- students and developers who want to reuse the SMG software or reproduce the workflow;
- anyone needing a citable reference for the CONIITI 2020 paper, the thesis, or the SMG manual.

The archive is **not** a software distribution, a data repository, or a mirror of the Apollo seismic database. It only contains the written outputs listed below.

### Methodological summary (common to 0001, 0003 and 0004)

| Step | Input | Operation | Output | Where it is documented |
|------|-------|-----------|--------|------------------------|
| 1. Acquisition | Apollo LP horizontal records (DARTS/JAXA) | Download and selection | Raw lunar records | Thesis (0003/0004), §processing |
| 2. Preprocessing | Raw records | Detrending, tapering, band-pass filtering | Cleaned records | Thesis (0003/0004) |
| 3. Deconvolution | Cleaned records + instrument response | Water-level regularized deconvolution | Ground-motion estimates | Thesis (0003/0004) |
| 4. Characterization | Ground-motion estimates | Kanai–Tajimi filter + temporal envelope, fitted with particle swarm optimization (PSO) | Per-record parameters | Thesis (0003/0004), paper (0001) |
| 5. Generation | Fitted parameters | Synthetic accelerograms + response spectra, grouped by Mw range | Synthetic accelerograms | SMG manual (0002), thesis |
| 6. Tooling | All of the above | MATLAB GUI (SMG) | Exportable results | SMG manual (0002) |

The three magnitude ranges used throughout the documents are **2.7–3.2**, **3.3–3.6** and **3.7–4.1**.

---

## 0001 CONIITI 2020 Paper

### Overview

Conference paper presented at the *2020 Congreso Internacional de Innovación y Tendencias en Ingeniería (CONIITI)*. It is the short, citable entry point to the whole project and summarises the motivation, the Apollo database tool, the probabilistic seismic hazard assessment (PSHA) for shallow moonquakes, and the first synthetic accelerograms obtained with a Kanai–Tajimi filter characterized by particle swarm optimization.

### Documents

| File | Type | Language | Pages | Description |
|------|------|----------|-------|-------------|
| `Cadena _et _al_ - 2020.pdf` | Conference paper | English | 6 | *Preliminary approach to assess the seismic hazard on the Moon*. Overview of the Apollo seismic database tool, PSHA for shallow moonquakes, and synthetic accelerograms using a Kanai–Tajimi filter with particle swarm optimization. |
| `Cadena _et _al_ - 2020.txt` | Bibliographic reference | English | — | BibTeX entry and plain-text citation for the CONIITI 2020 paper, ready to paste into a `.bib` file or a reference list. |

### What the paper covers

- Motivation: scarcity and quality limitations of Apollo shallow-moonquake records.
- The Apollo seismic database tool used to query and retrieve LP records from DARTS/JAXA.
- A preliminary PSHA for shallow moonquakes.
- A first synthetic-accelerogram generation scheme based on a Kanai–Tajimi filter fitted with PSO.
- Discussion of the preliminary results and the roadmap towards the full methodology later developed in the thesis.

### Recommended use

- Read this first if you only need a **short, citable overview**.
- Use the `.txt` file to **cite the paper** without retyping the BibTeX entry.
- Follow up with the thesis (`0003`/`0004`) for the full methodology and validation.

---

## 0002 SMG User Manual

### Overview

User manual (v1.0, June 18, 2024) for the *Synthetic Moonquake Generator* (SMG), a MATLAB application that generates synthetic lunar accelerograms and response spectra from the parameters characterized in the thesis. It is the reference document for anyone who wants to **install, run, or understand the implementation** of the SMG.

### Documents

| File | Type | Language | Version | Description |
|------|------|----------|---------|-------------|
| `SMGUserManual.pdf` | User manual | English | v1.0 (2024-06-18) | Complete manual for the *Synthetic Moonquake Generator*: GUI description, code review of all source files, compilation steps, installation instructions, and license. |

### What the manual covers

- **Graphical user interface**: layout, controls, workflows, and expected inputs/outputs.
- **Code review**: walkthrough of every source file in the SMG, explaining the role of each module.
- **Compilation and packaging**: how to build the MATLAB application from source.
- **Installation**: prerequisites, MATLAB version requirements, and setup steps.
- **License and third-party components**: CC BY-SA 4.0 for the manual and the SMG, plus attribution for the bundled third-party *Image Mouse Zoom and Pan* component.

### Recommended use

- Read the manual **after** the thesis if you want to reproduce results, or **before** the thesis if you only want to use the software.
- Use it as the authoritative reference for the SMG's behaviour and for installation troubleshooting.

---

## 0003 Undergraduate Thesis (Spanish)

### Overview

Undergraduate thesis submitted at the School of Civil Engineering and Geomatics, Universidad del Valle (Cali, Colombia), in June 2025. It is the **full technical reference** for the project: it documents the complete methodology, the validation, the results, and the SMG application in detail. This Spanish version is the **authoritative** document.

### Documents

| File | Type | Language | Description |
|------|------|----------|-------------|
| `Arcila_Tesis_Pregrado_Civil.pdf` | Thesis | Spanish | *Generación de acelerogramas sintéticos para la Luna basados en la metodología de Kanai-Tajimi*. Covers Apollo LP record processing, regularized (water-level) deconvolution, PSO-based characterization, and the SMG application. |
| `Arcila_Tesis_Pregrado_Civil.txt` | Bibliographic reference | Spanish / English | BibTeX entry and plain-text citation for the thesis, ready to reuse in a reference list. |

### What the thesis covers

- **Introduction and motivation**: lunar seismic hazard, the Apollo Passive Seismic Experiment, and the need for synthetic records.
- **Data**: Apollo long-period (LP) horizontal records retrieved from DARTS/JAXA.
- **Preprocessing**: record selection, detrending, tapering, and filtering of the LP records.
- **Calibration**: instrument-response removal through water-level regularized deconvolution.
- **Characterization**: fitting of a Kanai–Tajimi-type filter and a temporal envelope to each record using particle swarm optimization (PSO).
- **Generation**: production of synthetic moonquake accelerograms and response spectra for the three moment-magnitude ranges (2.7–3.2, 3.3–3.6, 3.7–4.1).
- **Software**: description of the *Synthetic Moonquake Generator* GUI and its integration into the workflow.
- **Validation and results**: comparison and discussion of the synthetic records against the available Apollo data.
- **Conclusions and future work**.

### Recommended use

- Use this thesis as the **reference document** for the methodology and for any result reported in the paper or the manual.
- Use the `.txt` file to cite the thesis in Spanish-language or bilingual reference lists.

---

## 0004 Undergraduate Thesis (English Translation)

### Overview

Automatic English translation of the undergraduate thesis (`0003`). It preserves the technical content and structure of the Spanish original and is intended for readers who do not work in Spanish. The Spanish version (`0003`) remains the **authoritative** source in case of discrepancy.

### Documents

| File | Type | Language | Description |
|------|------|----------|-------------|
| `Undergraduate_Thesis_Automatic_Translation_EN.pdf` | Thesis (translation) | English | Automatic English translation of the undergraduate thesis. Same technical content and structure as `0003`. |
| `Undergraduate_Thesis_Automatic_Translation_EN.txt` | Bibliographic reference | English | BibTeX entry and plain-text citation for the English translation. |

### What the translation covers

All chapters and sections of the Spanish original: introduction and motivation, Apollo data, preprocessing, regularized deconvolution, PSO-based Kanai–Tajimi characterization, synthetic accelerogram generation, the SMG software, validation and results, and conclusions.

### Caveats

- The translation is **automatic**; terminology, figure captions, and equations may differ slightly from the Spanish original.
- When citing results, cite the **Spanish original** (`0003`) as the authoritative source.
- When citing the English version specifically, use the translation entry provided in its `.txt` file.

---

## Suggested Reading Order

1. **CONIITI 2020 paper (`0001`)** — short overview of the motivation and approach.
2. **Thesis, Spanish original (`0003`)** — full methodology, validation, and results (authoritative).
3. **Thesis, English translation (`0004`)** — if you prefer to read the thesis in English; same content as `0003`.
4. **SMG User Manual (`0002`)** — to use the software or understand its implementation.

Alternative paths:

- **If you only need a citation**: go straight to the `.txt` file of the relevant document.
- **If you only want to use the SMG**: read `0002` first, then consult `0003`/`0004` for the underlying methodology.
- **If you want to reproduce the workflow**: read `0003`/`0004` in full, then `0002` for the software details.

---

## Citing

For the conference paper:

```bibtex
@INPROCEEDINGS{9240257,
  author={Cadena, Paula and Ruiz, Santiago and Arcila, Oscar and Prado, Vanessa and Patiño, Andres and Gómez, Daniel and Cruz, Alejandro and Ospina, Lina and Gómez, Isabel},
  booktitle={2020 Congreso Internacional de Innovación y Tendencias en Ingeniería (CONIITI)},
  title={Preliminary approach to assess the seismic hazard on the Moon},
  year={2020},
  pages={1-6},
  doi={10.1109/CONIITI51147.2020.9240257}
}
```

For the thesis (Spanish original):

    Arcila Giraldo, O. A. (2025). Generación de acelerogramas sintéticos para la Luna basados en la metodología de Kanai-Tajimi [Undergraduate thesis]. Universidad del Valle, Santiago de Cali, Colombia.

For the English translation:

    Arcila Giraldo, O. A. (2025). Synthetic accelerograms for the Moon based on the Kanai–Tajimi methodology [Undergraduate thesis, English translation]. Universidad del Valle, Santiago de Cali, Colombia.

For the software manual:

    Arcila, O., Gómez, D., & Cruz, A. (2024). Synthetic Moonquake Generator User Manual, Version 1.0. Universidad del Valle.

The same entries are available as ready-to-paste BibTeX in the .txt files of 0001, 0003 and 0004.
Credits

    Oscar Arcila — author of the thesis and main developer of the SMG software.

    Daniel Gómez and Alejandro Cruz — thesis co-directors and SMG co-authors.

    Additional authors of the CONIITI 2020 paper are listed in the BibTeX entry above and in 0001/*.txt.

Research funded by the Universidad del Valle internal call project Metodología para la caracterización de la amenaza sísmica, generación de sismos sintéticos y espectros de diseño para la Luna (21078). Apollo seismic data were obtained from the Data ARchives and Transmission System (DARTS), provided by C-SODA at ISAS/JAXA.
Licensing and Usage Notes

Each document keeps its own license or publisher terms. Please verify them before reusing or redistributing anything from this repository. Known cases:

    SMG User Manual (0002): Creative Commons Attribution-ShareAlike 4.0 International (CC BY-SA 4.0). It includes unmodified third-party code (Image Mouse Zoom and Pan, Dany Cabrera, CC BY-SA 3.0).

    CONIITI 2020 paper (0001): © IEEE; consult the publisher's terms.

    Thesis (0003) and English translation (0004): subject to the policies of Universidad del Valle.

    Bibliographic reference files (.txt): provided for citation convenience; they do not alter the license of the document they describe.

This repository does not grant rights beyond those set by the original licenses.

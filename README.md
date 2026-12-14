# Documents Archive

A centralized archive of documents produced from long-running research, engineering, and software projects: papers, theses, technical reports, user manuals, and other written outputs.

This repository contains **documents only**. It does not contain source code, datasets, or build artifacts. Its purpose is to be a single, stable place to find the written outputs of each project, organized by project.

New documents are added over time, so the contents below are grouped by project.

## Projects

| Project | Documents | Topic |
|---------|-----------|-------|
| [0001: CONIITI 2020 Paper](./0001) | 2 files (PDF + TXT) | *Preliminary approach to assess the seismic hazard on the Moon* |
| [0002: SMG User Manual](./0002) | 1 file (PDF) | User manual for the *Synthetic Moonquake Generator* (SMG) |
| [0003: Undergraduate Thesis (Spanish)](./0003) | 2 files (PDF + TXT) | *Generación de acelerogramas sintéticos para la Luna basados en la metodología de Kanai-Tajimi* |
| [0004: Undergraduate Thesis (English Translation)](./0004) | 2 files (PDF + TXT) | English translation of the undergraduate thesis |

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

---

## 0001 CONIITI 2020 Paper

### Documents

| File | Type | Language | Description |
|------|------|----------|-------------|
| `Cadena _et _al_ - 2020.pdf` | Conference paper | English | *Preliminary approach to assess the seismic hazard on the Moon*. Overview of the Apollo seismic database tool, probabilistic seismic hazard assessment (PSHA) for shallow moonquakes, and synthetic accelerograms using a Kanai–Tajimi filter with particle swarm optimization. |

---

## 0002 SMG User Manual

### Documents

| File | Type | Language | Description |
|------|------|----------|-------------|
| `SMGUserManual.pdf` | User manual | English | User manual (v1.0, June 18, 2024) for the *Synthetic Moonquake Generator* (SMG), a MATLAB application that generates synthetic lunar accelerograms and response spectra. Includes GUI description, code review of all source files, compilation steps, installation instructions, and license. |

---

## 0003 Undergraduate Thesis (Spanish)

### Documents

| File | Type | Language | Description |
|------|------|----------|-------------|
| `Arcila_Tesis_Pregrado_Civil.pdf` | Thesis | Spanish | *Generación de acelerogramas sintéticos para la Luna basados en la metodología de Kanai-Tajimi* (Universidad del Valle, June 2025). Covers Apollo LP record processing, regularized (water-level) deconvolution, PSO-based characterization, and the SMG application. |

---

## 0004 Undergraduate Thesis (English Translation)

### Documents

| File | Type | Language | Description |
|------|------|----------|-------------|
| `Undergraduate_Thesis_Automatic_Translation_EN.pdf` | Thesis (translation) | English | Automatic English translation of the undergraduate thesis. Same technical content as `0003`, intended for readers who do not work in Spanish. |

> The translation is provided for convenience. In case of doubt, the original Spanish thesis (`0003`) is the authoritative version.

---

## Suggested Reading Order

1. **CONIITI 2020 paper (`0001`)** for a short overview of the motivation and approach.
2. **Thesis (`0003`)** for the full methodology, validation, and results in Spanish.
3. **English translation (`0004`)** if you prefer to read the thesis in English.
4. **SMG User Manual (`0002`)** to use the software or understand its implementation.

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

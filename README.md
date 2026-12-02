# Jarod Esareesingh

I build applied AI systems and browser-first tools. My MSc Data Science project is the best place to see how I take a research idea from prototype to evaluation.

## Featured research: TTLAB Research Advisor

[![Explore TTLAB Research Advisor](https://img.shields.io/badge/TTLAB-Explore_the_project-2563eb?style=for-the-badge)](https://github.com/Updeus/ttlab-research-advisor) [![Platform CI](https://github.com/Updeus/ttlab-research-advisor/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/Updeus/ttlab-research-advisor/actions/workflows/ci.yml)

**A research platform that turns a publication archive into a searchable, evidence-linked collection.** Ask a question about the literature and follow the answer back to the paper, page or section, and supporting excerpt.

- **Full-text search and Q&A:** Compare keyword, dense-vector and hybrid retrieval. When the system can’t find enough evidence, it can abstain rather than generate an answer.
- **Literature exploration:** Browse topics, authors and related papers. An Ollama-assisted idea generator labels its output as suggestions, separate from paper findings.
- **Reproducible evaluation:** The frozen experimental corpus covered **96 papers and 719 eligible text chunks**. The repository documents how I evaluated retrieval and citation quality, including where the system fell short.

**Stack:** Python, FastAPI, React, TypeScript, PyMuPDF and Sentence Transformers.

[Source code](https://github.com/Updeus/ttlab-research-advisor) · [Research methodology](https://github.com/Updeus/ttlab-research-advisor/blob/main/docs/METHODOLOGY.md) · [Thesis source](https://github.com/Updeus/ttlab-research-advisor/tree/main/thesis)

### See how an idea links back to the literature

This Idea Generator walkthrough uses synthetic data. The interface separates a suggested thesis direction from the supporting evidence and lets the reader open the cited source page.

<a href="https://github.com/Updeus/ttlab-research-advisor/blob/ec330119ca60bc02bc487285ad81f6d4a5476b97/thesis/figures/screenshots/idea-generator-current.png">
  <img src="https://raw.githubusercontent.com/Updeus/ttlab-research-advisor/ec330119ca60bc02bc487285ad81f6d4a5476b97/thesis/figures/screenshots/idea-generator-current.png" width="340" alt="Synthetic TTLAB Idea Generator example showing a thesis idea card with source citations and page references. Click to open the full-size screenshot." />
</a>

[Full-size demo](https://github.com/Updeus/ttlab-research-advisor/blob/ec330119ca60bc02bc487285ad81f6d4a5476b97/thesis/figures/screenshots/idea-generator-current.png) · [Demo data provenance](https://github.com/Updeus/ttlab-research-advisor/blob/ec330119ca60bc02bc487285ad81f6d4a5476b97/thesis/figures/screenshots/governance-capture-manifest.json)

## Also building: Baabaa Sheep Tools

A collection of browser-first tools for everyday work with PDFs, images, video and text.

[![Baabaa Sheep Tools live catalog](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fwww.baabaasheep.party%2Fapi%2Fcatalog-count&query=%24.toolCount&label=Baabaa%20Sheep%20Tools&suffix=%20tools&color=0f766e&style=for-the-badge)](https://www.baabaasheep.party/) [![Portfolio](https://img.shields.io/badge/Portfolio-View-1d4ed8?style=for-the-badge)](https://jarod.baabaasheep.party/)

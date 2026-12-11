# DashWorld: Benchmarking Visual World Modeling on Dashboards

[![Project Website](https://img.shields.io/badge/Project-Website-teal)](https://dashworldbench.github.io/)

**Authors:** Amirhossein Dabiriaghdam, Amirhossein Abaskohi, Mir Rayat Imtiaz Hossain, Adyesha Singhdeo, Lele Wang, and Giuseppe Carenini

University of British Columbia

This is the official repository for DashWorld: Benchmarking Visual World Modeling on Dashboards.

DashWorld is a benchmark designed to evaluate the ability of multimodal models to predict, generate, and reason about visual state transitions in real-world interactive dashboards. This repository contains the benchmark data, evaluation code, question-generation pipeline, and transition collection tools.

## Overview

DashWorld is a benchmark for evaluating visual world modeling on real-world interactive dashboards. It examines whether multimodal models can anticipate the visual consequences of actions, reason about state transitions, and infer actions from observed changes.

DashWorld comprises five evaluation tasks:

- **Pick the Future (PtF):** Select the resulting dashboard state given an action.
- **Pick the Action (PtA):** Identify the action responsible for an observed transition.
- **Render the Future (RtF):** Generate the resulting dashboard state.
- **Describe the Future (DtF):** Describe the expected visual changes and preserved content.
- **Describe the Action (DtA):** Infer and describe the action underlying a transition.

## Paper and Project Website

- [Project Website](https://dashworldbench.github.io/)
- Paper: arXiv link coming soon.

## Citation

If you use DashWorld in your research, please cite our paper. The BibTeX entry will be added once the arXiv preprint is available.

## Contact

For questions or feedback, please open an issue in this repository.

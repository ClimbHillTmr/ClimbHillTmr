<div align="center">

<img src="https://climbhilltmr.github.io/brand-mark.png" width="46" alt="Qi Guo brand mark" />

# Qi Guo

**Machine Learning for Physical & Clinical Systems · 让 AI 走进真实的物理世界**

<sub>PhD Student in Electronic Information @ SUSTech · MSc Statistics & Computational Finance @ York</sub>

<br />

[![Homepage](https://img.shields.io/badge/Homepage-climbhilltmr.github.io-205b6d?style=flat-square)](https://climbhilltmr.github.io/)
[![Publications](https://img.shields.io/badge/Publications-5_Papers_&_BibTeX-3e6965?style=flat-square)](https://climbhilltmr.github.io/#publications)
[![Private R&D](https://img.shields.io/badge/R&D-UV--NIL_&_Etching-506872?style=flat-square)](https://climbhilltmr.github.io/#private-rd)
[![Email](https://img.shields.io/badge/Email-qig@muse.ai-765e4c?style=flat-square)](mailto:qig@muse.ai)

</div>

---

### Research Focus · 研究方向

- **◎ Intelligent Sensing** — Temperature-modulated MEMS gas sensor arrays, physics-informed deep learning, and long-term drift recovery (*Advanced Science*, 2026, Co-First †).
- **▧ Semiconductors & Physical Modeling** — Physical modeling, numerical computing, and statistical methods to study semiconductor manufacturing (*半导体工艺与物理建模：研究如何用物理建模、数值计算与统计方法分析半导体制造过程*), focusing on **inkjet UV-NIL** and **dry etching**.
- **⌁ Clinical Machine Learning** — Longitudinal hemodialysis modeling under strict temporal causality, PROBAST+AI auditability, and multicenter validation.
- **⠿ Microfluidics & Research Systems** — Droplet computer vision (`YOLO` / `SAM`), collision-free path planning, and verifiable lab infrastructure.

---

### Open Source · 开源项目

- **[InkWave](https://github.com/ClimbHillTmr/inkwave)** (`v0.2.0` · [Live Demo](https://climbhilltmr.github.io/inkwave/)) — Clean-room "WaveDrom for Piezo Inkjet": bidirectional JSON5 & draggable canvas editor, Bogy–Talke 1D acoustic & Helmholtz LEM simulator, DRC linter, and publication-grade SVG/PDF/SPICE/AWG exports (`TypeScript`, zero-DOM `@inkwave/cli`).
- **[windows-rig-mcp](https://github.com/ClimbHillTmr/windows-rig-mcp)** — Self-hosted MCP server for Windows test rigs over Tailscale or LAN/VPN (`Codex` / `Claude Code`, Tier 1 read-only default, `rig1:` connect codes, `Doctor.cmd`, rollback-safe upgrades, and operator panel).
- **[Medical Research Harness](https://github.com/ClimbHillTmr/Helper_for_Assessing_Risk_of_Bias_PROBAST)** (`v0.2.0`) — Zero-dependency Python CLI (`mrh`) & Agent Skill for PROBAST+AI clinical prediction provenance and leakage auditing.
- **[dot-hermes-control](https://github.com/ClimbHillTmr/dot-hermes-control)** — Agent skill & bridge interface specification for auditable remote task orchestration.
- **[climbhilltmr.github.io](https://climbhilltmr.github.io/)** — Bilingual academic homepage with solar day/night theme, searchable publications, and one-click BibTeX.

---

### Private / 私有研发项目 · Inkjet UV-NIL & Semiconductor Etching

- **Inkjet UV-NIL Full-Stack (6 Private Repos)** — End-to-end R&D across thin-film lubrication PDEs, LithoBench layout geometry, GDSII-driven drop recipe generation (DRG), full-stack orchestration, unified hardware SDK, and Xaar 1003 AMp waveform droplet metrology (`1.947 pL` clean single droplet).
- **Semiconductor Dry Etching ML (2 Private Repos)** — Small-sample physics-aware ML (`ScAlN` ICP-RIE) and multi-fidelity Bayesian optimization (`ScAlN` / `Cr`).

<details>
<summary><b>展开查看 8 个私有研发项目清单与进展 / View all 8 private R&D repos</b></summary>
<br />

| Track | Repository (`Private`) | Summary & Progress |
| :--- | :--- | :--- |
| **NIL 物理底座** | `NIL-Fixed-Grid-Process-Optimization` | Fail-closed reduced lubrication PDE solver (`214` tests passed) transitioning to fixed-grid discrete recipe optimization. |
| **NIL 版图底座** | `NIL-Synth` | LithoBench industrial layout computational geometry transfer (`545k` files audited, `18` pilot cases passing). |
| **NIL 配方原型** | `nil-gds-drg-v3` | Upstream GDSII-driven DRG & physics-surrogate auditing FastAPI prototype (`Docker`, `31` test modules). |
| **NIL 全栈中台** | `DRG_Project_Suite` | Full-stack NIL DRG & industrial control suite (`React` + `Node.js` + `FastAPI/Celery`, `v1.2.1` gate passed). |
| **NIL 机台 SDK** | `inkjet_printing_sdk` | Unified MVS + Delta + Meteor + DMT inkjet hardware SDK (`482` offline tests passed; dry-run motion/waveform verified). |
| **NIL 波形实证** | `xaar-waveform-research` | Xaar 1003 AMp waveform reverse engineering & droplet metrology (`1.947 pL` clean single droplet in Round 3). |
| **半导体刻蚀 I** | `Etching_ICPwithRIE` | Small-sample (`N=41`) physics-aware ML & active optimization for `ScAlN` ICP-RIE dry etching. |
| **半导体刻蚀 II** | `PhysicsInformedBayesianEtchingRecipe` | Physics-compressed multi-fidelity Bayesian optimization (`7D DKL-MFBO` for `ScAlN`; `3D` `Cr` diagnostics & DOE). |

> Repositories are currently private (no public URLs). For collaboration or technical exchange, email **[qig@muse.ai](mailto:qig@muse.ai?subject=Technical%20Inquiry%20-%20NIL%20%2F%20Semiconductor%20R%26D)**.

</details>

---

### Tech Stack · 技术栈

<p>
  <img src="https://img.shields.io/badge/Python-205b6d?style=flat-square&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/TypeScript-3e6965?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/PyTorch-506872?style=flat-square&logo=pytorch&logoColor=white" alt="PyTorch" />
  <img src="https://img.shields.io/badge/SciPy_%2F_NumPy-205b6d?style=flat-square&logo=numpy&logoColor=white" alt="SciPy / NumPy" />
  <img src="https://img.shields.io/badge/OpenCV_%2F_YOLO_%2F_SAM-3e6965?style=flat-square&logo=opencv&logoColor=white" alt="OpenCV / YOLO / SAM" />
  <img src="https://img.shields.io/badge/FastAPI-506872?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI" />
  <img src="https://img.shields.io/badge/React-205b6d?style=flat-square&logo=react&logoColor=white" alt="React" />
  <img src="https://img.shields.io/badge/Docker-3e6965?style=flat-square&logo=docker&logoColor=white" alt="Docker" />
  <img src="https://img.shields.io/badge/MCP_%2F_Tailscale-506872?style=flat-square" alt="MCP / Tailscale" />
</p>

---

<div align="center">
  <sub><b>Stay curious. Follow the evidence.</b> · 保持好奇，尊重证据。 · Full portfolio &amp; BibTeX at <a href="https://climbhilltmr.github.io/">climbhilltmr.github.io</a></sub>
</div>

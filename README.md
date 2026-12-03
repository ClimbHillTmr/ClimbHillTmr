<div align="center">

# <img src="https://climbhilltmr.github.io/brand-mark.png" width="30" alt=""> Qi Guo

**Machine Learning for Physical & Clinical Systems · 让 AI 走进真实的物理世界**

*Doctoral Student in Electronic Information @ SUSTech · MSc Statistics & Computational Finance @ York*

[![Academic Homepage](https://img.shields.io/badge/Academic_Homepage-climbhilltmr.github.io-205b6d?style=flat-square)](https://climbhilltmr.github.io/)
[![Publications](https://img.shields.io/badge/Publications-Selected_Papers_&_BibTeX-3e6965?style=flat-square)](https://climbhilltmr.github.io/#publications)
[![Open Source](https://img.shields.io/badge/Projects-Open_Source_&_Private_R&D-506872?style=flat-square)](https://climbhilltmr.github.io/#projects)
[![Email](https://img.shields.io/badge/Email-qig@muse.ai-765e4c?style=flat-square)](mailto:qig@muse.ai)

</div>

---

### Research Focus · 研究方向

| Domain | Focus |
| :--- | :--- |
| **◎ Intelligent Sensing** | Temperature-modulated MEMS gas sensor arrays, physics-informed deep learning, and long-term drift recovery.<br>*气体传感阵列、温度调制、物理引导深度学习与长期漂移恢复* |
| **▧ Semiconductors & Physical Modeling** | Physical modeling, numerical computing, and statistical methods to study semiconductor manufacturing—spanning inkjet UV-NIL (thin-film lubrication PDEs, layout-driven drop recipe generation, printhead waveform droplet control) and physics-informed Bayesian optimization for dry etching.<br>*半导体工艺与物理建模：研究如何用物理建模、数值计算与统计方法分析半导体制造过程，聚焦喷墨 UV-NIL（薄膜润滑建模、版图驱动液滴配方生成 DRG、压电喷头微滴控制）与干法刻蚀物理引导优化。* |
| **⌁ Clinical Machine Learning** | Longitudinal modeling of hemodialysis instability under strict temporal causality, PROBAST+AI auditability, and multicenter validation.<br>*血液透析血流动力学不稳定性纵向建模、时间因果边界、PROBAST+AI 溯源审计与多中心外部验证* |
| **⠿ Microfluidic & Research Systems** | Droplet computer vision (YOLO / SAM), collision-free path planning, and verifiable agentic infrastructure for lab workstations.<br>*数字微流控液滴视觉检测与路径规划，以及面向实验工作站的可验证科研工程系统* |

### Featured Open Source · 近期开源项目

| Project | Highlights | Stack |
| :--- | :--- | :--- |
| **[windows-rig-mcp](https://github.com/ClimbHillTmr/windows-rig-mcp)** | Self-hosted MCP server for Windows test rigs over Tailscale (Codex & Claude Code) with one-click setup, Tier 1–3 permissions (read-only default), session-aware health diagnostics, and an operator panel.<br>*通过 Tailscale 私网一键接入 Windows 真机的自托管 MCP 网关，提供默认只读三级权限、会话健康诊断与操作面板* | `Python` · `MCP` · `Tailscale` |
| **[Medical Research Harness](https://github.com/ClimbHillTmr/Helper_for_Assessing_Risk_of_Bias_PROBAST)** | Zero-dependency Python 3.10+ CLI (`mrh`) & coding-agent skill for PROBAST / PROBAST+AI clinical prediction auditing—protocol locking, cohort/fold leakage checks, planned-vs.-executed fit reconciliation, static code inspection, and JATS XML indexing.<br>*零第三方依赖的临床预测模型方法学溯源与偏倚风险审计工具包及 Agent Skill* | `Python Stdlib` · `PROBAST+AI` · `CLI` |
| **[dot-hermes-control](https://github.com/ClimbHillTmr/dot-hermes-control)** | Agent skill and bridge interface specification for auditable remote task orchestration with Hermes via authorized server environments (stable request IDs, commit-intent tracking, and explicit permission boundaries).<br>*面向已授权任务环境的 Hermes 协作控制技能与桥接接口规范* | `Agent Skill` · `Spec` |
| **[climbhilltmr.github.io](https://climbhilltmr.github.io/)** | Bilingual academic homepage with solar sunrise/sunset auto-switching Shoreline theme, searchable publications, and one-click BibTeX citations.<br>*双语学术主页：支持日出日落自动昼夜切换、论文检索与一键 BibTeX 引用* | `HTML` · `CSS` · `JavaScript` |

### Private / 私有研发项目 · Inkjet UV-NIL & Semiconductor Etching

> The repositories below are currently **private** (links intentionally omitted). For technical exchange, research collaboration, or demos, feel free to email **[qig@muse.ai](mailto:qig@muse.ai?subject=Technical%20Inquiry%20-%20NIL%20%2F%20Semiconductor%20R%26D)**.

| Track | Repository (`Private`) | Positioning, Core Methods & Progress | Stack |
| :--- | :--- | :--- | :--- |
| **NIL 物理底座** | `NIL-Fixed-Grid-Process-Optimization` | Fail-closed reduced thin-film lubrication PDE solver transitioning toward discrete droplet-recipe optimization on fixed diamond grids. Reduced baseline verified (`214` tests passed).<br>*Fail-closed 约化薄膜润滑 PDE 求解器，正向固定菱形点阵离散配方优化演进（旧约化基线 214 项测试复审通过）* | `Python` · `Lubrication PDE` |
| **NIL 版图底座** | `NIL-Synth` | Process-constrained computational geometry transfer protocol and benchmark suite built on LithoBench industrial layouts (`545k` files audited, `18` pilot cases passing regression; advancing coordinate registration).<br>*基于 LithoBench 工业版图的工艺限定 NIL 计算几何迁移协议与案例库（已完成 54.5 万文件审计与 18 例先导验证）* | `Python` · `GDSII` · `Geometry` |
| **NIL 配方原型** | `nil-gds-drg-v3` | Upstream GDSII-driven reduced-order Drop Recipe Generation (DRG) and physics-surrogate auditing FastAPI prototype (containerized offline prototype with `31` test modules).<br>*上游 GDSII 驱动的降阶液滴配方生成（DRG）与物理代理审计 FastAPI 原型（已 Docker 化，31 个测试模块）* | `FastAPI` · `GDSII` · `Docker` |
| **NIL 全栈中台** | `DRG_Project_Suite` | Full-stack NIL droplet recipe computation and industrial control integration suite (`v1.2.1` software gate & Docker builds passing; hardware routing verified in simulation mode).<br>*NIL 全栈 DRG 配方计算与工业控制集成套件（v1.2.1 门禁与容器构建通过，当前处于仿真联调阶段）* | `React` · `Node.js` · `FastAPI` · `Celery` |
| **NIL 机台 SDK** | `inkjet_printing_sdk` | Unified multi-subsystem inkjet hardware control SDK (vision, motion, printhead electronics, drop metrology) & 32-bit host control (`482` offline regression tests passed; dry-run axis motion & waveform dispatch verified on hardware).<br>*多子系统合一喷墨打印控制 SDK 与 32 位上位机（482 项离线回归通过，已完成真机轴动与首下波形干跑）* | `Python` · `Hardware SDK` · `Vision` |
| **NIL 波形实证** | `xaar-waveform-research` | Xaar 1003 AMp waveform reverse engineering, safe external-parameter micro-droplet control (targeting `1.0–1.5 pL`), and experimental print metrology (`1.947 pL` clean single droplet achieved in Round 3; Round 4 protocol frozen).<br>*Xaar 1003 AMp 波形逆向、安全外参微滴控制（冲刺 1.0–1.5 pL）与实印计量（Round 3 实印打出 1.947 pL 干净单滴）* | `Python` · `Waveforms` · `Metrology` |
| **半导体刻蚀 I** | `Etching_ICPwithRIE` | Small-sample (`N=41`) physics-aware ML and active optimization for ScAlN piezoelectric thin-film ICP-RIE dry etching (bilingual reports completed; 0D plasma descriptors improve angle modeling).<br>*ScAlN 压电薄膜 ICP-RIE 干法刻蚀小样本（N=41）物理感知 ML 与主动优化框架（已完成中英文研究报告）* | `Python` · `0D Plasma ML` |
| **半导体刻蚀 II** | `PhysicsInformedBayesianEtchingRecipe` | Physics-compressed multi-fidelity Bayesian optimization for ScAlN (`7D DKL-MFBO`) and Cr photomask (`3D`) etching; diagnostic analysis identified mechanistic sign-inversion & right-censoring, guiding `RF + Ridge` modeling and a 12-point physics-discovery DOE.<br>*ScAlN（7D DKL-MFBO）与 Cr 光掩模（3D）物理压缩多保真度贝叶斯刻蚀优化与机理诊断框架* | `Python` · `DKL-MFBO` · `Bayesian Opt` |

### Selected Recent Publications · 近期代表论文

- **Advanced Science (2026)** · *Co-First Author †* — [Temperature-Modulated MEMS Gas Sensor Array Enabled by Physics-Informed Deep Learning for Thermal-Runaway Characteristic Gas Discrimination](https://doi.org/10.1002/advs.77784)
- **Journal of Medical Systems (2025)** · *Co-First Author †* — [Prediction Model of Intradialytic Hypertension in Hemodialysis Patients Based on Machine Learning](https://doi.org/10.1007/s10916-025-02237-5)
- See all 5 publications and downloadable `.bib` citations at **[climbhilltmr.github.io/#publications](https://climbhilltmr.github.io/#publications)**.

### Toolkit · 工具与方法

- **ML & Statistics**: `Python` · `PyTorch` · `LightGBM` · `SciPy / NumPy` · `Bayesian Optimization` · `PROBAST+AI`
- **Semiconductor & Vision**: `UV-NIL / DRG` · `GDSII / LithoBench` · `Numerical PDEs` · `OpenCV` · `YOLO` · `SAM`
- **Systems & Agentic Infra**: `Model Context Protocol (MCP)` · `Tailscale` · `FastAPI` · `React` · `Docker` · `Hardware SDK`

---

<div align="center">
  <sub><b>Stay curious. Follow the evidence.</b> · 保持好奇，尊重证据。</sub>
</div>

<div align="center">

# K1-Qwen3.5

**SpacemiT K1-X RISC-V 端侧大模型推理优化 · 指标概览**

<p>
  <a href="#中文说明">中文</a> &nbsp;·&nbsp; <a href="#english-summary">English</a>
</p>

<p>
  <img src="https://img.shields.io/badge/Competition-CIE_RISC--V_Finalist-111827?style=flat-square" alt="Finalist" />
  <img src="https://img.shields.io/badge/Platform-SpacemiT_K1--X_(8C)-1E3A5F?style=flat-square" alt="Platform" />
  <img src="https://img.shields.io/badge/Memory_Limit-8_GB_(Swap%3D0)-0F766E?style=flat-square" alt="Memory" />
  <img src="https://img.shields.io/badge/Details-Withheld_Pending_Finals-B45309?style=flat-square" alt="Withheld" />
</p>

</div>

> **比赛保密说明 / Disclosure Notice**  
> 本项目仍在 **CIE 全国 RISC-V 高水平创新及应用大赛（进迭时空赛道）** 总决赛赛段进行中。为保护参赛成果，**当前仓库仅公开高层结果指标与汇总对比图表，所有优化思路、实现方案、技术报告与源码均暂不公开**，待决赛结束后再行发布。  
> *Because this competition is still in progress, only high-level metrics and summary charts are shown here. Optimization methods, technical reports, and source code are withheld until after the finals conclude.*

---

## 📊 指标对比总览 / Results vs. Official Baseline

<div align="center">
  <img src="assets/k1_results_overview.png" alt="K1-Qwen3.5 High-Level Benchmark Results" width="100%" />
</div>

| 模型 / Model | 8K 预填充提速 / Prefill | 8K 耗时降幅 / End-to-End Time | 生成提速 / Generation | 峰值内存变化 / Peak RAM |
| :--- | :---: | :---: | :---: | :---: |
| **Qwen3.5-4B** | **+489%** | **−83%** (24 min → 4 min) | **+710%** | **−18%** (−743 MB) |
| **Qwen3.5-2B** | **+215%** | **−61%** | **+409%** | — |

---

<a id="中文说明"></a>

## 中文说明

- **赛事**：CIE 全国 RISC-V 高水平创新及应用大赛 · 进迭时空赛道（**已晋级总决赛，待赛**）。
- **测试边界**：在 8 核 **SpacemiT K1-X RISC-V** 平台（严格限制 `8 GB` 内存、关闭 Swap）上，以官方开源版本为统一基线完成 **Qwen3.5-2B / 4B** 双规格同环境对比。
- **团队**：双人团队（虞基列、张珅豪）。
- **状态**：完整报告、细节图表与开源代码将在决赛结束后视规则统一开放。

<a id="english-summary"></a>

## English Summary

- **Competition**: CIE National RISC-V High-Level Innovation & Application Competition — SpacemiT Track (**Finalist, pending finals**).
- **Benchmark Scope**: Same-environment comparison against the official baseline for **Qwen3.5-2B / 4B** on an 8-core **SpacemiT K1-X RISC-V** platform capped at `8 GB` RAM (`Swap=0`).
- **Team**: Yu Jilie & Zhang Shenhao.
- **Release Plan**: Technical methodology, detailed breakdowns, and source code will be released only after the competition finals conclude.

---

<div align="center">
  <sub>Author: Yu Jilie (Peking University) · <a href="mailto:2601210535@stu.pku.edu.cn">2601210535@stu.pku.edu.cn</a> · <a href="https://github.com/guaibei">github.com/guaibei</a></sub>
</div>

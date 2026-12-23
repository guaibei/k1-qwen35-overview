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

---

<a id="中文说明"></a>

## 端侧推理优化与回归评测

**2026.08–2026.12 · 双人团队 · CIE 全国 RISC-V 高水平创新及应用大赛进迭时空赛道，晋级总决赛**

团队在 Linux 和 llama.cpp 环境下测试 Qwen3.5-4B 与 Qwen3.5-2B。我的工作是设计同板对照实验、复核性能与输出质量。开发过程中使用 AI 编程工具辅助实现候选方案。

### 4B 长文本测试

在同一块 8 核 SpacemiT K1-X RISC-V 板上，将内存上限设为 8 GB，关闭 Swap。下表对应决赛 V5.0 报告的 8K 档任务，输入 7,680 个 token，生成 32 个 token。基线和团队方案各取该档一次实测。

| 指标 | 官方基线 | 团队方案 |
| --- | ---: | ---: |
| 预填充吞吐量 | 5.515 token/s | 31.173 token/s |
| 生成吞吐量 | 0.6644 token/s | 2.3298 token/s |
| 端到端耗时 | 1,439.140 秒 | 259.701 秒 |

**端到端耗时由约 1,439 秒降至 260 秒，缩短约 82%。** 按未取整耗时计算，降幅为 81.95%，加速约 5.54 倍。该结果覆盖整套团队方案，无法据此单独给某项优化分配收益。

### 回归与其他模型

- 针对数值偏差和偶发崩溃，构造最小用例排查算子误差与栈溢出。使用长文本检索、配对困惑度抽检输出质量，记录失败条件。抽检范围有限。
- 2B 使用该模型自己的官方基线和团队方案。8K 档端到端耗时从 505.174 秒降至 197.307 秒，缩短约 61%。两种模型单独比较。

团队成员为虞基列、张珅豪。此页公开汇总指标与验证范围，比赛代码、优化实现和完整实验资料按赛事规则保留。

---

<a id="english-summary"></a>

## English Summary

**CIE RISC-V competition finalist · two-person team.** I designed the comparisons and reviewed performance and quality checks. Both configurations ran on the same SpacemiT K1-X with an 8 GB memory limit and swap disabled.

The 4B long-context case used 7,680 input tokens and 32 output tokens. End-to-end time fell from **1,439.140 s to 259.701 s**, an **81.95%** reduction for the complete team solution. Each configuration has one measured run for this case. The 2B comparison used its own baseline and went from 505.174 s to 197.307 s.

---

<div align="center">
  <sub>Author: Yu Jilie (Peking University) · <a href="mailto:2601210535@stu.pku.edu.cn">2601210535@stu.pku.edu.cn</a> · <a href="https://github.com/guaibei">github.com/guaibei</a></sub>
</div>

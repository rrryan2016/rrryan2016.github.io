---
title: "Agent Paper | FRAME: Fact-Grounded Reasoning and Arbitration for Multiple Embodied Agents on Edge Devices"
date: "2026-12-16"
tags: ["Agent", "cs.RO", "cs.AI", "cs.MA"]
paper_title: "FRAME: Fact-Grounded Reasoning and Arbitration for Multiple Embodied Agents on Edge Devices"
paper_url: "https://arxiv.org/abs/2612.22655v1"
pdf_url: "https://arxiv.org/pdf/2612.22655v1"
arxiv_id: "2612.22655v1"
authors: "Yaxuan Wang, Zeming Li, Ruizi Yu, Yaoming Li, Yangyujia Wang, BoWen Ye, Ruiqi Ma, Wenming Zhou, Tong Yang"
summary_model: "fallback-llm-error"
---
## 论文速览

这篇论文属于 **Agent** 方向。由于当前环境没有配置 `OPENAI_API_KEY` 或 `LLM_API_KEY`，本文先保存 arXiv 元数据和摘要，方便你后续人工润色或重新运行大模型摘要生成。

- **论文标题**：FRAME: Fact-Grounded Reasoning and Arbitration for Multiple Embodied Agents on Edge Devices
- **作者**：Yaxuan Wang, Zeming Li, Ruizi Yu, Yaoming Li, Yangyujia Wang, BoWen Ye et al.
- **arXiv ID**：2612.22655v1
- **分类**：cs.RO, cs.AI, cs.MA

## 摘要原文

> Multi-agent embodied systems can accomplish complex tasks through coordinated perception and
> action. However, when these systems are deployed on resource-constrained edge devices, small
> vision-language models (VLMs) must reason over growing interaction histories while handling
> inter-agent task dependencies and resource conflicts. We propose FRAME, a semi-centralized
> coordination framework designed for small VLMs. FRAME couples context management with execution
> scheduling through a shared coordination memory grounded in observations and execution feedback.
> This design provides compact, agent-specific decision contexts and allows local VLMs to select
> actions independently while the framework coordinates inter-agent dependencies and resource
> conflicts. Using Qwen3-VL-4B-Instruct, FRAME achieves higher task completion than the native
> methods across four simulation benchmarks, increasing task completion from 63.91% to 90.97% on
> MAP-THOR and from 71.25% to 79.17% on TDW-MAT. On MAP-THOR, TDW-MAT, and COHERENT, FRAME with a
> 4B model surpasses both ReAct and the native methods using 32B models in success rate and task
> completion. In real-world collaborative search, FRAME finds all five targets, compared with
> three for ReAct, while reducing task time by approximately 9.3%, lowering the intersection over
> union of the robots' explored areas from 34.27% to 16.96%, and increasing exploration coverage
> by 23.47 percentage points. These results demonstrate improved coordination performance and
> execution efficiency with small on-device VLMs, highlighting the potential to reduce reliance on
> larger models and cloud-based planning for the evaluated tasks. Code is available at
> https://anonymous.4open.science/r/tdw-mat-04E5.

## 阅读提示

建议重点检查论文是否提供了新的任务设定、数据集、模型结构、评测协议或 Agent 工作流设计。如果它只提出概念性框架，需要进一步阅读正文确认实验强度和可复现性。

## 对我的研究启发

由于当前文章是 fallback 摘要，还没有调用大模型进行个性化分析。建议人工阅读时重点判断它是否能迁移到遥感变化检测、变化描述、遥感 VLM 或 Agent 科研流程中，例如是否能改进双时相特征对齐、变化区域解释、跨模态指令数据构造、工具调用式误差分析或自动实验编排。

## 可实践方案

- 将论文中的核心建模思路映射到双时相遥感输入，设计一个最小可行 baseline。
- 检查是否能构造变化检测/变化描述指令数据，用于 VLM 微调或评测。
- 设计一组消融实验，比较原始方法、遥感适配版本和现有变化检测模型。
- 如果论文涉及 Agent，将其拆解为数据检索、模型推理、结果评估、错误归因等可调用工具链。

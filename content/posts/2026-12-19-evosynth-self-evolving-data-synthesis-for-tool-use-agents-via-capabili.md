---
title: "Agent Paper | EvoSynth: Self-Evolving Data Synthesis for Tool-Use Agents via Capability Diagnosis"
date: "2026-12-19"
tags: ["Agent", "cs.AI"]
paper_title: "EvoSynth: Self-Evolving Data Synthesis for Tool-Use Agents via Capability Diagnosis"
paper_url: "https://arxiv.org/abs/2612.29131v1"
pdf_url: "https://arxiv.org/pdf/2612.29131v1"
arxiv_id: "2612.29131v1"
authors: "Yifan Zhou, Wenhao Wang, Ruiwen Hu, Yaxin Du, Yijun Lu, Lifeng Fan, Siheng Chen"
summary_model: "fallback-llm-error"
---
## 论文速览

这篇论文属于 **Agent** 方向。由于当前环境没有配置 `OPENAI_API_KEY` 或 `LLM_API_KEY`，本文先保存 arXiv 元数据和摘要，方便你后续人工润色或重新运行大模型摘要生成。

- **论文标题**：EvoSynth: Self-Evolving Data Synthesis for Tool-Use Agents via Capability Diagnosis
- **作者**：Yifan Zhou, Wenhao Wang, Ruiwen Hu, Yaxin Du, Yijun Lu, Lifeng Fan et al.
- **arXiv ID**：2612.29131v1
- **分类**：cs.AI

## 摘要原文

> Automated data synthesis helps improve LLMs on long-horizon tool-use tasks, yet existing methods
> often fail to target specific weaknesses while relying on costly executable environments. To
> address these limitations, we propose \textsc{EvoSynth}, a self-evolving, execution-free data
> synthesis framework that can dynamically adjust the synthetic distribution of training data
> based on the current capabilities and weaknesses of the model. \textsc{EvoSynth} maintains a
> hierarchical capability evolution tree (HCET), by analyzing the model's evaluation failures,
> refining the generalized capability nodes into more specific capability sub-nodes, and using
> these capability nodes to guide data synthesis, thereby specifically addressing the model's
> weaknesses. Additionally, we introduce an LLM-based World Simulator to directly simulate the
> observations from environment when model interacting with tools. By combining the synthesized
> target trajectories with historical datasets, \textsc{EvoSynth} uses only supervised fine-tuning
> to train the Qwen3-8B model, achieving the highest performance improvements of +26.80\%,
> +34.31\%, +17.24\%, and +5.91\% on MCP-Universe, MCP-Atlas, Claw-Eval, and Toolathlon
> respectively. This model outperforms all 8B to 14B parameter-scale agent training baselines in
> multiple benchmark tests and achieves even better performance on some tasks than much larger
> foundation models.

## 阅读提示

建议重点检查论文是否提供了新的任务设定、数据集、模型结构、评测协议或 Agent 工作流设计。如果它只提出概念性框架，需要进一步阅读正文确认实验强度和可复现性。

## 对我的研究启发

由于当前文章是 fallback 摘要，还没有调用大模型进行个性化分析。建议人工阅读时重点判断它是否能迁移到遥感变化检测、变化描述、遥感 VLM 或 Agent 科研流程中，例如是否能改进双时相特征对齐、变化区域解释、跨模态指令数据构造、工具调用式误差分析或自动实验编排。

## 可实践方案

- 将论文中的核心建模思路映射到双时相遥感输入，设计一个最小可行 baseline。
- 检查是否能构造变化检测/变化描述指令数据，用于 VLM 微调或评测。
- 设计一组消融实验，比较原始方法、遥感适配版本和现有变化检测模型。
- 如果论文涉及 Agent，将其拆解为数据检索、模型推理、结果评估、错误归因等可调用工具链。

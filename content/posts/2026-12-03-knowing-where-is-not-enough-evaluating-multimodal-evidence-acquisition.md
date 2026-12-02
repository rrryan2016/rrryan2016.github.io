---
title: "Agent Paper | Knowing Where Is Not Enough: Evaluating Multimodal Evidence Acquisition in Search Agents"
date: "2026-12-03"
tags: ["Agent", "cs.AI"]
paper_title: "Knowing Where Is Not Enough: Evaluating Multimodal Evidence Acquisition in Search Agents"
paper_url: "https://arxiv.org/abs/2612.02456v1"
pdf_url: "https://arxiv.org/pdf/2612.02456v1"
arxiv_id: "2612.02456v1"
authors: "John Lau, Ziheng Tan, Chenyu Lu, Sing Wing Shu, Ben Fei, Qiushi Sun, Hao Zhu, Qifeng Chen"
summary_model: "fallback-llm-error"
---
## 论文速览

这篇论文属于 **Agent** 方向。由于当前环境没有配置 `OPENAI_API_KEY` 或 `LLM_API_KEY`，本文先保存 arXiv 元数据和摘要，方便你后续人工润色或重新运行大模型摘要生成。

- **论文标题**：Knowing Where Is Not Enough: Evaluating Multimodal Evidence Acquisition in Search Agents
- **作者**：John Lau, Ziheng Tan, Chenyu Lu, Sing Wing Shu, Ben Fei, Qiushi Sun et al.
- **arXiv ID**：2612.02456v1
- **分类**：cs.AI

## 摘要原文

> Agentic search enables agents to discover relevant sources and acquire evidence to support
> reasoning, planning, and decision-making. End-to-end evaluations combine these abilities, making
> failures after source discovery difficult to diagnose. As such, we introduce InSite-Bench,
> comprising 802 tasks across 145 real-world websites. Each task specifies a starting URL and
> source boundary for studying evidence acquisition within a site. We measure task success across
> representative large language models (LLMs) and agent harnesses and inspect selected
> trajectories for acquisition failures. Our analysis shows that agents can reach the right
> resource yet fail to inspect the views or moments needed to answer the question. These findings
> point to evidence selection and observation coverage as practical targets for improving search
> agents and motivate examining acquisition behavior alongside answer quality. We will open-source
> the evaluation code soon. The benchmark dataset is available at
> https://huggingface.co/datasets/John1208/InSite-Bench.

## 阅读提示

建议重点检查论文是否提供了新的任务设定、数据集、模型结构、评测协议或 Agent 工作流设计。如果它只提出概念性框架，需要进一步阅读正文确认实验强度和可复现性。

## 对我的研究启发

由于当前文章是 fallback 摘要，还没有调用大模型进行个性化分析。建议人工阅读时重点判断它是否能迁移到遥感变化检测、变化描述、遥感 VLM 或 Agent 科研流程中，例如是否能改进双时相特征对齐、变化区域解释、跨模态指令数据构造、工具调用式误差分析或自动实验编排。

## 可实践方案

- 将论文中的核心建模思路映射到双时相遥感输入，设计一个最小可行 baseline。
- 检查是否能构造变化检测/变化描述指令数据，用于 VLM 微调或评测。
- 设计一组消融实验，比较原始方法、遥感适配版本和现有变化检测模型。
- 如果论文涉及 Agent，将其拆解为数据检索、模型推理、结果评估、错误归因等可调用工具链。

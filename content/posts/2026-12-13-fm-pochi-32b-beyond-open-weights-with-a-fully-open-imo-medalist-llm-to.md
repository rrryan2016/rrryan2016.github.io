---
title: "Agent Paper | FM-Pochi-32B: Beyond Open Weights With A Fully Open IMO-Medalist LLM to Study Emergent Math Reasoning"
date: "2026-12-13"
tags: ["Agent", "cs.AI"]
paper_title: "FM-Pochi-32B: Beyond Open Weights With A Fully Open IMO-Medalist LLM to Study Emergent Math Reasoning"
paper_url: "https://arxiv.org/abs/2612.17241v1"
pdf_url: "https://arxiv.org/pdf/2612.17241v1"
arxiv_id: "2612.17241v1"
authors: "Yi-Chia Chen, Kha Vu Chan, Manh Nguyen, Geremie Yeo, Jacob Morrison, Anna Genevaux, Philip Vonderlind, Sam Bealing, Adam Vawda, Michal Stefanik, Pontus Stenetorp, Simon Frieder"
summary_model: "fallback-llm-error"
---
## 论文速览

这篇论文属于 **Agent** 方向。由于当前环境没有配置 `OPENAI_API_KEY` 或 `LLM_API_KEY`，本文先保存 arXiv 元数据和摘要，方便你后续人工润色或重新运行大模型摘要生成。

- **论文标题**：FM-Pochi-32B: Beyond Open Weights With A Fully Open IMO-Medalist LLM to Study Emergent Math Reasoning
- **作者**：Yi-Chia Chen, Kha Vu Chan, Manh Nguyen, Geremie Yeo, Jacob Morrison, Anna Genevaux et al.
- **arXiv ID**：2612.17241v1
- **分类**：cs.AI

## 摘要原文

> We present FM-Pochi-32B, a fully open 32B-parameter model built on Olmo-3.1-32B-Think and, to
> our knowledge, the first fully open language model (releasing not only weights but also training
> data, code, and intermediate checkpoints) to achieve the equivalent of an IMO medal under expert
> human assessment. Our model exists first and foremost as a research artifact: It enables the
> community, for the first time in detail, to assess how mathematical competence emerges in a
> language model. The competition results serve primarily to show that it clears a meaningful bar
> of mathematical performance: In a complete six-problem evaluation the system scored 21 / 42
> points on the IMO26 problems, receiving full credit on Problems 1, 4, and 5, exceeding the
> Bronze threshold of 16 / 42. Higher-budget reruns reproduced full-credit solutions on Problems
> 1, 4, and 5 The same human expert verified our 28 / 42 result on IMO 2025, equivalent to a
> Silver medal. Our approach combines supervised fine-tuning, multi-agent on-policy full-
> vocabulary distillation, and a proof-search procedure that generates, verifies, refines, and
> selects candidate solutions. We completed training and publicly released the evaluated weights
> before the IMO 2026 examination began, establishing a verifiable cutoff that rules out training
> on the subsequently released competition problems and solutions. We release model weights,
> intermediate checkpoints, training data and code, selected proofs, complete reasoning traces,
> grading records, and a containerized inference harness. By fixing the weights before IMO26,
> opening every stage of the pipeline, and having an expert human grader verify our results, we
> set a standard for transparent and reproducible development and evaluation of AI mathematical
> reasoning.

## 阅读提示

建议重点检查论文是否提供了新的任务设定、数据集、模型结构、评测协议或 Agent 工作流设计。如果它只提出概念性框架，需要进一步阅读正文确认实验强度和可复现性。

## 对我的研究启发

由于当前文章是 fallback 摘要，还没有调用大模型进行个性化分析。建议人工阅读时重点判断它是否能迁移到遥感变化检测、变化描述、遥感 VLM 或 Agent 科研流程中，例如是否能改进双时相特征对齐、变化区域解释、跨模态指令数据构造、工具调用式误差分析或自动实验编排。

## 可实践方案

- 将论文中的核心建模思路映射到双时相遥感输入，设计一个最小可行 baseline。
- 检查是否能构造变化检测/变化描述指令数据，用于 VLM 微调或评测。
- 设计一组消融实验，比较原始方法、遥感适配版本和现有变化检测模型。
- 如果论文涉及 Agent，将其拆解为数据检索、模型推理、结果评估、错误归因等可调用工具链。

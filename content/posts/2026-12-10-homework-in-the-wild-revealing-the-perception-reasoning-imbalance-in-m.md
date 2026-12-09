---
title: "Agent Paper | Homework in the Wild: Revealing the Perception-Reasoning Imbalance in Multimodal Foundation Models"
date: "2026-12-10"
tags: ["Agent", "cs.CV", "cs.AI"]
paper_title: "Homework in the Wild: Revealing the Perception-Reasoning Imbalance in Multimodal Foundation Models"
paper_url: "https://arxiv.org/abs/2612.13392v1"
pdf_url: "https://arxiv.org/pdf/2612.13392v1"
arxiv_id: "2612.13392v1"
authors: "Fan Gao, Yahui Liu, Zhaoxing Zhang, Jiyang Qi, Jiahui Yang, Dongjia Zhao, Chunsheng Shi, Chao Yuan, Cheng Chen, Mu Chuan"
summary_model: "fallback-llm-error"
---
## 论文速览

这篇论文属于 **Agent** 方向。由于当前环境没有配置 `OPENAI_API_KEY` 或 `LLM_API_KEY`，本文先保存 arXiv 元数据和摘要，方便你后续人工润色或重新运行大模型摘要生成。

- **论文标题**：Homework in the Wild: Revealing the Perception-Reasoning Imbalance in Multimodal Foundation Models
- **作者**：Fan Gao, Yahui Liu, Zhaoxing Zhang, Jiyang Qi, Jiahui Yang, Dongjia Zhao et al.
- **arXiv ID**：2612.13392v1
- **分类**：cs.CV, cs.AI

## 摘要原文

> Recent multimodal large language models (MLLMs) can solve Olympiad-level reasoning problems from
> clean images yet struggle to read basic symbols and spatial relations in human-legible
> photographs. We term this mismatch between advanced reasoning and fragile visual perception the
> Perception-Reasoning Imbalance. To investigate this imbalance, we introduce Homework in the Wild
> (HIW-100), a benchmark comprising 100 homework problem groups that pair naturally captured
> student photographs with corresponding digital versions. Across 15 frontier MLLMs, accuracy
> drops by 21.0-60.0 percentage points on photographs, with a mean drop of 33.9 points. Extended
> reasoning, using token budgets up to 96K or provider-specific maximum reasoning settings, does
> not close this gap: the best observed wild-image accuracy is 69.0%, and some models regress by
> up to 13.0 points. Error analysis identifies perceptual errors in 87.8% of 288 audited clean-
> correct/wild-incorrect responses, involving glyph recognition, spatial relation binding, and
> separation of printed content from student annotations. Attention analysis, together with image
> rotation correction and handwriting removal, provides further evidence for these perceptual
> failures. Motivated by these findings, we develop a self-alignment method that trains a model on
> its own verified clean-image solutions paired with synthetically degraded views. This approach
> improves wild accuracy by 7.0-9.0 points and reduces the clean-wild gap by 23.7%-31.6%,
> alongside a 2-3-point decline in clean-image accuracy. Together, our benchmark, diagnostic
> analyses, and self-alignment method provide a systematic approach to identifying and reducing
> perceptual failures in real-world multimodal reasoning.

## 阅读提示

建议重点检查论文是否提供了新的任务设定、数据集、模型结构、评测协议或 Agent 工作流设计。如果它只提出概念性框架，需要进一步阅读正文确认实验强度和可复现性。

## 对我的研究启发

由于当前文章是 fallback 摘要，还没有调用大模型进行个性化分析。建议人工阅读时重点判断它是否能迁移到遥感变化检测、变化描述、遥感 VLM 或 Agent 科研流程中，例如是否能改进双时相特征对齐、变化区域解释、跨模态指令数据构造、工具调用式误差分析或自动实验编排。

## 可实践方案

- 将论文中的核心建模思路映射到双时相遥感输入，设计一个最小可行 baseline。
- 检查是否能构造变化检测/变化描述指令数据，用于 VLM 微调或评测。
- 设计一组消融实验，比较原始方法、遥感适配版本和现有变化检测模型。
- 如果论文涉及 Agent，将其拆解为数据检索、模型推理、结果评估、错误归因等可调用工具链。

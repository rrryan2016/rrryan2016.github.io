---
title: "Agent Paper | UnderPar: A Budget-Capped LLM Agent Harness for Lean Proof Optimization"
date: "2026-12-08"
tags: ["Agent", "cs.AI"]
paper_title: "UnderPar: A Budget-Capped LLM Agent Harness for Lean Proof Optimization"
paper_url: "https://arxiv.org/abs/2612.07926v1"
pdf_url: "https://arxiv.org/pdf/2612.07926v1"
arxiv_id: "2612.07926v1"
authors: "Xinyu Guo, Zelin Zhao, Cassie S. Mitchell, Yongxin Chen"
summary_model: "fallback-llm-error"
---
## 论文速览

这篇论文属于 **Agent** 方向。由于当前环境没有配置 `OPENAI_API_KEY` 或 `LLM_API_KEY`，本文先保存 arXiv 元数据和摘要，方便你后续人工润色或重新运行大模型摘要生成。

- **论文标题**：UnderPar: A Budget-Capped LLM Agent Harness for Lean Proof Optimization
- **作者**：Xinyu Guo, Zelin Zhao, Cassie S. Mitchell, Yongxin Chen
- **arXiv ID**：2612.07926v1
- **分类**：cs.AI

## 摘要原文

> We present UnderPar, our entry to the closed-source track of the Lean Refactor Arena. It
> shortens Lean 4 proofs and reduces their elaboration cost while preserving their statements,
> under a model budget of USD 3 per problem at OpenRouter list prices. Three agents using Claude
> Opus 5.5 propose patches. A patch must compile on every listed toolchain and improve the local
> score. The harness rests on three ideas. First, the delta conversation: within a cached
> conversation, later turns append only new information. Across two successive runs on the same 47
> problems, the run with delta conversations used 24% more input tokens per call at about 10%
> lower mean input cost. Uncached input billed at the standard rate fell from 5,793 to 175 tokens
> per call. Second, a rule-based search that calls no model: eight families of text edits, each
> kept only if Lean accepts it and the score rises, lift the mean score of 47 problems from 33.2
> to 39.8 before the first model call. Third, we use category-specialized agents across six
> corpora (Strata, PhysLib, CSLib, ArkLib, LeanPool and PutnamBench). On 18 benchmark problems,
> four recipe variants differed by at most 1.7 points in overall mean score and by up to 10.8
> points in the three-problem category means. Our final submission includes 47 proofs from the
> reported run and 13 from earlier runs. Each was generated from its original benchmark proof
> under a USD 3 model budget. Together they achieved a combined leaderboard score of 84.71%
> (length reduction 74.04%, heartbeat reduction 80.08%, zero-shot 100%). Code:
> https://github.com/Xinyu-XC/underpar.

## 阅读提示

建议重点检查论文是否提供了新的任务设定、数据集、模型结构、评测协议或 Agent 工作流设计。如果它只提出概念性框架，需要进一步阅读正文确认实验强度和可复现性。

## 对我的研究启发

由于当前文章是 fallback 摘要，还没有调用大模型进行个性化分析。建议人工阅读时重点判断它是否能迁移到遥感变化检测、变化描述、遥感 VLM 或 Agent 科研流程中，例如是否能改进双时相特征对齐、变化区域解释、跨模态指令数据构造、工具调用式误差分析或自动实验编排。

## 可实践方案

- 将论文中的核心建模思路映射到双时相遥感输入，设计一个最小可行 baseline。
- 检查是否能构造变化检测/变化描述指令数据，用于 VLM 微调或评测。
- 设计一组消融实验，比较原始方法、遥感适配版本和现有变化检测模型。
- 如果论文涉及 Agent，将其拆解为数据检索、模型推理、结果评估、错误归因等可调用工具链。

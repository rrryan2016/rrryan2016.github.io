---
title: "Agent Paper | Orchestration reliability and failure modes of tool-using LLM agents for manufacturing decision support"
date: "2026-12-02"
tags: ["Agent", "cs.AI", "cs.CL"]
paper_title: "Orchestration reliability and failure modes of tool-using LLM agents for manufacturing decision support"
paper_url: "https://arxiv.org/abs/2611.41691v1"
pdf_url: "https://arxiv.org/pdf/2611.41691v1"
arxiv_id: "2611.41691v1"
authors: "Olabode Ajenifujah, Zhiqiao Dong, Baris Erol, Hassan Ghassemi-Armaki, Alp Ozdemir, Jorge F. Arinez, Jeffrey A. Abell, Chenhui Shao"
summary_model: "fallback-llm-error"
---
## 论文速览

这篇论文属于 **Agent** 方向。由于当前环境没有配置 `OPENAI_API_KEY` 或 `LLM_API_KEY`，本文先保存 arXiv 元数据和摘要，方便你后续人工润色或重新运行大模型摘要生成。

- **论文标题**：Orchestration reliability and failure modes of tool-using LLM agents for manufacturing decision support
- **作者**：Olabode Ajenifujah, Zhiqiao Dong, Baris Erol, Hassan Ghassemi-Armaki, Alp Ozdemir, Jorge F. Arinez et al.
- **arXiv ID**：2611.41691v1
- **分类**：cs.AI, cs.CL

## 摘要原文

> Large language model (LLM) agents that call external tools are increasingly proposed for
> manufacturing decision support, yet little is known about how reliably they orchestrate an
> existing monitoring pipeline, how they fail, and what they cost. We present a process-agnostic
> evaluation harness that wraps a fixed monitoring model in a tool interface and grades answers by
> exact match against a reference computed from that model, so that failures are attributed to the
> agent's orchestration rather than to its tools, without a human or model judge. We demonstrate
> the harness on an ultrasonic metal welding pipeline that classifies tool condition (a
> maintenance decision) and surface condition (a factor in quality control) from multi-sensor
> signals, benchmarking six API-hosted LLM agents from two vendors in July 2026 on batch-level
> tasks such as selecting the most worn cycle and finding the first non-nominal cycle. Correctness
> on the six tasks ranged from 39% to 100% across models. In a trace-level audit of 72 attempts,
> all 15 failures arose in orchestration, through incomplete cohort coverage, answers naming the
> first listed cycle after all cycles were loaded at once, or fabricated arguments to a zero-
> argument tool followed by an answer despite the resulting errors, and several recurred across
> replicates. The model-group pattern was stable across a 27-prompt sensitivity sweep, and
> enabling extended thinking produced no accuracy gain on already-saturated tasks. Per-task cost
> spanned roughly 16x across models, with input tokens dominating because each turn resends the
> growing tool-result history. Evaluating manufacturing decision agents requires trace-level
> auditing of orchestration behavior, not only end-task accuracy. The harness, tasks, and trace
> logs are publicly released, and the approach extends to any manufacturing process with a fixed
> monitoring model and a computable decision rule.

## 阅读提示

建议重点检查论文是否提供了新的任务设定、数据集、模型结构、评测协议或 Agent 工作流设计。如果它只提出概念性框架，需要进一步阅读正文确认实验强度和可复现性。

## 对我的研究启发

由于当前文章是 fallback 摘要，还没有调用大模型进行个性化分析。建议人工阅读时重点判断它是否能迁移到遥感变化检测、变化描述、遥感 VLM 或 Agent 科研流程中，例如是否能改进双时相特征对齐、变化区域解释、跨模态指令数据构造、工具调用式误差分析或自动实验编排。

## 可实践方案

- 将论文中的核心建模思路映射到双时相遥感输入，设计一个最小可行 baseline。
- 检查是否能构造变化检测/变化描述指令数据，用于 VLM 微调或评测。
- 设计一组消融实验，比较原始方法、遥感适配版本和现有变化检测模型。
- 如果论文涉及 Agent，将其拆解为数据检索、模型推理、结果评估、错误归因等可调用工具链。

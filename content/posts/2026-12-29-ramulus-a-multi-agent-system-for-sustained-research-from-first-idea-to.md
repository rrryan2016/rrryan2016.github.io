---
title: "Agent Paper | Ramulus: A Multi-Agent System for Sustained Research, from First Idea to Closure"
date: "2026-12-29"
tags: ["Agent", "cs.AI"]
paper_title: "Ramulus: A Multi-Agent System for Sustained Research, from First Idea to Closure"
paper_url: "https://arxiv.org/abs/2612.41435v1"
pdf_url: "https://arxiv.org/pdf/2612.41435v1"
arxiv_id: "2612.41435v1"
authors: "Guanlin Mo, Kangke Cheng, Hu Ding"
summary_model: "fallback-llm-error"
---
## 论文速览

这篇论文属于 **Agent** 方向。由于当前环境没有配置 `OPENAI_API_KEY` 或 `LLM_API_KEY`，本文先保存 arXiv 元数据和摘要，方便你后续人工润色或重新运行大模型摘要生成。

- **论文标题**：Ramulus: A Multi-Agent System for Sustained Research, from First Idea to Closure
- **作者**：Guanlin Mo, Kangke Cheng, Hu Ding
- **arXiv ID**：2612.41435v1
- **分类**：cs.AI

## 摘要原文

> Hard research problems are solved over the long term. A question is posed, partial results
> accumulate over years, and the line of research ends only when the question is closed. Agents
> built on large language models can now prove research-level theorems, but one agent covers only
> a short part of such a line: its judgment degrades over a long session, and its work ends with
> the session. Here we present Ramulus, a multi-agent system for sustained research. Ramulus keeps
> each line of research in a tree of claims that an ordinary program maintains, so the research
> continues from one agent to the next and from one campaign to the next. Ramulus determined the
> worst-case stretch factor of planar Delaunay triangulations, a problem that had been open for
> nearly four decades. The best known bounds were 1.5932 from below and 1.5949 from above. Ramulus
> proved in two different ways that the value is exactly 1.5934986... The first proof took two
> campaigns: one found a candidate for the exact value, together with constructions that approach
> it from below, and the next started from its claims and proved the value. The second proof works
> directly on the triangulations, without the chains of disks through which the best bounds had
> been proved since 2011. We have checked both proofs, and their numerical steps are verified with
> interval arithmetic. Ramulus also starts lines of research. From one paragraph that describes a
> topic, it poses research questions and assesses the impact, novelty and feasibility of each
> question after a first attempt to answer it. A campaign on one of these questions produced a
> complete study that certifies, query by query, what a dense retrieval index cannot retrieve.
> Together, these results span every stage of a line of research, from the first idea to closure.

## 阅读提示

建议重点检查论文是否提供了新的任务设定、数据集、模型结构、评测协议或 Agent 工作流设计。如果它只提出概念性框架，需要进一步阅读正文确认实验强度和可复现性。

## 对我的研究启发

由于当前文章是 fallback 摘要，还没有调用大模型进行个性化分析。建议人工阅读时重点判断它是否能迁移到遥感变化检测、变化描述、遥感 VLM 或 Agent 科研流程中，例如是否能改进双时相特征对齐、变化区域解释、跨模态指令数据构造、工具调用式误差分析或自动实验编排。

## 可实践方案

- 将论文中的核心建模思路映射到双时相遥感输入，设计一个最小可行 baseline。
- 检查是否能构造变化检测/变化描述指令数据，用于 VLM 微调或评测。
- 设计一组消融实验，比较原始方法、遥感适配版本和现有变化检测模型。
- 如果论文涉及 Agent，将其拆解为数据检索、模型推理、结果评估、错误归因等可调用工具链。

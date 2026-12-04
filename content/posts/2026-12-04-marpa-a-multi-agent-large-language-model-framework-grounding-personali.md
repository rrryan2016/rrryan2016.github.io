---
title: "Agent Paper | MARPA: A Multi-Agent Large Language Model Framework Grounding Personalised Physical Activity Recommendations in Temporal Wearable Data"
date: "2026-12-04"
tags: ["Agent", "cs.AI", "cs.HC", "cs.MA"]
paper_title: "MARPA: A Multi-Agent Large Language Model Framework Grounding Personalised Physical Activity Recommendations in Temporal Wearable Data"
paper_url: "https://arxiv.org/abs/2612.04820v1"
pdf_url: "https://arxiv.org/pdf/2612.04820v1"
arxiv_id: "2612.04820v1"
authors: "Xiaotong Yu, Joshua Y. Kim, HaeJin Lee, Xumou Zhang, Corinne Caillaud, Kalina Yacef"
summary_model: "fallback-llm-error"
---
## 论文速览

这篇论文属于 **Agent** 方向。由于当前环境没有配置 `OPENAI_API_KEY` 或 `LLM_API_KEY`，本文先保存 arXiv 元数据和摘要，方便你后续人工润色或重新运行大模型摘要生成。

- **论文标题**：MARPA: A Multi-Agent Large Language Model Framework Grounding Personalised Physical Activity Recommendations in Temporal Wearable Data
- **作者**：Xiaotong Yu, Joshua Y. Kim, HaeJin Lee, Xumou Zhang, Corinne Caillaud, Kalina Yacef
- **arXiv ID**：2612.04820v1
- **分类**：cs.AI, cs.HC, cs.MA

## 摘要原文

> Wearable devices provide rich temporal data on Physical Activity (PA), yet translating this into
> actionable recommendations of healthier behaviours remains a challenging problem. Most existing
> approaches rely on aggregated metrics (e.g. daily step counts) that fail to identify opportunity
> windows within a user's daily routine. Furthermore, current approaches rarely integrate dietary
> intake, user context and practical constraints into the analysis. We present MARPA, a multi-
> agent Large Language Model (LLM) framework that combines temporal PA analysis, dietary intake
> and user context to generate personalised PA reports containing both descriptive analyses and
> actionable recommendations. By employing specialised agents, including an eXplainable AI
> (XAI)-driven temporal agent to interpret time-series patterns, MARPA transforms high-dimensional
> wearable and lifestyle data into recommendations grounded in the user's specific context. We
> evaluated MARPA with 20 PA experts across five agent configurations. Our results show that
> adding temporal PA analysis increased report quality by 11.3% over an aggregated metric baseline
> (Holm-adjusted p = .047), while the full multi-agent integration of temporal, dietary and
> context agents increased quality by 34.7% (Holm-adjusted p $<$ .001). These findings demonstrate
> the potential of multi-agent LLM frameworks to convert temporal data on PA, diet and user
> context into personalised recommendations for healthier PA behaviours.

## 阅读提示

建议重点检查论文是否提供了新的任务设定、数据集、模型结构、评测协议或 Agent 工作流设计。如果它只提出概念性框架，需要进一步阅读正文确认实验强度和可复现性。

## 对我的研究启发

由于当前文章是 fallback 摘要，还没有调用大模型进行个性化分析。建议人工阅读时重点判断它是否能迁移到遥感变化检测、变化描述、遥感 VLM 或 Agent 科研流程中，例如是否能改进双时相特征对齐、变化区域解释、跨模态指令数据构造、工具调用式误差分析或自动实验编排。

## 可实践方案

- 将论文中的核心建模思路映射到双时相遥感输入，设计一个最小可行 baseline。
- 检查是否能构造变化检测/变化描述指令数据，用于 VLM 微调或评测。
- 设计一组消融实验，比较原始方法、遥感适配版本和现有变化检测模型。
- 如果论文涉及 Agent，将其拆解为数据检索、模型推理、结果评估、错误归因等可调用工具链。

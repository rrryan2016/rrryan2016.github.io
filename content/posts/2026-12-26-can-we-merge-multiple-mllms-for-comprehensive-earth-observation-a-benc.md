---
title: "Remote Sensing Paper | Can We Merge Multiple MLLMs for Comprehensive Earth Observation? A Benchmark of Model Merging in Remote Sensing"
date: "2026-12-26"
tags: ["Remote Sensing", "cs.CV"]
paper_title: "Can We Merge Multiple MLLMs for Comprehensive Earth Observation? A Benchmark of Model Merging in Remote Sensing"
paper_url: "https://arxiv.org/abs/2612.36568v1"
pdf_url: "https://arxiv.org/pdf/2612.36568v1"
arxiv_id: "2612.36568v1"
authors: "Qingyu Li, Lichao Mou"
summary_model: "fallback-llm-error"
---
## 论文速览

这篇论文属于 **Remote Sensing** 方向。由于当前环境没有配置 `OPENAI_API_KEY` 或 `LLM_API_KEY`，本文先保存 arXiv 元数据和摘要，方便你后续人工润色或重新运行大模型摘要生成。

- **论文标题**：Can We Merge Multiple MLLMs for Comprehensive Earth Observation? A Benchmark of Model Merging in Remote Sensing
- **作者**：Qingyu Li, Lichao Mou
- **arXiv ID**：2612.36568v1
- **分类**：cs.CV

## 摘要原文

> Recent multimodal large language models (MLLMs) have achieved remarkable progress in the general
> domain, motivating their adaptation to Earth observation (EO). However, real-world EO missions
> often require comprehensive capabilities across diverse tasks. Retraining a unified EO MLLM is
> computationally expensive and difficult to scale, while maintaining multiple specialized models
> increases storage, memory, maintenance, and deployment costs. In this context, model merging
> offers a promising alternative by integrating multiple specialized models into a single model
> without retraining from scratch. Despite rapid progress in natural language processing and
> computer vision, the effectiveness of model merging for EO MLLMs remains largely unexplored. In
> this work, we present the first systematic study of model merging for EO MLLMs in the parameter-
> efficient setting. We construct a new benchmark consisting of 12 EO image-language understanding
> datasets organized into two groups: a Resolution Set (EO-Res) covering six spatial resolutions
> from 30 m to 0.01 m, and a Modality Set (EO-Mod) covering six data modalities, including optical
> imagery, synthetic aperture radar (SAR) imagery, infrared imagery, OpenStreetMap maps,
> normalized digital surface model (nDSM), and street-view imagery. For each base MLLM, we
> independently fine-tune 12 LoRA adapters and conduct a systematic evaluation of representative
> merging techniques across three spaces: Full, KnOTS, and Core. Across different backbones, our
> findings indicate that while EO model merging is achievable, it proves substantially more
> challenging than its general-domain counterpart. Overall, this work provides the first benchmark
> and empirical study of model merging for EO MLLMs, offering practical insights into when and how
> unified EO model deployment through merging can succeed.

## 阅读提示

建议重点检查论文是否提供了新的任务设定、数据集、模型结构、评测协议或 Agent 工作流设计。如果它只提出概念性框架，需要进一步阅读正文确认实验强度和可复现性。

## 对我的研究启发

由于当前文章是 fallback 摘要，还没有调用大模型进行个性化分析。建议人工阅读时重点判断它是否能迁移到遥感变化检测、变化描述、遥感 VLM 或 Agent 科研流程中，例如是否能改进双时相特征对齐、变化区域解释、跨模态指令数据构造、工具调用式误差分析或自动实验编排。

## 可实践方案

- 将论文中的核心建模思路映射到双时相遥感输入，设计一个最小可行 baseline。
- 检查是否能构造变化检测/变化描述指令数据，用于 VLM 微调或评测。
- 设计一组消融实验，比较原始方法、遥感适配版本和现有变化检测模型。
- 如果论文涉及 Agent，将其拆解为数据检索、模型推理、结果评估、错误归因等可调用工具链。

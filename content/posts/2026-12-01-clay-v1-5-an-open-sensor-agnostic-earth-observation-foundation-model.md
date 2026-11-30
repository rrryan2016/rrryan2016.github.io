---
title: "Remote Sensing Paper | Clay v1.5: An Open Sensor-Agnostic Earth Observation Foundation Model"
date: "2026-12-01"
tags: ["Remote Sensing", "cs.CV", "cs.LG"]
paper_title: "Clay v1.5: An Open Sensor-Agnostic Earth Observation Foundation Model"
paper_url: "https://arxiv.org/abs/2611.35966v1"
pdf_url: "https://arxiv.org/pdf/2611.35966v1"
arxiv_id: "2611.35966v1"
authors: "Bruno Sánchez-Andrade Nuño, Soumya Ranjan Mohanty, Daniel Wiesmann, Mason Grimshaw, Dan Hammer, Samuel Barrett, Konstantin Klemmer, Avery Cohn, Laura Chen"
summary_model: "fallback-llm-error"
---
## 论文速览

这篇论文属于 **Remote Sensing** 方向。由于当前环境没有配置 `OPENAI_API_KEY` 或 `LLM_API_KEY`，本文先保存 arXiv 元数据和摘要，方便你后续人工润色或重新运行大模型摘要生成。

- **论文标题**：Clay v1.5: An Open Sensor-Agnostic Earth Observation Foundation Model
- **作者**：Bruno Sánchez-Andrade Nuño, Soumya Ranjan Mohanty, Daniel Wiesmann, Mason Grimshaw, Dan Hammer, Samuel Barrett et al.
- **arXiv ID**：2611.35966v1
- **分类**：cs.CV, cs.LG

## 摘要原文

> Earth observation imagery serves environmental, climate, and humanitarian work at global scale,
> but turning it into actionable insights often takes specialist pipelines and large amounts of
> compute. Foundation models aim to provide one reusable backbone generalizing across tasks. Clay
> v1.5 is an open (Apache-2.0), 311M-parameter ViT-L/8 masked autoencoder for Earth observation.
> It is conditioned on band wavelengths and ground sample distance (GSD), so one frozen checkpoint
> embeds optical and SAR band combinations across resolutions. It was pretrained on 72.1M 256x256
> pixel chips from seven public collections (LINZ, NAIP, Sentinel-1/2, Landsat 8/9 L1 and L2, and
> MODIS). The Clay project released it in November 2024 without a technical report until this one.
> We document the released model and its two-stage training. We evaluate the model on 43
> benchmarks (0.1-300 m GSD, 2-21 bands). We take classification scores from an independent
> leaderboard, run Clay v1.5's segmentation through the same harness, and run the tasks the
> leaderboard does not cover ourselves. General RGB backbones lead on RGB scenes. Multi-temporal
> Sentinel models lead on seasonal crop, land-cover, and tree-genus tasks, where Clay is weakest.
> Clay's median score on the leaderboard's 15 classification datasets is 98% of the best model,
> and its median over all 43 benchmarks is 94%. With a frozen linear probe, it leads two 0.1-1 m
> segmentation tasks, where models with multi-scale decoders score higher. We close with four
> lessons from two years of use, on decoders, readout and cross-sensor alignment, dimensionality
> reduction, and probe choice.

## 阅读提示

建议重点检查论文是否提供了新的任务设定、数据集、模型结构、评测协议或 Agent 工作流设计。如果它只提出概念性框架，需要进一步阅读正文确认实验强度和可复现性。

## 对我的研究启发

由于当前文章是 fallback 摘要，还没有调用大模型进行个性化分析。建议人工阅读时重点判断它是否能迁移到遥感变化检测、变化描述、遥感 VLM 或 Agent 科研流程中，例如是否能改进双时相特征对齐、变化区域解释、跨模态指令数据构造、工具调用式误差分析或自动实验编排。

## 可实践方案

- 将论文中的核心建模思路映射到双时相遥感输入，设计一个最小可行 baseline。
- 检查是否能构造变化检测/变化描述指令数据，用于 VLM 微调或评测。
- 设计一组消融实验，比较原始方法、遥感适配版本和现有变化检测模型。
- 如果论文涉及 Agent，将其拆解为数据检索、模型推理、结果评估、错误归因等可调用工具链。

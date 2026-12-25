---
title: "Agent Paper | CADFlow: Evaluating Multimodal Agents on Productivity Tasks via Professional CAD Workflows"
date: "2026-12-25"
tags: ["Agent", "cs.CL", "cs.AI", "cs.CV"]
paper_title: "CADFlow: Evaluating Multimodal Agents on Productivity Tasks via Professional CAD Workflows"
paper_url: "https://arxiv.org/abs/2612.41332v1"
pdf_url: "https://arxiv.org/pdf/2612.41332v1"
arxiv_id: "2612.41332v1"
authors: "Yuchi Wang, Xinyu Fang, Rongyao Fang, Tiancheng Gu, Weihao Yu, Xilin Wei, Yizhou Wang, Dayiheng Liu, Hongsheng Li, Shuai Bai"
summary_model: "fallback-llm-error"
---
## 论文速览

这篇论文属于 **Agent** 方向。由于当前环境没有配置 `OPENAI_API_KEY` 或 `LLM_API_KEY`，本文先保存 arXiv 元数据和摘要，方便你后续人工润色或重新运行大模型摘要生成。

- **论文标题**：CADFlow: Evaluating Multimodal Agents on Productivity Tasks via Professional CAD Workflows
- **作者**：Yuchi Wang, Xinyu Fang, Rongyao Fang, Tiancheng Gu, Weihao Yu, Xilin Wei et al.
- **arXiv ID**：2612.41332v1
- **分类**：cs.CL, cs.AI, cs.CV

## 摘要原文

> Multimodal large language models are increasingly deployed as agents for professional work,
> making it essential to evaluate whether advances in their capabilities translate into reliable
> completion of workflows traditionally carried out by human experts. We study this question
> through computer-aided design (CAD), a representative productivity domain that demands visual-
> spatial reasoning and long-horizon tool use while providing explicit constraints for reliable
> evaluation. However, existing CAD benchmarks largely focus on simple parts and isolated
> operations, leaving complete professional workflows underexplored. We therefore introduce
> CADFlow, a benchmark of 130 professional CAD assignments spanning five domains, from mechanical
> design and architecture to circuit and PCB design. Each assignment pairs a detailed engineering
> brief with heterogeneous materials, such as drawings, specifications, and existing native CAD
> projects, requiring agents to coordinate interdependent operations in native CAD environments to
> deliver a coherent design. To evaluate these open-ended deliverables, we combine programmatic
> checks of explicit constraints with independent agent inspection, scoring functional
> correctness, engineering quality, and visual quality separately. Experiments across twelve
> frontier (M)LLMs show that even the strongest agent reaches only 71.93 out of 100, and most
> score below 50. While current models can often construct plausible basic geometry, they struggle
> to maintain coherence across long-horizon workflows and satisfy professional assembly and
> manufacturing requirements.

## 阅读提示

建议重点检查论文是否提供了新的任务设定、数据集、模型结构、评测协议或 Agent 工作流设计。如果它只提出概念性框架，需要进一步阅读正文确认实验强度和可复现性。

## 对我的研究启发

由于当前文章是 fallback 摘要，还没有调用大模型进行个性化分析。建议人工阅读时重点判断它是否能迁移到遥感变化检测、变化描述、遥感 VLM 或 Agent 科研流程中，例如是否能改进双时相特征对齐、变化区域解释、跨模态指令数据构造、工具调用式误差分析或自动实验编排。

## 可实践方案

- 将论文中的核心建模思路映射到双时相遥感输入，设计一个最小可行 baseline。
- 检查是否能构造变化检测/变化描述指令数据，用于 VLM 微调或评测。
- 设计一组消融实验，比较原始方法、遥感适配版本和现有变化检测模型。
- 如果论文涉及 Agent，将其拆解为数据检索、模型推理、结果评估、错误归因等可调用工具链。

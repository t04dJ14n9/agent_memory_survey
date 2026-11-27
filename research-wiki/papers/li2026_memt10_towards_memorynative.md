---
type: paper
node_id: paper:li2026_memt10_towards_memorynative
title: "MemT-1.0: Towards Memory-Native Evolution"
authors: ["Zhiyu Li", "Zeyu Zhang", "Linyun Liu", "Yiwei Bu", "Chenyang Xi", "Xichong Zhang", "Yi Yu", "Yu Yu", "Zhichen Liu", "Yuxiao Yi", "Chunyu Li", "Haoran Liu", "Zhenkai Ding", "Le Zhou", "Juncheng Zhang", "Boyu Chen", "Zehao Lin", "Guorui Li", "Renyu Fu", "Ji Li", "Youyang Xia", "Jiajun Shen", "Harvey Li", "Jinsong Zhou", "Helan Hu", "Tong Shen", "Tianxiao Xu", "Chenye Han", "Weijie Li", "Zhongquan Zhou", "Hongming Xu", "Yuekeng Li", "Erenkai Zhu", "Peng Yu", "Wenhao Li", "Jingyi Kang", "Xixuan Hao", "Xuzhou Zhu", "Can Chen", "Jiawei Liu", "Chen Jiang", "Tao Jiang", "Fangwei Xiang", "Zepeng Yao", "Kai Chen", "Guang Yang", "Mingfei Lu", "Chunhui Li", "Zhengxuan Jiang", "Bo Tang", "Shiyu Zhan", "Yihang Sun", "Jie Chu", "Wenjun Xiong", "Zhenxiang Hua", "Chen Lin", "Detong Su", "Dongyu Deng", "Qiuping Ding", "Guofeng Ding", "Si Chen", "Guohua Wen", "Xu Chen", "Zhi-Qin John Xu", "Ying-Cong Chen", "Ningyu Zhang", "Haofen Wang", "Muning Wen", "Haotian Chen", "Wentao Zhang", "Xuanhe Zhou", "Rita Zhang", "Junchi Yan", "Feiyu Xiong"]
year: 2026
venue: "arXiv"
external_ids:
  arxiv: "2610.26825"
  doi: null
  s2: null
tags: ["agent-memory", "intrinsic-memory", "kv-storage", "seed:native_memory"]
added: 2026-11-27T16:05:07Z
---

# MemT-1.0: Towards Memory-Native Evolution

## One-line thesis
MemT-1.0 builds memory-native foundation models using Gated DeltaNet-2 token-level updates and Mixture-of-Storage, achieving 1.86x faster inference and 66x lower persistent storage than full KV caching at 128K context.

## Problem / Gap
_TODO._

## Method
_TODO._

## Key Results
_TODO._

## Assumptions
_TODO._

## Limitations / Failure Modes
_TODO._

## Reusable Ingredients
_TODO._

## Open Questions
_TODO._

## Claims
_TODO._

## Connections
_Edges are recorded in `graph/edges.jsonl`; summarize here for human readers._

## Relevance to This Project
_TODO._

## Abstract (original)

> Memory-native evolution requires making memory an intrinsic capability of foundation models, enabling them to continuously accumulate and utilize information. To this end, we introduce MemT-1.0, a new architecture of memory foundation models that internalize memory as part of model computation. Building on Metis, MemT-1.0 employs Gated DeltaNet-2 with a stable token-level memory update mechanism within each turn. We further introduce Mixture-of-Storage to scale native memory capacity. Following a deliberate backbone preparation, we develop a two-stage training pipeline consisting of continued pre-training and post-training, supported by 34B tokens of training data and efficient training and inference infrastructure. We release a model family comprising MemT-1.0-Nano, MemT-1.0-Flash, and MemT-1.0-Pro, and conduct a comprehensive evaluation of memory and general capabilities. The results show that they outperform the parametric memory baselines on average and remain competitive with retrieval-augmented methods, while largely preserving general capabilities. At a history length of 128K tokens, MemT-1.0-Nano achieves approximately $1.86\times$ end-to-end inference speedup and a $66\times$ reduction in persistent storage relative to full context KV cache. By internalizing retrieved procedural experience, MemT-1.0 improves task success on agentic tasks, providing a practical step toward memory-native evolution.


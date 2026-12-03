---
layout: default
title: "11月25日，3篇"
nav_exclude: true
lang: zh
lang_link: /2026/november/2026-11-25-daily-harvest
date: 2026-11-25
categories: [daily-zh, 2026, november]
tags: [hydrology, paper-harvest, research]
paper_count: 3
highlight: "AI驱动的大陆尺度洪水演算（River-GFNO）在密西西比河流域实现了25–155倍加速，纳什-萨特克利夫效率系数仍保持0.995（GRL）。"
---

# 论文采集报告
{: .no_toc }

**采集日期**: 2026年11月25日
{: .text-grey-dk-000 }

从 **126** 篇论文中筛选出 **3** 篇顶级期刊论文
{: .fs-5 .fw-300 }

## 今日亮点

图傅里叶神经算子（River-GFNO）在密西西比河流域的应用实现了比经典Muskingum–Cunge演算快25–155倍的速度，同时保持近乎完美的NSE，为大陆尺度实时洪水预报打开了大门。另一项针对Wax Lake三角洲的研究揭示，浅水三角洲环境中的非线性水动力相互作用可使水位变化超过水深，对风暴潮和复合洪涝预测具有直接影响。全球范围内的火后土壤退化荟萃分析显示，径流和输沙量在3–4年内恢复，但深层土壤功能的恢复则慢得多。

---

## 目录
{: .no_toc .text-delta }

1. TOC
{:toc}

---

## 顶级期刊论文

### Continental‐Scale Dynamic Flood Routing via Graph Fourier Neural Operator

**作者**: Chaopeng Shen, Wencong Yang, Haoyu Ji

**期刊**: *Geophysical Research Letters* · **DOI**: [10.1029/2026gl124623](https://doi.org/10.1029/2026gl124623)

**匹配主题**: river, flood
{: .label .label-green }

> 对大型河网（即"图"）进行准确及时的洪水预报需要快速演算。Muskingum–Cunge（MC）演算能捕捉非线性洪水动态，但其顺序时间步进会成为近实时预警和混合训练的瓶颈。线性时不变（LTI）谱方法速度快，但会遗漏流量相关的波速效应。本文提出River‐GFNO——一种图结构、时空解耦的代理模型，将MC近似为线性区间的学习混合，各区间并行谱求解。一个时序卷积神经网络根据演算流量混合不同区间，在严格质量守恒的同时捕捉非线性洪水传播。应用于密西西比河流域，River‐GFNO总体出口中位NSE = 0.995，对中大型子图将NRMSE降低45%–81%，运行速度比可微MC快25–155倍。适当的主干–支流分解对于跨网络的准确级联推断至关重要，包括LTI失效的干旱地区。该方案支持大陆尺度的河网知识学习。

---

### Multidimensional Soil Degradation and Contrasting Functional Recovery After Fire

**作者**: Liangang Xiao, Yudi Wang, Rongqin Zhao, Zhixiang Xie, Zengtao You

**期刊**: *Geophysical Research Letters* · **DOI**: [10.1029/2026gl125474](https://doi.org/10.1029/2026gl125474)

**匹配主题**: runoff
{: .label .label-green }

> 全球野火正在加剧，但火后侵蚀、土壤退化和缓解措施通常被孤立研究，限制了对火驱动土壤退化与恢复的综合理解。本文综合9,390条来自366项研究的观测数据，定量评估火对水文、结构、化学和生物土壤性质的诱导变化，并评估火后缓解措施的有效性。火引发土壤结构、养分和微生物性质的协同退化，同时使输沙量相对于径流不成比例地增加。径流和输沙在3–4年内恢复，而许多土壤功能性质的恢复更慢且更不稳定，结构和养分指标的恢复程度高于微生物和生化功能。本综合揭示了土壤退化与恢复的协同但异步模式。侵蚀控制相对快速与土壤功能响应更有限之间的对比，突显了在强化火灾制度下火后生态系统韧性的根本制约。

---

### Hydrodynamic Nonlinear Interactions in River‐Dominated Deltas: Wax Lake Delta (Louisiana, USA)

**作者**: Sajjad Feizabadi, Sarah M. Brannum, Chunyan Li, Matthew Hiatt, Madoche Jean Louis

**期刊**: *Geophysical Research Letters* · **DOI**: [10.1029/2026gl126237](https://doi.org/10.1029/2026gl126237)

**匹配主题**: river, flood, coastal
{: .label .label-green }

> 理解非线性相互作用对于预测风暴潮、复合洪涝和海岸管理至关重要。尽管单一驱动机制已被充分研究，但浅水三角洲环境中非线性相互作用的定量评估仍基本未被探索。本文通过数值实验定量分析了Wax Lake Delta（路易斯安那，美国）这一河控三角洲中影响水位与潮差、流速以及动量平衡的非线性相互作用。浅水三角洲中的非线性相互作用可使水位变化超过水深，导致在线性强迫下本将保持干燥的洪泛平原被淹没；峰值流速被放大；并在地貌单元间产生分异效应——在陆上亚区潮差和流速幅值被增强至两倍以上，而在更深的河道和洪泛平原中则被抑制。动量分析揭示在压力梯度、摩擦和平流加速度中存在最强的非线性变化。研究结果强调了非线性对三角洲过程的塑造作用，并对地貌学和生态系统功能具有重要意义。

---

## AI 与科研

### AI 如何改变科研

- **[A new scaling law for biological foundation models](https://www.nature.com/articles/s42256-026-01351-4)** (Nature Machine Intelligence, 2026-11-25) — 经验性缩放定律揭示了在生物学领域训练高性能领域专用基础模型所需的数据量和计算量。同样的框架应为地球科学界在EarthPT、Prithvi等地球科学基础模型上的投资规模提供参考——在大规模训练运行之前预测性能增益现在已经可行。

## 统计信息

| 指标 | 数量 |
|:-----|-----:|
| 检索期刊数 | 11 |
| 获取论文总数 | 126 |
| 通过确定性筛选 | 12 |
| LLM相关性筛选后 | 3 |
| 已拒绝（不相关） | 9 |
| AI与科研条目 | 1 |

### 各期刊论文数

| 期刊 | 篇数 |
|:-----|-----:|
| Geophysical Research Letters | 3 |

## 筛选标准

**主题关键词**: hydrology, hydrologic model, river, runoff, streamflow, reservoir, water management, flood, drought, seasonal, land surface model, climate change, hydropower, surface water, irrigation, earth system model, estuary, coastal, freshwater discharge, river plume, ocean biogeochemistry, marine heatwave, paleohydrology, paleoclimate, Quaternary, Holocene, Pleistocene, fluvial geomorphology, river terrace, loess, drainage network, river capture, landscape evolution, luminescence dating

**研究领域**: engineering, environmental science, computer science, geology, geography

---
layout: default
title: "第51周（12月14日 - 12月21日），13篇"
nav_order: 35
nav_exclude: true
lang: zh
lang_link: /2026/december/2026-12-28-weekly-review
date: 2026-12-28
categories: [weekly-zh, 2026, december]
tags: [hydrology, literature-review, research]
paper_count: 13
highlight: "基础模型、图汇流和守恒神经网络把物理结构引入学习型水文模型，而多GPU网格降雨模拟则质疑是否仍需要耦合的洪水模型链。"
---

# 每周文献综述
{: .no_toc }

**第51周** · 2026年12月14日–12月21日
{: .text-grey-dk-000 }

共找到 **13** 篇相关论文，涵盖 **4** 个主题
{: .fs-5 .fw-300 }

## 执行摘要

机器学习水文学正走向具有物理结构的模型，本周报道了水文基础模型、基于图的河流汇流和质量守恒洪水网络。洪水与干旱研究强调相互作用：复合洪水、干旱—洪水转换以及水分滞留措施带来的洪水权衡。在管理方面，一篇评论认为水库调度研究已偏离实践，而一项新的全球归因研究发现温室气体和气溶胶正在加剧土壤水分季节性。下文摘要为节译，仅保留开头若干句。

---

## 目录
{: .no_toc .text-delta }

1. TOC
{:toc}

---

## 人工智能与数据驱动水文建模

四项研究将机器学习从纯预测推向具有物理结构的建模。对比式陆—气预训练方法面向可推广到无资料流域的水文基础模型；RiverGraphNet将河网拓扑和Noah-MP物理径流嵌入图注意力汇流模型，把学习得到的汇流与陆面模式输出联系起来；守恒图神经网络在自回归洪水预测中强制满足质量守恒；Autoformer–xLSTM混合模型则面向多预见期径流预报。共同主线是把物理结构（守恒、网络拓扑、陆气耦合）融入学习模型。

### Toward a Hydrological Foundation Model Through Contrastive Land‐Atmosphere Pretraining

**作者**: Ruochen Sun, Baoxiang Pan, Qingyun Duan, Sencan Sun

**期刊**: *Water Resources Research* · **DOI**: [10.1029/2026wr043598](https://doi.org/10.1029/2026wr043598) · **引用**: 0

**匹配主题**: hydrology, hydrologic model, land surface model
{: .label .label-green }

> 准确预测水文过程仍是长期难题，难点在于模型难以推广到多样的无资料流域。传统区域化方法可能无法刻画静态陆面属性与动态气象强迫之间共同决定水文响应的复杂协同作用。基础模型通过从大规模异质数据中学习可复用的表征，为应对这一挑战提供了有前景的范式。

---

### RiverGraphNet: Physically informed graph-based routing of gridded runoff through directed river networks

**作者**: Mohammad Ali Farmani, Andrew Bennett, Sadaf Moghisi, Hoshin Gupta, Muhammad Jawad, Ali Behrangi et al.

**期刊**: *Hydrology and earth system sciences* · **DOI**: [10.5194/hess-30-7985-2026](https://doi.org/10.5194/hess-30-7985-2026) · **引用**: 0

**匹配主题**: runoff, streamflow
{: .label .label-green }

> 河流汇流连接径流生成与下游流量，但预测表现同时取决于径流输入精度、汇流参数化以及流域过程的表示。本文提出RiverGraphNet，这是一个融合物理信息、感知拓扑的基于图的汇流框架，用于将物理模型生成的网格径流沿有向河网汇流。该框架以外部生成的Noah-MP径流为输入，输入到在NextGen水文骨架（hydrofabric）上单独训练的基于图的流量模型，研究区为美国亚利桑那州的Salt–Verde流域。

---

### Conservative Graph Neural Network for Spatiotemporal Flood Prediction

**作者**: Chaoxu Kang, Ziqi Liu, Dejun Zhu, Chen Yang, Danxun Li

**期刊**: *Water Resources Research* · **DOI**: [10.1029/2026wr044546](https://doi.org/10.1029/2026wr044546) · **引用**: 0

**匹配主题**: flood
{: .label .label-green }

> 本研究提出用于时空洪水预测的守恒图神经网络（C‐GNN）。基于架构守恒的现有理论基础，C‐GNN将局地通量交换、保序编码和静水重构与针对给定入流过程线的非局地边界入流分配机制相结合。该模型只需单帧输入即可自回归生成预测，无需多个历史状态进行初始化。

---

### MSA‐Autoformer‐xLSTM: A deep learning framework for river runoff forecasting with adaptive decomposition and extended memory

**作者**: Yafeng Yang, Wenbao Zhang, Guohua He, Yiyang Li, Haoran Zhang

**期刊**: *River* · **DOI**: [10.1002/rvr2.70079](https://doi.org/10.1002/rvr2.70079) · **引用**: 0

**匹配主题**: hydrology, runoff
{: .label .label-green }

> 准确的河流径流预报对洪水管理、水资源配置、基础设施规划和生态保护至关重要。本研究提出MSA‐Autoformer‐xLSTM框架，用于多变量、多预见期的日径流预报。该框架以前60天的径流（Q）、降水（P）、气温（T）和水位（H）作为多变量输入，直接预报未来1–7天的径流。设计了双分支结构，分别刻画径流自身动态和观测的水文气象变量。

---

## 洪水、干旱及其转换

本周的洪水与干旱研究强调相互作用而非孤立灾害。对2021年阿尔河洪水的多GPU网格降雨浅水模拟质疑是否仍需要水文—水动力耦合链；基于流匹配的参数估计框架考察模型再现干旱—洪水转换的能力；自然水分滞留措施被证明存在洪水风险权衡；评级曲面则把复合洪水模拟集合浓缩为可用的水深等值线。

### Do we still need a hydrological model for catchment-scale flash-flood simulation? A rain-on-grid answer for the 2021 Ahr flood event

**作者**: Shahin Khosh Bin Ghomash, Daniel Caviedes‐Voullième

**期刊**: *Natural hazards and earth system sciences* · **DOI**: [10.5194/nhess-26-6487-2026](https://doi.org/10.5194/nhess-26-6487-2026) · **引用**: 0

**匹配主题**: hydrologic model, flood
{: .label .label-green }

> 在中大型流域，洪水模拟与预报长期依赖水文模型与水动力模型耦合的两级建模策略，其主要假设是：在能解析河道和洪泛区的分辨率下，基于物理的水动力模拟在流域尺度上计算量过大。多GPU高性能计算的进步以及高分辨率地理空间数据的日益丰富正在挑战这一假设。本研究以2021年7月德国阿尔河流域洪水为例，检验完全水动力的“网格降雨”方法能否作为传统耦合链的独立替代方案。

---

### Simulating hydrological drought-to-flood transitions associated with dry-to-wet precipitation shifts using conditional flow matching

**作者**: Lulu Xie, Zengchao Hao, Baoxiang Pan, Yitong Zhang, Youlong Xia

**期刊**: *Journal of Hydroinformatics* · **DOI**: [10.2166/hydro.2026.320](https://doi.org/10.2166/hydro.2026.320) · **引用**: 1

**匹配主题**: hydrology, hydrologic model, streamflow
{: .label .label-green }

> 水文模型是模拟极端事件和支持水资源管理的基础工具。水文气候“骤变”指异常干旱与异常湿润条件之间的快速转换，在径流上表现为干旱—洪水转换（DFT）。降水转变往往是DFT的气候触发因素，但其转化为径流极端事件由流域过程调节，需要借助水文模拟。以往研究强调降水转变的变率，而水文模型再现DFT事件的能力及相关模拟不确定性仍缺乏了解。

---

### Drought Mitigation as a Driver of Flood Hazard: Assessing the Trade‐Offs Induced by Natural Water Retention Measures

**作者**: Christopher Wittmann, Perry G. B. de Louw, Eva Schoonderwoerd, Vera Kingma, Ruben J. Dahm, Ellis Penning

**期刊**: *Journal of Flood Risk Management* · **DOI**: [10.1111/jfr3.70296](https://doi.org/10.1111/jfr3.70296) · **引用**: 0

**匹配主题**: hydrology, streamflow, flood
{: .label .label-green }

> 气候变化正在增加洪水和干旱的频率与强度。人工排水和河道渠化等景观改造会放大这些影响，在浅层地下水位地区尤为明显。针对欧洲西部和中部近期的干旱，水管理者越来越多地采用自然水分滞留措施（NWRM）来减少排水并抬升地下水位。然而，这些措施可能因减少地下储水能力而增加洪水风险。尽管存在这些潜在权衡，实际应用中洪水与干旱管理往往被分开评估，二者相互作用的程度仍然缺乏理解。

---

### Rating surfaces for quantifying compound flooding at points of interest

**作者**: Mark Wang, Paola Passalacqua, Hamed R. Moftakhari, Bailley Hardage

**期刊**: *Hydrology and earth system sciences* · **DOI**: [10.5194/hess-30-7921-2026](https://doi.org/10.5194/hess-30-7921-2026) · **引用**: 0

**匹配主题**: streamflow, flood
{: .label .label-green }

> 低地势沿海地区的复合洪水源于沿海水位、河流流量和降水之间的相互作用。刻画这些相互作用通常需要耦合水动力模型，计算成本高，限制了其在高分辨率或大规模集合分析中的应用。本研究提出“评级曲面”（rating surface），这是一个与模型无关的框架，可将洪水淹没模拟集合转换为关注点处、针对一对可能相互作用的洪水驱动因子的复合洪水深度二维等值线。

---

## 水库与水—能源管理

三项研究讨论水库的表示与调度。一篇指出，尽管实时调度需求不断增长，学术界的水库调度研究已偏离实践；情景中性压力测试展示了季风流域水坝对降水、气温和季节时间联合变化的响应；与GloFAS/EFAS耦合的PyPSA-Eur流程则以考虑河网的入流取代按国家缩放的径流，用于单个水电水库。

### On the future of reservoir operation and its rift with current research directions

**作者**: Nesa Ilich

**期刊**: *Hydrological Sciences Journal* · **DOI**: [10.1080/02626667.2026.2767643](https://doi.org/10.1080/02626667.2026.2767643) · **引用**: 0

**匹配主题**: runoff, reservoir
{: .label .label-green }

> 综合水资源管理（IWRM）需要在用水需求、环境与社会目标以及流域可用径流之间取得平衡，而水库调度是妥善解决IWRM的核心。尽管四十多年前就已发表了利用数学优化和径流预报实现水库调度自动化的概念模型，学术研究在实现这些目标方面似乎进展不大。相反，学界似乎在朝不同方向“横向”发展，从而扩大了理论与实践之间的差距。尽管气候变化影响和用水需求增长使改进实时调度的需求日益增加，这一情况依然存在。本文探讨了这一差距不断扩大的可能原因。

---

### Scenario-neutral assessment of reservoir performance under climate change and shifts in monsoon seasonality

**作者**: Jae-Ung Yu, Naresh Devineni, Hyun‐Han Kwon

**期刊**: *Stochastic Environmental Research and Risk Assessment* · **DOI**: [10.1007/s00477-026-03436-3](https://doi.org/10.1007/s00477-026-03436-3) · **引用**: 0

**匹配主题**: reservoir, seasonal
{: .label .label-green }

> 预计气候变化将改变降水、气温和水文气候条件的季节时间，从而影响水库的供水和防洪表现。传统的情景驱动评估只选取少量气候模式预估，可能无法充分反映水库在更广泛的可能未来气候下的脆弱性。本研究引入情景中性框架，通过同时扰动年降水量、年平均气温和季节时间，评估韩国一个季风主导流域的水坝表现。该框架整合了保持长记忆的水文气候合成生成、基于圆形统计的季节性扰动以及基于规则的水库调度。

---

### Hydrologically constrained hydropower representation in PyPSA-Eur: Implications for European energy system planning

**作者**: Valeria Amato, Davide Selva, Alice Di Bella, Andrea Ficchì, Filippo Pecci, Andrea Francesco Castelletti

**期刊**: *Applied Energy* · **DOI**: [10.1016/j.apenergy.2026.129557](https://doi.org/10.1016/j.apenergy.2026.129557) · **引用**: 0

**匹配主题**: hydrologic model, hydropower
{: .label .label-green }

> 宏观能源模型被广泛用于设计长期能源转型路径，但水电通常采用高度聚合的外生方式表示，可能高估水库的调节灵活性。本研究引入了一条开源流程，将GloFAS和EFAS水文再分析与PyPSA-Eur能源模型耦合。借助SABER（统计偏差校正框架）和电站级空间匹配，以受物理约束、考虑河网的入流时间序列取代按国家缩放的径流曲线，并显式表示单个水库资产。

---

## 水循环变化与观测

两项研究关注大尺度水循环信号：一项检测归因研究将温室气体和气溶胶与全球土壤水分季节性加剧（湿季更湿、干季更干）联系起来；另一项GRACE降尺度比较研究探讨了在中亚获取1 km日尺度陆地水储量时水文强迫的选择。

### Anthropogenic emissions amplify global soil moisture seasonality

**作者**: Zimeng Wang, Jiangfeng Wei, Yufeng Shan, Hongyun Ma, Wei Li, Yi Deng et al.

**期刊**: *Nature Communications* · **DOI**: [10.1038/s41467-026-80370-6](https://doi.org/10.1038/s41467-026-80370-6) · **引用**: 0

**匹配主题**: water management, seasonal
{: .label .label-green }

（同时出现在2026-12-18的每日采集中）

> 土壤水分对水文循环至关重要，但其季节动态及驱动因素仍不清楚。我们发现，在再分析数据和模式模拟中，过去几十年干湿季之间的土壤水分差异普遍加剧。结合模式试验和最优指纹法，我们通过非对称的季节水量平衡，将全球土壤水分季节性的变化归因于温室气体和气溶胶。湿季水分输入增加与干季蒸散发增强共同造成“湿季更湿、干季更干”的水量平衡，而土壤储水整合这些季节信号，导致各季节出现更广泛的同向变化。

---

### High-resolution terrestrial water storage dynamics in Central Asia: Evaluating hydrological forcing datasets for GRACE downscaling

**作者**: Shuxian Liu, Timo Schaffhauser, Roland Pail

**期刊**: *Hydrology and earth system sciences* · **DOI**: [10.5194/hess-30-8065-2026](https://doi.org/10.5194/hess-30-8065-2026) · **引用**: 1

**匹配主题**: hydrologic model
{: .label .label-green }

> 重力恢复与气候实验（GRACE）及GRACE后续（GRACE-FO）任务为陆地水储量（TWS）提供了极有价值的大尺度观测，但其粗糙的空间（约300 km）和时间（约每月）分辨率限制了在区域应用中的直接使用。

---

## 统计

| 指标 | 数量 |
|:-----|-----:|
| 检索数据库数 | 2 |
| 检索主题数 | 16 |
| 获取论文总数 | 1264 |
| 去重后 | 1059 |
| LLM相关性筛选后 | 13 |
| 被拒绝（不相关） | 1046 |

### 按期刊统计

| 期刊 | 论文数 |
|:-----|------:|
| Hydrology and earth system sciences | 3 |
| Water Resources Research | 2 |
| River | 1 |
| Natural hazards and earth system sciences | 1 |
| Journal of Hydroinformatics | 1 |
| Journal of Flood Risk Management | 1 |
| Hydrological Sciences Journal | 1 |
| Stochastic Environmental Research and Risk Assessment | 1 |
| Applied Energy | 1 |
| Nature Communications | 1 |

## 筛选标准

**主题**: hydrology, hydrologic model, river, runoff, streamflow, reservoir, water management, flood, drought, seasonal, land surface model, climate change, hydropower, surface water, irrigation, earth system model

**数据库**: Semantic Scholar, OpenAlex

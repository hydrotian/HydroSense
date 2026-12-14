---
layout: default
title: "第49周（11月30日 - 12月07日），32篇"
nav_order: 34
nav_exclude: true
lang: zh
lang_link: /2026/december/2026-12-14-weekly-review
date: 2026-12-14
categories: [weekly-zh, 2026, december]
tags: [hydrology, literature-review, research]
paper_count: 32
highlight: "CMIP6模式中的系统性径流偏差削弱了对科罗拉多河预测的可信度（即便在精细分辨率下亦然），与此同时，印度河流域的灌溉扩张正将洪水风险叠加放大至远超气候变化单独预测的水平。"
---

# 每周文献综述
{: .no_toc }

**第49周** · 2026年11月30日–12月07日
{: .text-grey-dk-000 }

共筛选 **32** 篇相关论文，涵盖 **6** 大主题
{: .fs-5 .fw-300 }

## 摘要总览

本周文献横跨水文建模全链条。机器学习正从新兴工具走向可解释的建模范式：一篇发表于Environmental Modelling & Software的系统综述汇集了40项时空图神经网络研究，聚焦其在山洪预警中的应用；而Journal of Hydrology与HESS上的两篇同期论文分别展示了面向无资料地区的过程引导深度学习方法与面向地下水深度预测的知识引导注意力网络——二者均通过嵌入物理约束提升了模型的泛化能力。在气候极值研究方面，You & Delworth（Communications Earth & Environment）指出CMIP6模式在科罗拉多盆地存在系统性径流偏差，即使在25公里分辨率下仍未消除，直接影响未来预测的可信度；Singer等人（ERL）则记录了印度河流域灌溉扩张如何将洪水风险叠加放大至远超气候变化单独预测的程度。地球系统模式方面，Boussetta等人（QJRMS）发布了一份社区调研报告，系统梳理了陆面模式对辅助数据的需求与现有产品之间的差距；Laguë等人（JGR-A）则揭示，若忽略陆气耦合过程，将低估北极灌木扩张引发的气候反馈效应约30%。

---

## 目录
{: .no_toc .text-delta }

1. TOC
{:toc}

---

## 水文机器学习与深度学习

本周ML研究成果丰硕。Adikari等人综述了时空图神经网络（ST-GNN）如何被嵌入领域知识，应用于水文和山洪预警，发现40项已发表研究主要集中于两类模式：物理规律约束的图拓扑结构，以及适应实时预警系统的不确定性感知架构。Roy等人在一个低地欧洲流域中对混合ML（LSTM + 过程模块）与纯数据驱动模型进行了对比，发现在土壤水分受限、历史记录较短的情景下，混合模型优势更为突出。Ran等人将过程引导LSTM框架拓展至受积雪影响的无资料流域，证明地貌特征可替代流量记录完成参数区域化。Xu等人提出HHA-Net，一种层级注意力网络，在多源水文气候驱动因子的处理上按过程层级匹配时间尺度，在中国多异质性流域的地下水深度预测中优于LSTM和标准Transformer。Moreno等人推出SPEAK，一个基于K矩统计的空间率定目标函数，系统弥补了现有集总指标在子流域尺度分布表征上的盲区。

### Knowledge integration and decision-support evaluation in spatio-temporal graph neural networks for hydrological and flood modelling: A structured review with implications for flash flood forecasting

**作者**: Hasitha Adikari, Christian O'Leary, Joe Harrington, Conor Lynch

**期刊**: *Environmental Modelling & Software* · **DOI**: [10.1016/j.envsoft.2026.107263](https://doi.org/10.1016/j.envsoft.2026.107263) · **引用次数**: 0

**匹配主题**: hydrologic model, flood
{: .label .label-green }

> 时空图神经网络（ST-GNN）被日益广泛地用于表示水文和水力系统的空间连通性与时间动态，然而领域知识如何嵌入这类模型、其评估方式是否支持洪水预警决策，仍不清晰。本综述汇集了2020年1月至2026年3月间发表的40项同行评审研究，考察ST-GNN的模型设计、知识集成策略及评估实践，重点关注山洪预警应用。

---

### Hybrid machine learning models for enhancing the hydrological process understanding of lowland catchment

**作者**: Abhinanda Roy, Balasundaram Pattabiraman, Bhabesh Das, Paul Daniel Wagner, Nicola Fohrer, K. S. Kasiviswanathan et al.

**期刊**: *Environmental Modelling & Software* · **DOI**: [10.1016/j.envsoft.2026.107274](https://doi.org/10.1016/j.envsoft.2026.107274) · **引用次数**: 0

**匹配主题**: hydrologic model, streamflow
{: .label .label-green }

> 摘要暂不可用。

---

### Performance and applicability conditions of a process-guided deep learning model for streamflow prediction in snow-influenced ungauged basins

**作者**: Qian Ran, Pengfei Li, Zhaocai Wang

**期刊**: *Journal of Hydrology* · **DOI**: [10.1016/j.jhydrol.2026.136949](https://doi.org/10.1016/j.jhydrol.2026.136949) · **引用次数**: 0

**匹配主题**: runoff, streamflow
{: .label .label-green }

> 摘要暂不可用。

---

### A hierarchical hydrological knowledge-guided attention network for groundwater depth prediction: insights from multi-regional model interpretation

**作者**: Jing Xu, Yuming Mo, Senlin Zhu, Chengji Shen, Xinli Zhu, Chenming Zhang et al.

**期刊**: *Hydrology and Earth System Sciences* · **DOI**: [10.5194/hess-30-7475-2026](https://doi.org/10.5194/hess-30-7475-2026) · **引用次数**: 1

**匹配主题**: hydrologic model
{: .label .label-green }

> 在气候变化和人类活动的共同影响下，准确预测地下水埋深对可持续地下水管理至关重要。然而现有模型在从多源复杂因子中提取时空依赖关系方面仍存在不足。本研究提出HHA-Net，一种层级水文知识引导注意力网络，通过层级结构处理多源异构水文气候数据，以模拟控制地下水动态的多过程相互作用。

---

### SPatial Efficiency And Kmoments (SPEAK): evaluating spatial consistency in (semi)distributed rainfall–runoff models

**作者**: Matías Moreno, Pablo A. Mendoza, Eduardo Muñoz Castro, Mauricio Zambrano‐Bigiarini, Alonso Pizarro

**期刊**: *Hydrology and Earth System Sciences* · **DOI**: [10.5194/hess-30-7433-2026](https://doi.org/10.5194/hess-30-7433-2026) · **引用次数**: 0

**匹配主题**: runoff, streamflow
{: .label .label-green }

> 本文提出SPEAK（空间效率与K矩）指标，一种用于（半）分布式水文模型空间率定的新型目标函数。SPEAK基于K矩统计，包含K矩相关系数、变异系数比和概率密度函数三个分量，专门针对现有空间指标（如SPAEF）在符号不敏感性和空间格局捕捉上的局限性而设计。

---

## 气候驱动的洪水与干旱极值

本周极值水文研究以复合风险与区域热点制图为主线。Singer等人在印度河流域记录到一个引人注目的案例：数十年的灌溉扩张提升了地表含水量，在已经增强的降水信号基础上进一步放大了产洪潜力，形成纯气候归因方法无法捕捉的"超级叠加"风险轨迹。Rossi等人将复合指数应用于CMIP6情景下的南美洲，识别出热带湿润区与半干旱过渡带为干旱/洪涝并发风险最高区域。Nasreen等人首次构建了全欧洲径流干旱类型分类框架（积雪主导型、地下水主导型、土壤水主导型），并预测各类型的未来演变存在显著差异，其中地中海系统面临所有类型同步加剧的处境。Lekarkar等人则揭示，未来情景下比利时地下水补给将向更集中的冬季脉冲模式转变，连续干旱期间发生多年持续亏缺的概率显著提升。Imran等人利用23年气象记录对巴基斯坦2010年与2022年洪水进行对比，发现2022年事件在驱动机制上与2010年存在本质差异，前者由大气河相关极端降水叠加退化土壤的前期状态引发，对前瞻性风险管理具有重要启示。

### Supercharged flood hazard potential fueled by compounding trends in climate and irrigation

**作者**: Michael Bliss Singer, Edisson Quichimbo Miguitama, Dagmawi Asfaw, M S A Gul, Katerina Michaelides

**期刊**: *Environmental Research Letters* · **DOI**: [10.1088/1748-9326/aec0b7](https://doi.org/10.1088/1748-9326/aec0b7) · **引用次数**: 0

**匹配主题**: water management, flood, irrigation
{: .label .label-green }

> 径流和洪水趋势可能源于大气水量平衡的转变及其与地表状态演变的相互作用。然而，大气驱动因子与地表响应的非平稳性鲜少被综合评估，尤其是其数十年尺度的演变，制约了对洪水趋势成因的理解。本文研究了近年遭遇多次严重洪水的印度河流域，记录了灌溉扩张如何在气候变化驱动的洪水风险之上产生显著的复合放大效应。

---

### Hotspots of droughts and floods under climate change in South America

**作者**: Júlia Brusso Rossi, Rodrigo Cauduro Dias de Paiva, Walter Collischonn, Pedro Torres Miranda, Hugo de Oliveira Fagundes, Arthur Kolling Neto et al.

**期刊**: *Climatic Change* · **DOI**: [10.1007/s10584-026-04348-5](https://doi.org/10.1007/s10584-026-04348-5) · **引用次数**: 0

**匹配主题**: flood, drought, climate change
{: .label .label-green }

> 在气候变暖背景下，干旱和洪水预计将更为严重，对社区、生态系统和经济活动构成更大威胁。识别最易受气候变化影响的区域对于水资源管理至关重要。本文构建了一个综合指数，整合CMIP6预测中极端降水、径流和水储量变化，评估南美洲水资源对气候变化的脆弱性热点区域。

---

### European runoff drought event types: from historical classification to projected future changes

**作者**: Sadaf Nasreen, Oldřich Rakovec, R. Kumar, Manuela I. Brunner, Ujjwal Singh, Ray Kettaren et al.

**期刊**: *Hydrology and Earth System Sciences* · **DOI**: [10.5194/hess-30-7521-2026](https://doi.org/10.5194/hess-30-7521-2026) · **引用次数**: 0

**匹配主题**: runoff, drought
{: .label .label-green }

> 近几十年来欧洲干旱事件不断加剧，对水资源、农业和生态系统健康构成威胁。现有大陆尺度干旱评估对干旱生成过程的归因有限，制约了对未来演变趋势的理解。本研究首次在全欧洲范围内对径流干旱事件类型进行分类，并在SSP5-8.5情景下对各类型的未来变化进行预测。

---

### Climate change intensifies the seasonality of groundwater recharge in Belgium

**作者**: Katoria Lesaalon Lekarkar, Rohini Kumar, Abedulla Elsaidy, Oldřich Rakovec, Stefaan Dondeyne, Ann van Griensven

**期刊**: *Journal of Hydrology: Regional Studies* · **DOI**: [10.1016/j.ejrh.2026.104218](https://doi.org/10.1016/j.ejrh.2026.104218) · **引用次数**: 0

**匹配主题**: hydrologic model, seasonal, climate change
{: .label .label-green }

> 地下水是比利时水资源安全的重要来源，为大量饮用水供应和地下水依赖型生态系统提供支撑。面对已有的高水压力和气候变化威胁，研究未来气候条件对地下水补给的影响至关重要。本研究采用CMIP6情景驱动的水文模型链，量化了补给季节性的变化，发现补给季节压缩、年际变率增大，多年持续干旱风险显著上升。

---

### Evolving Flood Dynamics in Khyber Pakhtunkhwa (KP) Province, Pakistan: Hydrometeorological and Geospatial Comparison of 2010 and 2022 Floods

**作者**: Sajid Imran, Amjad Ali, Imran Khan, Saqib Mahmood, Mushtaq Ahmad Jan

**期刊**: *Hydrological Sciences Journal* · **DOI**: [10.1080/02626667.2026.2774251](https://doi.org/10.1080/02626667.2026.2774251) · **引用次数**: 0

**匹配主题**: runoff, flood
{: .label .label-green }

> 本研究利用1999—2022年气象记录，结合相似度分析、统计检验、降雨产流估算和卫星淹没制图，对巴基斯坦开伯尔-普赫图赫瓦省（KP）2010年与2022年洪水进行对比。研究发现，2022年事件由史无前例的季风水汽入侵叠加高温预热的前期土壤状态共同驱动，在形成机制上与2010年冰湖溃决型洪水存在本质差异，对前瞻性风险管理具有重要启示。

---

## 干旱传播与无资料流域水资源可用性

Wang等人通过对黄河子流域中河网层次结构与水文干旱传播关系的建模，填补了干旱科学的一个空白：Horton网络级序以现有集总指标无法捕捉的方式，分别对干旱强度的放大或衰减产生调控作用。Bastien-Beaudet等人在加拿大魁北克220个子流域开展了迄今最大规模的流域内水文干旱空间变异性评估，发现现有站网系统性低估了寒冷湿润地区的流域内异质性，对干旱监测策略具有重要意义。Lakew利用分布式模型框架结合CMIP6预测，对无出口站点的埃塞俄比亚跨境流域开展研究，证明基于相邻有测站流域的参数区域化方法可为无资料国际流域出口提供可信的水资源量估算。Araujo Sanchez等人采用耦合水文-热力模型，揭示了地下水抽取与河岸植被破坏在未来气候变化情景下的非线性交互作用，导致河流水温超出冷水鱼类热阈值的程度远高于单一气候强迫的预测。

### Hydrological drought transmission across hierarchical river networks in sub-basins of the Yellow River basin

**作者**: Yichu Wang, Changhui Liu, Zhenqi Li, Alistair G.L. Borthwick, Weiling Sun

**期刊**: *Fundamental Research* · **DOI**: [10.1016/j.fmre.2026.10.022](https://doi.org/10.1016/j.fmre.2026.10.022) · **引用次数**: 0

**匹配主题**: hydrologic model, river, streamflow, drought
{: .label .label-green }

> 河网是层级化的物质与能量通量传输通道。目前，河网结构属性对水文干旱传播的影响机制尚未得到充分理解。本文提出一个开源工作流模型，整合Horton标度原理、水文干旱指数和拓扑约束概率分析，定量描述干旱信号在黄河子流域网络中从源头溪流向干流传播过程中的放大或衰减规律。

---

### Quantifying within-catchment spatial variability of hydrological droughts in cold, humid regions

**作者**: Gabriel Bastien-Beaudet, Marc‐André Bourgault, Audrey Maheu

**期刊**: *Hydrology and Earth System Sciences* · **DOI**: [10.5194/hess-30-7571-2026](https://doi.org/10.5194/hess-30-7571-2026) · **引用次数**: 0

**匹配主题**: streamflow, drought
{: .label .label-green }

> 尽管流域是水资源管理的基本单元，但流域内水文干旱的空间分布仍记录不足。许多干旱评估依赖稀疏站网，并假定河网空间均质性——这一假设鲜被验证。本研究对加拿大魁北克寒冷湿润地区220个子流域开展了迄今规模最大的流域内干旱空间变异性评估。

---

### Quantifying water availability in hydrologically ungauged transboundary basins of Ethiopia: integrating remote sensing and CMIP6 projections using a fully distributed hydrological framework

**作者**: Haileyesus Belay Lakew

**期刊**: *Journal of Water and Climate Change* · **DOI**: [10.2166/wcc.2026.327](https://doi.org/10.2166/wcc.2026.327) · **引用次数**: 0

**匹配主题**: hydrologic model, streamflow
{: .label .label-green }

> 对水文无资料跨境流域的可持续水资源管理受限于下游及国际边界站点流量观测的匮乏。本研究构建并应用了一套整合框架，结合卫星水文气候数据、全分布式水文模型、相邻有站流域的参数区域化方法及CMIP6气候预测，量化了埃塞俄比亚四个无资料跨境流域的当前及未来水资源可用性。

---

### Simulating hydrological and thermal responses to groundwater pumping and riparian canopy under changing climate conditions in agricultural basins

**作者**: Jesus Roberto Araujo Sanchez, Suraj Patel, Zouhir Dichane, Cyrille Gatien Kafack Zamo, Michael R. van den Heuvel, André St‐Hilaire

**期刊**: *Journal of Water and Climate Change* · **DOI**: [10.2166/wcc.2026.330](https://doi.org/10.2166/wcc.2026.330) · **引用次数**: 0

**匹配主题**: hydrologic model, streamflow
{: .label .label-green }

> 气候变化与地下水开采、森林砍伐等人类活动正在改变温带河流的热力和水文状态，威胁溪流冷水鱼类。本研究采用水文-热力耦合模型，在RCP 4.5和8.5情景下模拟包含河岸植被去除和地下水抽取强化的多情景，发现抽水与植被丧失的交互作用导致河流水温比单一气候强迫高出2–3°C。

---

## 气候预测下的径流与水资源

本周三篇论文聚焦科罗拉多河未来气候水文，共同呈现出悲观预景。Tillman等人利用多模式集合证明，预估增温加速了源区流域的蒸散和积雪提前消融，地下水系统在数十年时间尺度上提供的缓冲能力有限。You & Delworth则提供了迄今最为清晰的结构性问题诊断：CMIP6模式在科罗拉多盆地系统性低估山区降水、高估暖季温度，导致模拟径流总体偏高，遮蔽了未来减少幅度的真实量级；分辨率提升至约25公里可在一定程度上缓解但无法消除这些偏差。两篇论文合并来看，依赖原始CMIP6预测进行科罗拉多盆地规划的水资源管理者，可能正在使用明显偏乐观的基准。

### Response of streamflow and groundwater systems in Colorado River basin headwaters to projected climate change

**作者**: Fred D. Tillman, Melissa D. Masbruch, Jacob E. Knight, John A. Engott, Samuel F. Lopez, Matthew P. Miller et al.

**期刊**: *PLOS Water* · **DOI**: [10.1371/journal.pwat.0000632](https://doi.org/10.1371/journal.pwat.0000632) · **引用次数**: 0

**匹配主题**: river, runoff, streamflow
{: .label .label-green }

> 科罗拉多河是美国西南部及墨西哥北部的重要水源，为超过4000万人口提供水资源保障。自2000年以来的持续干旱叠加气候变化预估所引发的担忧，已在用水方之间造成冲突。本研究采用多模式水文框架，评估CMIP6情景下科罗拉多河源区流域的径流和地下水储量响应。

---

### Runoff biases affect confidence in CMIP6 projections of the Colorado River flow

**作者**: Yujia You, Thomas L. Delworth

**期刊**: *Communications Earth & Environment* · **DOI**: [10.1038/s43247-026-04181-9](https://doi.org/10.1038/s43247-026-04181-9) · **引用次数**: 0

**匹配主题**: river, runoff
{: .label .label-green }

> 科罗拉多河是美国干旱半干旱西南地区的关键水源，但其未来径流预测仍存在相当大的不确定性，部分原因在于气候模式在山区水文过程表征上存在长期偏差。对分辨率从约250公里到约25公里的全球气候模式的分析表明，更精细分辨率下模式性能总体改善，但暖季温度和降水偏差在最细分辨率下仍然存在，导致模拟径流系统性偏高，暗示实际未来径流减少幅度可能大于多模式均值所显示的程度。

---

## 水库调度与水电运行

本周水库调度研究由两项采用现代优化方法的研究引领。Alfano等人以包含下游热应力的多目标框架构建了阿尔卑斯水库优化问题——这一约束在传统水电调度模型中通常缺位——证明对运行规则进行适度调整即可大幅减少下游温度极端值，同时对发电量影响甚微。Nguyen & Pham提出了基于深度强化学习（DRL）的多目标水电调度框架，在系列入流情景下与动态规划和规则调度进行了对比；DRL智能体在历史率定范围外的入流情况下持续优于规则调度方法。Li等人基于单预见期洪水预报信息，为三峡水库汛限水位开发了实时动态控制方法，证明基于预报状态的动态规则调整在维持防洪安全约束的前提下可回收约2.3%的年发电量。

### Mitigating downstream thermal stress and hydropeaking through reservoir operation in Alpine systems

**作者**: Maria Elena Alfano, Davide Poggi, Laura Savoldi, Marta Zaniolo

**期刊**: *Environmental Research Letters* · **DOI**: [10.1088/1748-9326/aec4f4](https://doi.org/10.1088/1748-9326/aec4f4) · **引用次数**: 0

**匹配主题**: reservoir, hydropower
{: .label .label-green }

> 多目标水库优化在管理山地敏感环境中的水资源短缺和水文输入不确定性方面发挥着关键作用。现有多目标运行计算框架虽能有效平衡水电发电和供水等传统竞争性用水，但往往对生态流量表征过于简化。本研究将下游热应力和水电调峰作为显式环境目标纳入优化框架，证明热约束的引入从本质上改变了阿尔卑斯水电系统的最优运行策略。

---

### Deep Reinforcement Learning for Safe and Efficient Multi-Objective Operation of Hydropower Reservoirs

**作者**: Nguyen Thi Van Trang, Pham Van Khanh

**期刊**: *Emerging Science Journal* · **DOI**: [10.28991/esj-2026-010-06-04](https://doi.org/10.28991/esj-2026-010-06-04) · **引用次数**: 0

**匹配主题**: reservoir, hydropower
{: .label .label-green }

> 水电水库的最优运行需要在水文不确定性下平衡发电、水位安全、溢洪最小化和运行平稳性，而传统规则调度和动态规划方法在面对非线性动力学和高维状态空间时力不从心。本研究开发并基准测试了一个深度强化学习（DRL）框架，通过约束奖励函数设计和显式惩罚训练期间水位越限的双网络（演员-评论家）架构应对上述挑战。

---

### Real-Time Dynamic Control Method for Flood-Season Operating Water Level in the Three Gorges Reservoir Using Single-Lead-Time Flood Forecast Information

**作者**: Min Li, Tong Zhou, Wei Ding, Jianhua Luo, Qianning Wang

**期刊**: *Journal of Hydrologic Engineering* · **DOI**: [10.1061/jhyeff.heeng-7121](https://doi.org/10.1061/jhyeff.heeng-7121) · **引用次数**: 0

**匹配主题**: flood, hydropower
{: .label .label-green }

> 静态汛限水位虽能保证汛期防洪安全，但在小中型洪水和洪间期可能导致洪水资源利用不足。本文基于单预见期洪水预报信息，开发了三峡水库汛限水位实时动态控制方法，证明基于预报状态的动态规则调整在维持全部历史事件防洪安全约束的前提下，可回收约2.3%的年发电量。

---

## 陆面与地球系统模式

本周地球系统模式论文共同勾勒了模式-数据差距的全貌。Boussetta等人基于一次社区调研和研讨会，系统对比了陆面模式所需与卫星及再分析产品现有能力，将土壤有机质深度和季节动态叶面积指数（LAI）识别为两个最大的制约瓶颈。Bian等人针对E3SM陆面模式的一个具体缺陷——植物氮同化与碳吸收高度耦合导致无法表征冬季吸氮过程——提出改进方案，证明引入冬季氮吸收路径可改善北温带森林氮循环和春季返青时间的模拟。Laguë等人探究了陆气耦合过程是否会改变北极灌木化对区域气候的净效应，发现耦合使灌木扩张引发的增温响应相比非耦合实验放大约30%，强调了ESM北极预测中表征该耦合过程的重要性。Scully等人系统评估了简化ESM率定协议的权衡关系，证明逐变量顺序率定产生的模式在局地表现良好但全局约束不足，同时优化多变量的做法以适度的额外计算成本换来显著提升。

### Ancillary data for land surface modelling: Current status and future perspectives from modelling needs to data providers requirements

**作者**: Souhail Boussetta, Clément Albergel, Gabriel Arduini, Gianpaolo Balsamo, Martin Best, Eleanor Blyth et al.

**期刊**: *Quarterly Journal of the Royal Meteorological Society* · **DOI**: [10.1002/qj.70350](https://doi.org/10.1002/qj.70350) · **引用次数**: 0

**匹配主题**: land surface model, earth system model
{: .label .label-green }

> 陆面模式支撑着天气、季节和气候尺度的环境预测，但其技巧高度依赖于外部陆面信息（即描述陆面物理、生物、化学和人类改造属性的输入数据集与参数）的质量。本文基于一次专题研讨会和社区调研，综述了业务和研究陆面模式所使用辅助数据集的现状，识别主要差距，并为下一代数据产品的开发指明优先方向。

---

### Improved Plant Winter Nitrogen Uptake Simulation for Northern Temperate Forests in the E3SM Land Model

**作者**: Chenyu Bian, Stephanie Freund, Qing Zhu, Christine L. Goodale, Peter Hess

**期刊**: *Journal of Advances in Modeling Earth Systems* · **DOI**: [10.1029/2026ms006068](https://doi.org/10.1029/2026ms006068) · **引用次数**: 0

**匹配主题**: land surface model, earth system model
{: .label .label-green }

> 近期实验研究证实了北方森林植物根系存在显著的冬季吸氮过程，然而多数陆面模式假设植物氮同化与光合碳吸收高度耦合，因而无法表征冬季氮获取。本研究对E3SM陆面模式进行改进，引入由土壤矿质氮可用性和根系生物量驱动的冬季吸氮路径，显著改善了北温带森林氮循环及春季返青时间的模拟。

---

### The Role of Land‐Atmosphere Coupling in Arctic Shrub Cover's Impact on Arctic Climate

**作者**: Marysa M. Laguë, C. Wallace, Jennifer L. Baltzer, Sean K. Carey, William R. Wieder, Martyn Clark

**期刊**: *Journal of Geophysical Research: Atmospheres* · **DOI**: [10.1029/2026jd046900](https://doi.org/10.1029/2026jd046900) · **引用次数**: 0

**匹配主题**: land surface model, earth system model
{: .label .label-green }

> 随着全球变暖，北极地区温度变化幅度最大。北极变暖正导致广泛的植被变化，尤其是木本灌木向原先苔藓和薹草主导的区域扩张。植被变化引发的反馈也可从局地到全球尺度调控气候。本研究证明，交互式陆气耦合使灌木扩张引发的增温响应相比非耦合实验放大约30%，凸显了在北极ESM预测中表征这一耦合过程的重要性。

---

### Performance Tradeoffs in the Calibration Protocol of a Reduced‐Complexity Earth System Model

**作者**: P. Scully, B. Bond-Lamberty, J. Brown, K. Dorheim

**期刊**: *Journal of Geophysical Research: Biogeosciences* · **DOI**: [10.1029/2025jg009406](https://doi.org/10.1029/2025jg009406) · **引用次数**: 0

**匹配主题**: earth system model
{: .label .label-green }

> 模式率定在将模型调整至观测状态方面发挥着核心作用，尤其是在参数值难以直接测量但对模型性能影响显著时。制定率定方案是一项复杂的迭代工作，且往往缺乏文档记录。本文系统评估了简化ESM中顺序单变量率定与同步多变量优化的性能权衡，发现同步优化以适度额外计算成本显著改善全局碳循环约束。

---

## 数据集、遥感与监测

本周测量和数据集主题横跨从宇宙射线土壤水分传感器到大陆尺度业务预测系统基准测试的广阔领域。Millán-Callado等人在中子计量标准场对宇宙射线中子传感器（CRNS）进行系统标定，明确了传感器响应随土壤水分、大气压和生物量的变化规律，对部署CRNS网络作为基本气候变量监测手段具有直接支撑意义。Azimi等人将Sentinel-1积雪深度反演结果直接同化至降雪强迫而非积雪状态，通过约束降水相态划分来改善阿尔卑斯数据稀缺源区的径流预报偏差。Alam等人基于全面的流域属性和水文特征，对NWM v3.0在CONUS洪旱事件中的表现进行系统基准测试，发现在灌溉面积比例高和强季节性积雪融化特征突出的流域性能下降最为显著——这两类区域均亟需改进陆面物理过程。Moore & Whitfield综述了水位-流量率定曲线背后的水力学原理，梳理了概率率定和物理知情外推的前沿进展，这在SWOT、Sentinel-2等卫星水文测量将监测范围延伸至无资料河段的背景下愈发关键。Werth等人利用InSAR地表沉降、GNSS位移和重力数据，呈现了内华达山脉融雪向中央谷地深层含水层输送的多传感器证据，提供了对山区-盆地补给时序与量级的首次区域尺度约束。Kiala等人将WaPOR旬尺度300米实际蒸散发产品降尺度至20米，在撒哈拉以南非洲的小农灌溉监测中取得了验证效果。Lee等人发布CAMELS-KR，这是第一个面向韩国的CAMELS风格大样本水文数据集，涵盖294个流域、42个水文气候属性及多年逐小时径流记录，将CAMELS系列扩展至受高度调节管理影响的东亚季风区。Zheng等人利用同位素示踪辅助建模在柏林虚拟流域中证明，只有当基于自然的解决方案覆盖率超过约25%时，其累积效应才能在流域蓝绿水分配上产生可测量的转变。Mahmoud等人将寒区水文模型与地下水模型耦合，证明在北方大平原环境中春季融雪补给主导浅层含水层年际动态，抽水压力仅在夏季干旱期间占据主导。

### Quantifying Stage-Discharge Relationships for Producing Streamflow Data: A Review of Hydraulic Principles, Models, and Applications

**作者**: R. D. Moore, Paul H. Whitfield

**期刊**: *Journal of Water and Streams Management* · **DOI**: [10.22230/jwsm.2026v8n2a73](https://doi.org/10.22230/jwsm.2026v8n2a73) · **引用次数**: 0

**匹配主题**: hydrology, hydrologic model, streamflow
{: .label .label-green }

> 水位-流量率定曲线是径流数据生产链条中的关键环节。率定关系的形式由水力学原理控制，通常用Saint-Venant方程和Manning公式进行数学表达。尽管用于分析和建模明渠流的水力学原理已经成熟，但在实际应用中，理解和建模水位-流量关系并量化径流数据不确定性仍然具有挑战性。

---

### CAMELS-KR: catchment attributes, meteorology, and streamflow for large-sample hydrology in South Korea

**作者**: Songyun Lee, Guchang Jung, Kuk‐Hyun Ahn

**期刊**: *Earth System Science Data* · **DOI**: [10.5194/essd-18-9137-2026](https://doi.org/10.5194/essd-18-9137-2026) · **引用次数**: 0

**匹配主题**: hydrology, streamflow
{: .label .label-green }

> 大样本水文研究日益依赖整合水文气象观测与流域属性的标准化数据集。尽管CAMELS计划已在全球迅速扩展，韩国因其独特的水文气候特征——包括季风降水模式和高度调节的流域网络——仍代表不足。CAMELS-KR提供294个流域、42项属性及多年逐小时径流记录，将CAMELS系列延伸至东亚季风区。

---

### Cumulative effects of nature-based solutions on future urban hydrology: insights from tracer-aided modelling in a virtual watershed

**作者**: Hanwu Zheng, Doerthe Tetzlaff, Christian Birkel, A. B. Dixit, Christian Marx, Gregorio A. López Moreira Mazacotte et al.

**期刊**: *Journal of Hydrology* · **DOI**: [10.1016/j.jhydrol.2026.136908](https://doi.org/10.1016/j.jhydrol.2026.136908) · **引用次数**: 0

**匹配主题**: hydrology, runoff
{: .label .label-green }

> 尽管水文模型使用日益广泛，城市开发对流域尺度蓝绿水分配及与地下水储量相互作用的影响仍存在不确定性。本研究采用同位素示踪辅助建模（TAM），基于德国柏林一个高度城镇化流域构建虚拟城市流域，并以径流和同位素数据进行率定。结果表明，只有当基于自然的解决方案覆盖率超过约25%时，其累积实施效果才能在流域水分配上产生可测量的转变。

---

### Integrated climate, pumping, and surface-water controls on groundwater dynamics in an unconfined aquifer

**作者**: Hesham Hussien Elsayed Mahmoud, Taufique H. Mahmood, Scott F. Korom

**期刊**: *Hydrogeology Journal* · **DOI**: [10.1007/s10040-026-03233-w](https://doi.org/10.1007/s10040-026-03233-w) · **引用次数**: 0

**匹配主题**: hydrology, surface water
{: .label .label-green }

> 寒冷地区的浅层无压含水层是支撑农业、生态系统和社区的重要水资源，受融雪驱动的补给、地下水-地表水相互作用和人工抽水等复杂过程的共同影响。本研究采用将寒区水文模型与地下水模型耦合的集成建模框架，证明在北方大平原环境中春季融雪补给主导含水层年度动态，抽水压力仅在夏季干旱期占主导地位。

---

### Benchmarking National Water Model Performance for Hydrologic Extremes Using Basin Attributes and Hydrologic Signatures

**作者**: Md. Shahabul Alam, Sifan A. Koriche, Ryan Johnson, Savalan Naser Neisary, Pushpendra Raghav, Briton Tebbey et al.

**期刊**: *JAWRA Journal of the American Water Resources Association* · **DOI**: [10.1111/1752-1688.70180](https://doi.org/10.1111/1752-1688.70180) · **引用次数**: 0

**匹配主题**: hydrologic model, streamflow
{: .label .label-green }

> 近年来水文极值事件的增加使可靠的大尺度水文预测需求更为迫切。本研究考察了美国国家水模型（NWM v3.0）在CONUS多水文气候区洪旱事件中的表现，主要采用Kling-Gupta效率（KGE）结合流域属性分层评估。结果表明NWM在灌溉面积比例高和强季节性积雪融化特征突出的流域性能下降最为显著，明确了陆面过程改进的优先区域。

---

### From snowdepth to streamflow: reducing snowfall uncertainty in Alpine headwaters with Sentinel-1-based snowdepth retrievals

**作者**: Shima Azimi, Manuela Girotto, Riccardo Rigon, Gaia Roati, Silvia Barbetta, Christian Massari

**期刊**: *The Cryosphere* · **DOI**: [10.5194/tc-20-7237-2026](https://doi.org/10.5194/tc-20-7237-2026) · **引用次数**: 2

**匹配主题**: streamflow
{: .label .label-green }

> 高海拔地区降水站点稀疏，导致山区水文模型的降雪强迫存在大量不确定性。以往Sentinel-1积雪深度反演的同化研究多侧重更新积雪状态；本研究探索了将这些观测同化至水文模型积雪模块，以直接约束降雪强迫本身，通过改进降水相态划分来降低阿尔卑斯数据稀缺源区的径流预报偏差。

---

### Response characterization of cosmic-ray neutron sensors in neutron metrology reference fields

**作者**: M. A. Millán-Callado, Roberto Méndez Villafañe, Buthaina Abdalla Suleiman Adam, Pavol Blahušiak, Augusto Di Chicco, M. Dietz et al.

**期刊**: *Hydrology and Earth System Sciences* · **DOI**: [10.5194/hess-30-7505-2026](https://doi.org/10.5194/hess-30-7505-2026) · **引用次数**: 2

**匹配主题**: hydrology
{: .label .label-green }

> 土壤水分作为基本气候变量（ECV）受到世界气象组织认可，在调节蒸散发、地下水补给和地表径流等陆气相互作用中发挥关键作用。本研究在中子计量标准场对宇宙射线中子传感器（CRNS）进行系统标定，提供了传感器响应随土壤水分、大气压和生物量变化的标定曲线和不确定性估计，直接支持CRNS监测网络的部署应用。

---

### Multi-Sensor Evidence of Mountain-to-Basin Aquifer Connectivity from Seasonal Hydrologic Dynamics

**作者**: Susanna Werth, Manoochehr Shirzaei, Grace Carlson, Roland Bürgmann

**期刊**: *Hydrology and Earth System Sciences* · **DOI**: [10.5194/hess-30-7625-2026](https://doi.org/10.5194/hess-30-7625-2026) · **引用次数**: 1

**匹配主题**: hydrologic model
{: .label .label-green }

> 山地系统为相邻低地盆地提供重要淡水资源，但山区储水与深层盆地含水层之间的水力连接机制仍知之甚少。本研究采用整合InSAR地表沉降、GNSS位移和重力数据的多传感器方法，推断内华达山脉融雪向中央谷地深层含水层的季节性水力连通，提供了首次区域尺度山区块状补给（MBR）时序与量级约束。

---

### Downscaling dekadal WaPOR actual evapotranspiration from 300 to 20 m for irrigation monitoring

**作者**: Zolo Kiala, Petra Schmitter, Mariangel Garcia Andarcia

**期刊**: *Remote Sensing in Ecology and Conservation* · **DOI**: [10.1007/s43832-026-00470-8](https://doi.org/10.1007/s43832-026-00470-8) · **引用次数**: 1

**匹配主题**: irrigation
{: .label .label-green }

> 灌溉农业消耗全球约70%的淡水资源，但在破碎化的小农体系中，田块尺度消耗性用水的监测仍面临挑战。本研究将WaPOR旬尺度300米实际蒸散发产品降尺度至20米，采用经撒哈拉以南非洲涡度相关通量塔验证的空间分解方法，为小农灌溉计划的运行级水资源利用效率监测提供支撑。

---

## 统计信息

| 指标 | 数量 |
|:-----|-----:|
| 检索数据库数 | 2 |
| 检索主题数 | 16 |
| 获取论文总数 | 1,267 |
| 去重及屏蔽后 | 1,116 |
| LLM相关性筛选后 | 32 |
| 被拒绝（不相关） | 1,084 |

### 各期刊论文数

| 期刊 | 论文数 |
|:-----|------:|
| Hydrology and Earth System Sciences | 7 |
| Environmental Modelling & Software | 2 |
| Journal of Hydrology | 2 |
| Environmental Research Letters | 2 |
| Journal of Water and Climate Change | 2 |
| Journal of Geophysical Research | 2 |
| Communications Earth & Environment | 1 |
| PLOS Water | 1 |
| Climatic Change | 1 |
| Hydrological Sciences Journal | 1 |
| Fundamental Research | 1 |
| Journal of Water and Streams Management | 1 |
| Journal of Hydrology: Regional Studies | 1 |
| Hydrogeology Journal | 1 |
| JAWRA | 1 |
| Earth System Science Data | 1 |
| The Cryosphere | 1 |
| Journal of Advances in Modeling Earth Systems | 1 |
| Quarterly Journal of the Royal Meteorological Society | 1 |
| Journal of Hydrologic Engineering | 1 |
| Remote Sensing in Ecology and Conservation | 1 |
| Emerging Science Journal | 1 |

## 筛选标准

**主题关键词**: hydrology, hydrologic model, river, runoff, streamflow, reservoir, water management, flood, drought, seasonal, land surface model, climate change, hydropower, surface water, irrigation, earth system model

**检索数据库**: Semantic Scholar, OpenAlex

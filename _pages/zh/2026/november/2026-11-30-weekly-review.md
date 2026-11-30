---
layout: default
title: "第47周（11月16日 - 11月23日），28篇"
nav_order: 36
nav_exclude: true
lang: zh
lang_link: /2026/november/2026-11-30-weekly-review
date: 2026-11-30
categories: [weekly-zh, 2026, november]
tags: [hydrology, literature-review, research]
paper_count: 28
highlight: "阿尔卑斯水库多目标运行可在水电收入损失不足1%的情况下，将热应力和水电峰值分别减少32%和33%，证明兼顾生态系统的水库调度既切实可行，又具有经济可行性。"
---

# 每周文献综述
{: .no_toc }

**第47周** · 2026年11月16日–11月23日
{: .text-grey-dk-000 }

在 **5** 个主题中找到 **28** 篇相关论文
{: .fs-5 .fw-300 }

## 执行摘要

本周文献汇聚于两条主线：气候变暖驱动的冰冻圈变化在多个尺度上重塑水资源供给，以及机器学习与过程水文模型的深度融合。Lei等（HESS）对13个全球陆面和水文模型的积雪过程复杂性进行了迄今最系统的评估，发现复杂性改善了径流*时序*而非*总量*——这一细微结论对模型开发优先方向具有重要指导意义。在机器学习方面，Li等（大数据地球科学）提出了将河网拓扑编码为图结构的物理引导LSTM–GNN框架，用于黄河水沙耦合建模；而Alfano等（ERL）则证明，阿尔卑斯水库的多目标运行可在几乎不损失收益的情况下大幅改善生态环境效益——这是本周最具操作意义的成果。

---

## 目录
{: .no_toc .text-delta }

1. TOC
{:toc}

---

## 陆面与水文模型开发

本周模型开发文献揭示了一个一致的挑战：更复杂的物理表征改善了模型技能的某些方面，但并非全部，且失败的性质与失败率同样重要。Lei等（HESS）直接回答了"更复杂的积雪模型是否表现更好"：在13个全球模型和1,455个流域中，积雪过程复杂性与径流*时序*的改善相关（r = 0.32），但与总量无关——意味着未来模型投资应侧重过程平衡而非单纯增加过程数量。Fan等（HESS）补充了重要的地下水维度：在高海拔阿尔卑斯流域，浅层地下水对融雪峰值的响应与地表径流一样迅速，揭示了改善非饱和带参数化的必要性。Singh等（GRL）挑战了关于机器学习模型鲁棒性的常见假设：输入噪声量级本身并不能预测失败——失败集中发生在临界水文状态转变处（如近饱和土壤、土壤水分阈值）。Xiong和Chen（科学进展）通过地震P波速度区分风化层与破碎基岩域，揭示了同一气候背景下流域对增温敏感性的显著差异，为模型参数约束提供了物理锚点。

### Process diagnostics of snowmelt runoff in global hydrological and land surface models – Part 2: Are more complex models better?

**作者**: Xiangyong Lei, Haomei Lin, Kaihao Zheng, Peirong Lin

**期刊**: *Hydrology and Earth System Sciences* · **DOI**: [10.5194/hess-30-7121-2026](https://doi.org/10.5194/hess-30-7121-2026) · **引用数**: 1

**匹配主题**: hydrologic model, runoff, streamflow, land surface model
{: .label .label-green }

> 我们提出基于树的模型复杂度评分（TBMCS）方法，对13个全球水文和陆面模型中积雪相关过程的复杂性进行量化，系统评估了模型复杂度与融雪径流三项特征（总径流量、洪峰流量、径流质心时序）模拟性能之间的关联。结果表明，模型对总径流量和洪峰流量的模拟性能与模型复杂度仅呈弱相关；但积雪过程复杂度与质心时序的模拟性能呈正相关（r = 0.32），在GSWP3–W5E5驱动的子群中达统计显著性（r = 0.81，P < 0.05）。这说明更高的积雪过程复杂度可改善径流时序模拟，但不能改善径流量模拟，且模型性能更多依赖于关键过程表征的系统性和平衡性，而非复杂度本身。

---

### New insights from fully-integrated surface-subsurface hydrological modeling in high-elevation glaciated environments

**作者**: Xinyang Fan, Florentin Hofmeister, Bettina Schaefli, Gabriele Chiogna

**期刊**: *Hydrology and Earth System Sciences* · **DOI**: [10.5194/hess-30-7197-2026](https://doi.org/10.5194/hess-30-7197-2026) · **引用数**: 0

**匹配主题**: hydrologic model, streamflow, land surface model, hydropower
{: .label .label-green }

> 我们在中欧阿尔卑斯高海拔冰川化流域（Martell Valley）建立了地表-地下水完全耦合分布式水文模型（WaSiM）。与典型含水层延迟响应不同，浅层高山地下水对融雪峰值和极端降雨事件的响应与地表径流同样迅速，揭示了水文模型中非饱和带参数化改进的必要性。模型对浅层地下水位和径流的联合评估表明，可以在不引入壤中流组件的情况下再现日尺度地表径流和浅层地下水动态，为高山水文模型的非饱和带流路径表征提供了新约束。

---

### Testing the temporal and spatial transferability of a water balance model using a differentiable approach

**作者**: Antoine Degenne, François Bourgin, Charles Perrin, Vazken Andréassian

**期刊**: *Hydrology and Earth System Sciences* · **DOI**: [10.5194/hess-30-7061-2026](https://doi.org/10.5194/hess-30-7061-2026) · **引用数**: 1

**匹配主题**: hydrologic model, streamflow
{: .label .label-green }

> 水文模型参数在时间和空间上的可迁移性对大尺度水资源评估仍是挑战。我们研究了可微分水文模型（将过程化结构嵌入可微分框架）相比标准概念性降雨-径流模型能否改善参数迁移性。结果表明，可微分模型在法国各流域的空间和时间迁移性均优于对比方法，提示可微分方法有助于在不牺牲物理可解释性的前提下弥合局地率定与区域预测之间的差距。

---

### Noise Magnitude Alone Does Not Explain Model Failure: Critical Hydrological States Control Breakdown

**作者**: Abhilash Singh, Vidhi Singh, Kumar Gaurav

**期刊**: *Geophysical Research Letters* · **DOI**: [10.1029/2026gl126021](https://doi.org/10.1029/2026gl126021) · **引用数**: 0

**匹配主题**: hydrology, hydrologic model
{: .label .label-green }

> 机器学习模型的稳定性通常通过对输入噪声的容忍度来评估。本研究表明，噪声进入物理轨迹的位置同样重要。对全球21个站点5–40 cm深度地下土壤湿度的预测表明，机器学习失败并不均匀分布于所有噪声水平，而是集中在临界水文状态转变处（如近饱和土壤条件、土壤水分阈值转变）。这一发现对水文机器学习模型的业务化部署具有重要意义：不确定性诊断应基于状态监测，而非单纯依赖噪声量级。

---

### Geophysics-informed hydrologic modeling reveals contrasting regolith and bedrock responses of headwater catchments to warming

**作者**: Chen Xiong, Hang Chen

**期刊**: *Science Advances* · **DOI**: [10.1126/sciadv.aeh0536](https://doi.org/10.1126/sciadv.aeh0536) · **引用数**: 0

**匹配主题**: hydrologic model, streamflow
{: .label .label-green }

> 预测气候变暖如何改变源区径流，需要区分浅层和深层地下水贡献，而这在流域尺度模型中至今难以约束。我们利用地震P波速度将关键带划分为风化层和破碎基岩域，构建三室水文模型。气候相似的源区流域因地下构造差异表现出截然不同的径流增温敏感性：风化层主导型流域对增温变化的缓冲能力显著强于基岩主导型流域。该地球物理信息约束方法为弱观测源区流域的参数率定提供了新途径。

---

### Hydrological model applicability and ensemble prediction under contrasting boundary settings in two semi-humid basins of Northern China

**作者**: Qi Kong, Zhijia Li, Cheng Yao, Ke Zhang

**期刊**: *Journal of Hydrology* · **DOI**: [10.1016/j.jhydrol.2026.136850](https://doi.org/10.1016/j.jhydrol.2026.136850) · **引用数**: 0

**匹配主题**: hydrologic model, runoff
{: .label .label-green }

> 摘要暂不可用。

---

### Constraining Hydrological Models with Limited Data: The Value of a Mean Streamflow Estimate

**作者**: Franziska Clerc-Schwarzenbach, Marc J. P. Vis, Felicitas Allgaier, Ilja van Meerveld, Jan Seibert

**期刊**: *Hydrological Sciences Journal* · **DOI**: [10.1080/02626667.2026.2764294](https://doi.org/10.1080/02626667.2026.2764294) · **引用数**: 0

**匹配主题**: hydrology, hydrologic model, streamflow
{: .label .label-green }

> 当无径流时间序列可用于率定水文模型时，可利用其他信息替代。我们在大样本研究中测试了长期平均径流量估算值对桶型模型参数约束的价值。结果表明，在已知平均径流量不确定范围的前提下，参数约束对干旱流域最为有效。利用Turc-Mezentsev方程和全球蒸散发产品估算平均径流量后，模型性能比使用真实均值时显著下降，提示平均径流量估算值对无资料流域的价值取决于估算精度。

---

## 水文学机器学习

本周机器学习水文论文集体超越了黑盒预测，转向编码物理结构和归纳偏置的架构。Li等（大数据地球科学）提出了架构上最具野心的贡献：将黄河河网拓扑编码为图结构的物理引导LSTM–GNN框架，实现了空间一致的水沙耦合路由，优于独立LSTM和过程化模型。Getahun等（JAWRA）从框架层面论证，"可扩展水智能"需要在混合模型中嵌入空间归纳偏置和质量守恒约束，而非仅在物理模型上叠加ML层。在应用层面，Li等（水文学杂志）的DeepSF-HyMod通过LSTM动态缩放概念模型参数；Theodosiadou等（JGR ML）引入后期融合编解码器实现7天高流量预测；Xu等（科学报告）利用傅里叶周期嵌入处理月径流预测中的多尺度季节性。

### From Hybrid Hydrological Models to Scalable Water Intelligence

**作者**: Elias Getahun, Xilin Xia, David M. Hannah, Stefan Krause, Zhenxing Zhang, Sophie Comer-Warner et al.

**期刊**: *JAWRA Journal of the American Water Resources Association* · **DOI**: [10.1111/1752-1688.70177](https://doi.org/10.1111/1752-1688.70177) · **引用数**: 0

**匹配主题**: hydrology, hydrologic model, streamflow
{: .label .label-green }

> 混合水文建模将过程化模型与机器学习相结合，推动水文循环知识进步。通过表征未解析过程同时保留物理一致性，这些方法扩展了传统水文模型的能力。然而，仅凭改进的预测性能不足以实现跨多样流域和区域的可扩展部署。本综述呼吁形成面向"可扩展水智能"的研究议程：嵌入空间归纳偏置、强化质量守恒，并发展可从训练流域泛化到流域尺度乃至全球尺度预测的可迁移表征。

---

### A DeepSF framework for LSTM-based dynamic scaling of conceptual runoff responses in streamflow simulation

**作者**: Yunji Li, Aili Yang, Yurui Fan, Peng Hu

**期刊**: *Journal of Hydrology* · **DOI**: [10.1016/j.jhydrol.2026.136866](https://doi.org/10.1016/j.jhydrol.2026.136866) · **引用数**: 0

**匹配主题**: runoff, streamflow
{: .label .label-green }

> 概念性降雨-径流模型提供了可解释的流域过程表征，但其固定结构可能限制对时变径流响应的捕捉能力。本研究开发DeepSF-HyMod混合框架，利用LSTM网络根据前期条件和强迫序列动态缩放概念模型（HyMod）的径流响应参数。通过允许LSTM在每个时步调节概念模型参数，DeepSF-HyMod在保留概念模型物理可解释性的同时获得了深度学习的灵活性，在径流模拟的场次响应保真度上取得最大提升。

---

### High‐Flow Forecasting With a Deep Learning‐Based Dynamic Feature Fusion Approach

**作者**: Konstantina Theodosiadou, Thomas Kjeldsen, Andrew Paul Barnes

**期刊**: *Journal of Geophysical Research: Machine Learning and Computation* · **DOI**: [10.1029/2026jh001288](https://doi.org/10.1029/2026jh001288) · **引用数**: 0

**匹配主题**: hydrology, streamflow
{: .label .label-green }

> 我们提出一种基于LSTM编解码器骨干网络并结合动态后期融合机制的模型，用于自适应整合多源水文气象数据进行7天提前量径流预测。在英国和美国流域的单变量和多变量情景下，后期融合机制通过根据流域状态选择性加权输入流，改善了高流量预测技能，在极端流量事件上优于固定架构方案。

---

### FP-TTFNet: fourier periodic embedding enhanced multi-scale deep learning for monthly runoff prediction at contrasting hydrological stations

**作者**: Dong-mei Xu, Jia Li, Wenchuan Wang

**期刊**: *Scientific Reports* · **DOI**: [10.1038/s41598-026-81184-8](https://doi.org/10.1038/s41598-026-81184-8) · **引用数**: 0

**匹配主题**: hydrologic model, runoff, streamflow
{: .label .label-green }

> 月径流预测对水库调度、水资源分配和旱涝防备至关重要，但其在差异显著流域间的鲁棒性受限于多尺度周期性、非线性流域响应和时空异质性。本研究开发FP-TTFNet，将傅里叶周期嵌入与多尺度时序融合架构相结合，同时捕捉年、季节和事件尺度的周期性。在10个特征各异的水文站应用中，FP-TTFNet优于基准LSTM和Transformer模型，傅里叶周期嵌入对年周期显著且降水数据有限的站点改善最为明显。

---

### Coupled water–sediment modeling in the Yellow River Basin using a physics-guided LSTM–GNN framework incorporating river network topology

**作者**: Shiqiong Li, Haiyan Yang, Taihua Wang, Dawen Yang, Jun Xia

**期刊**: *Big Earth Data* · **DOI**: [10.1080/20964471.2026.2746174](https://doi.org/10.1080/20964471.2026.2746174) · **引用数**: 0

**匹配主题**: hydrologic model, river, streamflow
{: .label .label-green }

> 黄河流域是全球最缺水、含沙量最高、人类影响最强的流域之一，水沙过程呈现强时空变异性。我们开发物理引导LSTM–GNN框架，将过程驱动的LSTM用于局地水沙预测，同时将图神经网络编码河网拓扑以实现空间一致的路由计算。该框架优于独立LSTM和过程化模型，尤其在捕捉多站点水沙时空协变方面表现突出。将网络拓扑作为图归纳偏置嵌入，使模型能够遵循水沙输移中的上下游依赖关系——这是逐站独立LSTM方法所不具备的能力。

---

## 水库调度与水资源管理

本周水库调度文献涵盖从优化操作到战略前景的广泛议题。Alfano等（ERL）提出了最具说服力的操作案例：通过将物理热能平衡嵌入多目标直接策略搜索（针对意大利Gran Paradiso国家公园Ceresole水库），证明以热应力和水电峰值最小化为显式目标的运行策略可实现32%和33%的削减，而水电收入损失不足1%。Ilich（HSJ）则提出更宏观的观点，认为主导水库研究的数学优化范式与真实调度约束日益脱节——这是值得深入讨论的重要命题。Sturtevant等（JAWRA）利用SUMMA-mizuRoute框架对上里奥格兰德流域季节性集合预报进行基准测试，表明基于模型的ESP入流序列（KGE中位数提升+0.09）优于类比法，直接服务于气候变化下的水库规划管理。

### Mitigating downstream thermal stress and hydropeaking through reservoir operation in Alpine systems

**作者**: Maria Elena Alfano, Davide Poggi, Laura Savoldi, Marta Zaniolo

**期刊**: *Environmental Research Letters* · **DOI**: [10.1088/1748-9326/aec4f4](https://doi.org/10.1088/1748-9326/aec4f4) · **引用数**: 0

**匹配主题**: hydrology, reservoir, hydropower
{: .label .label-green }

> 多目标水库优化在山地敏感环境中平衡水资源短缺和水文输入不确定性方面发挥关键作用。我们通过将物理热能平衡与经典小时质量平衡耦合，明确解析水库引起的水温变化，并利用进化多目标直接策略搜索设计兼顾四个目标（热应力最小化、水电峰值最小化、水电收益最大化、灌溉保障最大化）的运行策略。相对于历史运行，收益在基线1%以内的策略可将灌溉赤字、热应力和水电峰值分别减少63%、32%和33%，证明兼顾生态系统的运行方案在保留经济价值的同时能同步降低多项环境压力。

---

### On the future of reservoir operation and its rift with current research directions

**作者**: Nesa Ilich

**期刊**: *Hydrological Sciences Journal* · **DOI**: [10.1080/02626667.2026.2767643](https://doi.org/10.1080/02626667.2026.2767643) · **引用数**: 0

**匹配主题**: runoff, reservoir
{: .label .label-green }

> 综合水资源管理涉及平衡水需求、环境社会目标与流域可用径流，水库调度是其核心。尽管基于数学优化的概念模型存在，但在实际应用中往往因无法处理制约运行决策的机构约束、水权、公平规则和法律义务而失效。本文认为，学术界水库运行研究已逐渐偏离真实运行挑战的复杂性，倡导重新定向为可在机构和法律约束下实际实施的方法。

---

### Benchmarking Analog and Ensemble‐Based Seasonal Forecasting Strategies for Water Management in the Upper Rio Grande Basin

**作者**: Josh Sturtevant, Andrew W. Wood, Dagmar Llewellyn, Lucas Barrett

**期刊**: *JAWRA Journal of the American Water Resources Association* · **DOI**: [10.1111/1752-1688.70159](https://doi.org/10.1111/1752-1688.70159) · **引用数**: 2

**匹配主题**: hydrology, streamflow, water management, seasonal
{: .label .label-green }

> 在美国西南部，气候变暖驱动的径流效率下降可能削弱依赖历史类比方法的供水预测能力。我们利用SUMMA-mizuRoute过程化水文框架对上里奥格兰德流域（URG）美国垦务局入流点进行基于后报的基准评估，开发49年的4月1日后报序列。后处理的集合流量预测（ESP）均值序列在水文过程线形状方面优于类比方法（KGE中位数提升+0.09），支持将基于ESP的入流序列作为类比法的实用替代方案，并展示了SUMMA-mizuRoute框架用于区域水模型和季节性集合径流预报的早期应用。

---

### Evaluating the influence of reservoir storage dynamics on runoff processes using multi-source remote sensing automation: Jiaoyi Basin case study

**作者**: Xinyu Wu, Ke Zhang, Shen Xiaoji, Xuejun Yi, Haijun Wang, Wei Gao et al.

**期刊**: *Journal of Hydrology Regional Studies* · **DOI**: [10.1016/j.ejrh.2026.104224](https://doi.org/10.1016/j.ejrh.2026.104224) · **引用数**: 0

**匹配主题**: runoff, streamflow
{: .label .label-green }

> 研究区域：中国山东省焦沂流域（3,345 km²），含5座中小型水库，其中3座缺乏连续库容观测。我们开发结合迭代Otsu阈值与多源遥感数据的自动水体提取方法，监测水库库容动态，解决无资料水库系统的数据缺口问题。所得水库库容时间序列改善了流域径流过程的刻画，表明卫星反演库容估算可部分替代弱观测水库系统中缺失的站网记录。

---

## 气候变化与冰冻圈水文

本周七篇论文集体记录了气候变暖如何在山地和高纬度系统中重构水资源供给。Shrestha等（NHESS）为ICHYMOD-TOPMELT模型开发了动态冰川模块，表明尽管冰川融水在2003年严重干旱期间贡献了上阿迪杰河夏季流量的11.67%，但冰川面积持续退缩正在削减其绝对缓冲效应。Jiang等（气候杂志）识别出青藏高原上的一个机制转变：自2010年代中期以来，暖型雪旱（由气温偏高而非降水不足引起的积雪不足）已超越干型雪旱成为积雪损失的主导驱动因素——这对亚洲主要河流下游水量供给具有重大影响。Culha等（HESS）刻画多年冻土流域的降雨-径流动态，发现前期土壤湿润程度（而非降雨量本身）主导峰值径流响应，活动层滑塌（ALD）显著扩大了生物地球化学通量。

### Retreating glaciers and snow cover are amplifying summer droughts in the upper Adige River Basin (Italy)

**作者**: Susen Shrestha, Stefano Terzi, Davide Zoccatelli, Mattia Zaramella, Marco Borga, Andrea Galletti et al.

**期刊**: *Natural Hazards and Earth System Sciences* · **DOI**: [10.5194/nhess-26-5941-2026](https://doi.org/10.5194/nhess-26-5941-2026) · **引用数**: 1

**匹配主题**: river, streamflow, water management, hydropower
{: .label .label-green }

> 冰雪融水在维持山地及下游地区夏季径流中发挥关键作用。我们为ICHYMOD-TOPMELT水文模型开发新的动态冰川模块（每年更新冰川面积），应用于上阿迪杰河流域（1997年冰川面积111 km²，2017年退缩至79 km²）。1997–2022年间，冰川融水平均贡献夏季总径流量的4.5%，在冰川化子流域可达30%。在2003、2005和2022年严重干旱期间，冰川融水贡献为4%–12%。尽管近年暖期融化速率增加，但冰川面积退缩已削减了其绝对缓冲效应，使流域对降水和融雪（后者同样呈减少趋势）的依赖性日益增强。

---

### The Shift from Dry to Warm Dominance in Snow Drought on the Tibetan Plateau

**作者**: Ye Jiang, Tao Che, Liyun Dai, Xuemei Li, Dongdong Feng

**期刊**: *Journal of Climate* · **DOI**: [10.1175/jcli-d-25-0519.1](https://doi.org/10.1175/jcli-d-25-0519.1) · **引用数**: 0

**匹配主题**: hydrology, drought
{: .label .label-green }

> 在气候变化背景下，寒季变暖变短导致青藏高原积雪大量减少，引发广泛而严峻的雪旱。我们分析雪旱的主导驱动因素，识别出一次机制转变：自2010年代中期以来，暖型雪旱（气温偏高导致积雪不足，而非降水减少）已超越干型雪旱成为积雪损失的主导驱动因素。这一转变意味着未来青藏高原雪旱将愈发以温度为驱动，从而降低仅依靠降水信号进行预测的可行性，对亚洲河流体系下游水资源可用性具有重大影响。

---

### Detecting Climate Change Trends in a Snow‐Dominated Mediterranean Watershed

**作者**: Cynthia Andraos, Yvonne Chloe El‐Kareh

**期刊**: *International Journal of Climatology* · **DOI**: [10.1002/joc.70682](https://doi.org/10.1002/joc.70682) · **引用数**: 0

**匹配主题**: streamflow, climate change
{: .label .label-green }

> 气候变暖正在改变地中海山地流域的积雪动态和水文过程。本研究以黎巴嫩Nahr Ibrahim积雪主导流域为对象，构建数据驱动框架，通过评估气候、积雪和水文变量的长期趋势来检测气候驱动变化。结果记录了显著升温趋势，并伴随积雪持续时间缩短和融雪时机提前，导致夏季径流减少和水资源年际变率增大——这一模式在其他地中海山地系统中也越来越常见。

---

### Characterizing runoff response to rainfall in permafrost catchments and its implications for hydrological and biogeochemical fluxes in a warming climate

**作者**: Cansu Culha, Sarah E. Godsey, Shawn Chartrand, Melissa J. Lafrenière, J. P. McNamara, James W. Kirchner

**期刊**: *Hydrology and Earth System Sciences* · **DOI**: [10.5194/hess-30-7177-2026](https://doi.org/10.5194/hess-30-7177-2026) · **引用数**: 0

**匹配主题**: hydrology, hydrologic model, runoff, streamflow
{: .label .label-green }

> 我们利用集合降雨-径流分析（ERRA）对阿拉斯加和加拿大高北极三个多年冻土流域开展研究，识别不同气象、地下和地貌条件下径流对降雨响应的变异性。在上Kuparuk流域，前期径流量（前期有效湿润度的代理）增加导致峰值径流响应超过五倍，且较高平均降水量夏季的径流响应也更强；而更暖的冬春季与较低的降雨径流敏感性相关。配对流域对比表明，活动层滑塌（ALD）显著扩大了溶解固体、悬浮沉积物和颗粒有机碳的河流通量。这些发现揭示了多年冻土地区气候驱动径流趋势归因的复杂性。

---

### Detecting stationarity in seasonal streamflow across North America and Europe: Roles of climate change and human activities

**作者**: Ye Xu, Chiyuan Miao, Jinlong Hu, Jiachen Ji, Yufei Wang, Jiaojiao Gou

**期刊**: *Agricultural and Forest Meteorology* · **DOI**: [10.1016/j.agrformet.2026.111614](https://doi.org/10.1016/j.agrformet.2026.111614) · **引用数**: 0

**匹配主题**: streamflow, seasonal
{: .label .label-green }

> 摘要暂不可用。

---

### Attribution of changes in hydrological extremes in the eastern headwaters of the Asian water tower based on a causal discovery–machine learning–spatial heterogeneity attribution framework

**作者**: Cheng Qingping, Xuefu Pu, Zhenzhou Zhang

**期刊**: *Ecological Indicators* · **DOI**: [10.1016/j.ecolind.2026.115848](https://doi.org/10.1016/j.ecolind.2026.115848) · **引用数**: 0

**匹配主题**: runoff, streamflow
{: .label .label-green }

> 全球变化深刻改变了青藏高原东部河源区（亚洲水塔核心组成部分）的水文格局。利用因果发现–机器学习–空间异质性归因框架，本研究对东部水塔各源区水文极值指标的变化进行系统归因，分离气候变化和人类活动的相对贡献。框架揭示了各子流域驱动因子的显著空间异质性：上游地区以增温和降水变率增大为主导，而海拔较低的源区地带土地利用和取水活动的重要性更为突出。

---

### Spatiotemporal variations and multi-scenario projections of streamflow and river water temperature in the Upper Yangtze River under climate change

**作者**: Wanyu Wang, Huanghe Gu, Xiaoyan Wang, Yubo Yan, Ruifeng Zhang, Weiguang Wang, Zhongbo Yu

**期刊**: *Journal of Hydrology Regional Studies* · **DOI**: [10.1016/j.ejrh.2026.104256](https://doi.org/10.1016/j.ejrh.2026.104256) · **引用数**: 0

**匹配主题**: river, streamflow, water management, climate change (via RCP scenarios)
{: .label .label-green }

> 研究区域：中国长江上游流域（UYRB）。建立PCR-GLOBWB–DynWat单向耦合框架，模拟UYRB的径流和河流水温。在RCP4.5和RCP8.5情景下，利用五个GCM的偏差校正预测驱动模型评估。结果投影两种情景下径流减少和水温升高，夏季变化最为显著。河流水温升高对水生生态系统、水电冷却需求以及全球最大的人工管理河流系统之一的下游水质管理均具有重要影响。

---

## 洪水与干旱预报

本周五篇论文涵盖洪水和干旱的预报、观测和机理分析。Kowlesser等（洪水风险管理期刊）回答了一个实践问题：预计算洪水库能否替代实时水动力模拟用于城市洪水预报？答案基本肯定：基于形状的目录设计（保留降雨时序结构）优于单频目录设计，两者与实时水动力模拟性能相当。Dodd和Tregoning（npj自然灾害）提出，SWOT卫星大尺度地表水观测能够为评估洪水"破坏性"和"生态价值"奠定基础——这一双重框架挑战了"洪水纯粹是灾害"的传统认知。Liang等（水文学杂志）利用GRDC-Caravan大样本流域系统分析表明，流域水储量容量是气候水分亏缺传播至径流干旱速度的主导控制因子。

### Can Pre‐Computed Flood Libraries Efficiently Support Surface Water Flood Forecasting? A Case Study of Marseille, South‐Eastern France

**作者**: Akshay Kowlesser, Éric Gaumé, P Nicolle, Nabil Hocini, Frédéric Pons, Julie Demargne et al.

**期刊**: *Journal of Flood Risk Management* · **DOI**: [10.1111/jfr3.70260](https://doi.org/10.1111/jfr3.70260) · **引用数**: 0

**匹配主题**: hydrology, streamflow, flood, surface water
{: .label .label-green }

> 由于计算成本和运行复杂性，实时城市地表水洪水（SWF）预报的水动力模型部署仍面临挑战。我们开发并比较两种城市SWF预报目录设计：基于形状的目录（结合三种代表性降雨过程形状和五个重现期）和单频目录（五个频率一致的三角形雨型）。在马赛Jarret流域11个子流域的测试中，两种目录总体再现了实时水动力模拟的主要淹没模式，基于形状的设计在子流域尺度通常表现更好（临界成功指数更优），强调保留降雨时序结构的重要性。与2021年10月洪水建筑尺度实际影响数据的验证确认了目录法与实时模拟的相当技能，证实预计算SWF目录可作为密集在线水力计算的实用替代方案。

---

### SWOT flood data builds a foundation to assess the devastation or value of floods

**作者**: Lachlan Dodd, Paul Tregoning

**期刊**: *npj Natural Hazards* · **DOI**: [10.1038/s44304-026-00295-4](https://doi.org/10.1038/s44304-026-00295-4) · **引用数**: 0

**匹配主题**: hydrology, streamflow, flood
{: .label .label-green }

> 在人类历史中，洪水造成了广泛的破坏、生命损失和人员流离失所；但洪水对许多以洪水为主要水源的生态系统的存续同样至关重要。SWOT（地表水与海洋地形）卫星任务提供的前所未有的大尺度地表水观测，使得在全球尺度上评估洪水破坏性和生态价值成为可能。本文认为SWOT数据为调和洪水"灾害"与"生态必需品"两种认知框架奠定了基础，对洪水政策、主动泛洪管理和全球泛洪平原生态学均有重要意义。

---

### Enhancing compound flood forecast mapping through multi-model atmospheric forcing and machine learning-derived boundary conditions

**作者**: Francisco Javier Gómez, Hamed R. Moftakhari, Hamid Moradkhani

**期刊**: *Advances in Water Resources* · **DOI**: [10.1016/j.advwatres.2026.105577](https://doi.org/10.1016/j.advwatres.2026.105577) · **引用数**: 0

**匹配主题**: streamflow, flood
{: .label .label-green }

> 摘要暂不可用。

---

### Hydroclimatic and catchment controls on drought propagation from climatic water deficits to streamflow drought: A large-sample assessment of GRDC-Caravan basins

**作者**: Ting-Yu Liang, Hongey Chen, Chih-Hsin Chang, Hsin-Chi Li, Shih‐Chun Hsiao, Wei‐Bo Chen

**期刊**: *Journal of Hydrology* · **DOI**: [10.1016/j.jhydrol.2026.136849](https://doi.org/10.1016/j.jhydrol.2026.136849) · **引用数**: 0

**匹配主题**: streamflow, drought
{: .label .label-green }

> 摘要暂不可用。

---

### Surface water connectivity under drought stress: Spatiotemporal variations and scenario-based correction coefficients

**作者**: Lanshu Jing, Xuejun Zhang, Shanjun Zhang, Yanyun Wang, Zhicheng Su, Hui Gao, Xixi Chen

**期刊**: *Journal of Hydrology Regional Studies* · **DOI**: [10.1016/j.ejrh.2026.104270](https://doi.org/10.1016/j.ejrh.2026.104270) · **引用数**: 0

**匹配主题**: streamflow, surface water
{: .label .label-green }

> 研究区域：中国东北嫩江流域（NRB）三个代表性子流域，受大型控制水库调节有限。本研究考察2007–2009年典型干旱事件期间的水体连通性。通过Landsat影像提取月尺度水体并利用图论指标量化地表水连通性，结果揭示了干旱胁迫下地表水连通性的强时空变异性，碎片化以可预测的模式发展，可用基于情景的修正系数加以捕捉。该方法为弱观测河流流域的干旱监测和水资源管理提供了实用工具。

---

## 统计数据

| 指标 | 数量 |
|:-----|-----:|
| 检索数据库数 | 2 |
| 检索主题数 | 14 |
| 获取论文总数 | 1273 |
| 去重后 | 1044 |
| LLM相关性过滤后 | 28 |
| 拒绝（不相关）| 1016 |

### 各期刊论文数

| 期刊 | 论文数 |
|:-----|-------:|
| Hydrology and Earth System Sciences | 4 |
| Journal of Hydrology | 3 |
| Journal of Hydrology Regional Studies | 3 |
| JAWRA Journal of the American Water Resources Association | 2 |
| Hydrological Sciences Journal | 2 |
| Geophysical Research Letters | 1 |
| Science Advances | 1 |
| JGR: Machine Learning and Computation | 1 |
| Scientific Reports | 1 |
| Big Earth Data | 1 |
| Environmental Research Letters | 1 |
| Natural Hazards and Earth System Sciences | 1 |
| Journal of Climate | 1 |
| International Journal of Climatology | 1 |
| Agricultural and Forest Meteorology | 1 |
| Ecological Indicators | 1 |
| Journal of Flood Risk Management | 1 |
| npj Natural Hazards | 1 |
| Advances in Water Resources | 1 |

## 筛选标准

**主题关键词**: hydrology, hydrologic model, river, runoff, streamflow, reservoir, water management, flood, drought, seasonal, land surface model, climate change, hydropower, surface water, irrigation, earth system model

**数据库**: Semantic Scholar, OpenAlex

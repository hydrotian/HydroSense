---
layout: default
title: "第48周（11月23日 - 11月30日），22篇"
nav_order: 33
nav_exclude: true
lang: zh
lang_link: /2026/december/2026-12-07-weekly-review
date: 2026-12-07
categories: [weekly-zh, 2026, december]
tags: [hydrology, literature-review, research]
paper_count: 22
highlight: "Science记录了自1991年以来全球最大规模的径流量和地表水储量同步下降，2023-2024年创纪录升温期间南美洲贡献了70%的信号。"
---

# 每周文献综述
{: .no_toc }

**第48周** · 2026年11月23日–11月30日
{: .text-grey-dk-000 }

**22** 篇相关论文，覆盖 **6** 个主题
{: .fs-5 .fw-300 }

## 执行摘要

11月23–30日这一周带来了全球水文学的里程碑式成果：Zhang等（Science）记录了2023–2024年创纪录升温期间全球径流量和地表水储量的突然同步下降——自1991年以来最大幅度的减少——由复合厄尔尼诺和热带变暖共同驱动，南美洲贡献了超过70%的全球信号。在模型方面，Bogenschutz等（GMD）展示了E3SM单柱和对流允许配置中的完全交互式陆地-大气耦合，而Rodell等（JHM）提供了GLDAS多模型数据系统的最新综述，该系统现已运行近25年。大尺度洪水演算的神经算子方法继续成熟，GRL关于River-GFNO的论文显示在大陆尺度上比Muskingum-Cunge快25–155倍。

---

## 目录
{: .no_toc .text-delta }

1. TOC
{:toc}

---

## 地球系统与陆面模型

本周地球系统和陆面模型领域有三项重要贡献。Bogenschutz等针对E3SM过程研究的一个长期局限：单柱和双周期对流允许运行历史上使用规定的地表通量，使大气与真实的陆地反馈脱耦。他们的新工作流程在E3SM-SCM和DP-SCREAM中实现了完全耦合的ELM-ELM陆地模拟，显示交互式陆地以规定通量无法复现的方式改变边界层发展、低云量和降水日循环。Rodell等及时综述了GLDAS——其2.0版套件现在涵盖三种陆面模型（Noah、VIC、CLSM）、三种强迫数据集和近全球0.25°及1°输出——使其成为业务和研究水文学中使用最广泛的多模型陆地数据产品之一。Modiri等用对比研究完成了这三篇：在数据丰富（欧洲）和数据匮乏（非洲）的流域中，高分辨率地球观测产品在哪里真正改善了1公里径流模拟：卫星降水作为强迫和标定目标显示出可变但通常是正面的影响，而基于地球观测的蒸散发对地下参数标定更可靠。

### Assessing the Added Value of Earth Observations for Multi-Model Kilometer-Scale Hydrological Modeling Across Contrasting Basins

**作者**: Ehsan Modiri, Oldřich Rakovec, Pallav Kumar Shrestha, Almudena García-García, Leandro Avila, Katie R. Blackford et al.

**期刊**: *Water Resources Research* · **DOI**: [10.1029/2025wr042446](https://doi.org/10.1029/2025wr042446) · **引用数**: 3

**匹配主题**: hydrology, hydrologic model, streamflow, land surface model, earth system model
{: .label .label-green }

> 地球观测（EO）产品提供了关键水循环过程的时空详细信息，但其对水文和陆面模型模拟的改善价值仍不确定。在此，我们评估了高分辨率地球观测数据在欧洲和非洲不同水文气候和数据密度条件下1公里分辨率日径流模拟中的作用，使用多达五种模型结构。我们探索了两条互补路径：用基于地球观测的降水替代常规气象强迫，以及用基于地球观测的蒸散发作为标定目标。

---

### Interactive Land in E3SM Process-Level Models: Impacts of Land–Atmosphere Coupling in SCM and DP-SCREAM

**作者**: Peter Bogenschutz, Yunyan Zhang, Hsi-Yen Ma, Cheng Tao, Shaocheng Xie

**期刊**: *Geoscientific Model Development* · **DOI**: [10.5194/gmd-19-11351-2026](https://doi.org/10.5194/gmd-19-11351-2026) · **引用数**: 0

**匹配主题**: land surface model, earth system model
{: .label .label-green }

> 过程级建模是诊断和改进地球系统模型大气参数化的核心，但大陆单柱和对流允许过程配置通常使用规定的地表通量运行，限制了真实性和与完全耦合全球模拟的一致性。在此，我们开发、记录并演示了一个可重复的工作流程，以在E3SM单柱模型（E3SM SCM）和SCREAM双周期配置（DP-SCREAM）中实现完全交互式陆地-大气耦合。该方法利用多年离线强迫的E3SM/ELM模拟来规定时变陆地状态，然后用作交互式陆地-大气积分的初始条件。

---

### Overview of Global Land Data Assimilation System Datasets and Ongoing Development

**作者**: M. Rodell, Hiroko Kato Beaudoing, S.V. Kumar, B. Li, Kristi R. Arsenault, A. Getirana et al.

**期刊**: *Journal of Hydrometeorology* · **DOI**: [10.1175/jhm-d-26-0052.1](https://doi.org/10.1175/jhm-d-26-0052.1) · **引用数**: 0

**匹配主题**: land surface model, earth system model
{: .label .label-green }

> 全球陆地数据同化系统（GLDAS）自2002年第1版开始提供数据以来已显著演进。以陆地信息系统（LIS）软件为基础，GLDAS 2.0版目前包含三种陆面模型和三套不同强迫数据，生成接近全球（60°S–90°N）0.25°和1.0°分辨率输出网格。GRACE和GRACE-FO陆地水储量数据同化包含在其中一个模拟中。由径流演算得出的地表水动态变量现也包含在内。

---

## 神经算子与机器学习用于洪水演算和径流预测

本周机器学习代理和神经算子方法在大尺度水文预测方面继续进步，涵盖大陆洪水演算、空间显式淹没建模、数据同化以及青藏高原图网络预报四篇论文。Shen等（GRL）的River-GFNO论文是本周该主题的方法亮点：通过将Muskingum-Cunge演算重新表述为并行求解的线性谱域混合，他们在密西西比河流域实现了比经典MC演算快25–155倍的速度，同时保持NSE > 0.99——这可能成为实时大陆尺度预警系统和可微混合训练的推动力。Behroozi等（HESS）在淹没尺度采取了互补方法，开发了多分辨率深度学习框架，同时捕获流域尺度波传播和细尺度淹没边界，而不牺牲物理一致性。Rezaei Aderyani等（WRR）的进化粒子滤波方法表明，将进化性采样与过程模型（mHM）结合显著提高了径流预测技能，特别是对极端事件。Zhao等（JoH）针对青藏高原树状河流演算的独特挑战，在多尺度图U-Net内将有向HydroBASINS演算图与基于Granger筛选的大气依赖图耦合，在2014–2020年评估中多个陆面变量3天预报R²超过0.90。

### Continental-Scale Dynamic Flood Routing via Graph Fourier Neural Operator

**作者**: Chaopeng Shen, Wencong Yang, Haoyu Ji

**期刊**: *Geophysical Research Letters* · **DOI**: [10.1029/2026gl124623](https://doi.org/10.1029/2026gl124623) · **引用数**: 0

**匹配主题**: flood
{: .label .label-green }

（亦见2026-11-25日刊采集）

> 对大型河网进行精确及时的洪水预报需要快速演算。Muskingum-Cunge（MC）演算能捕获非线性洪水动力学，但其顺序时步会给近实时预警和混合训练带来障碍。我们提出River-GFNO，一种图结构、时空解耦的代理模型，将MC近似为线性区间的学习混合，每个区间在谱域并行求解。时间卷积神经网络根据演算流量大小混合区间，捕获流量依赖的波速。River-GFNO在包含1,170个分段的密西西比河流域网络上实现比MC演算快25–155倍的速度，同时保持NSE = 0.995。

---

### Physically Anchored Multi-Resolution Neural Operator Framework for Flood Inundation Prediction

**作者**: Abdolmehdi Behroozi, Kathryn Lawson, Chaopeng Shen

**期刊**: *Hydrology and Earth System Sciences* · **DOI**: [10.5194/hess-30-7345-2026](https://doi.org/10.5194/hess-30-7345-2026) · **引用数**: 1

**匹配主题**: flood
{: .label .label-green }

> 使用高分辨率水动力模拟进行精确洪水淹没建模计算需求大，限制了其在大尺度分析和快速情景评估中的使用。尽管已开发了机器学习代理模型，但许多模型难以在保持物理意义行为的同时在空间尺度上再现洪水动力学的完整时空演变。本研究提出了一个多分辨率深度学习框架，用于快速浅水方程仿真，同时捕获流域尺度波传播和细尺度淹没边界。

---

### Evolutionary Particle Filter Data Assimilation With a Complex Process-Based Hydrologic Model for Enhancing Streamflow Prediction

**作者**: Fatemeh Rezaei Aderyani, M. Farahani, A. Wood, N. Mizukami, H. Moradkhani

**期刊**: *Water Resources Research* · **DOI**: [10.1029/2026wr043970](https://doi.org/10.1029/2026wr043970) · **引用数**: 0

**匹配主题**: hydrologic model, streamflow
{: .label .label-green }

> 精确的径流预测对水资源管理、洪水预报应用和气候适应策略至关重要。基于物理的水文模型提供了过程理解和空间可转移性，但模型结构、初始条件、参数值和气象输入的不确定性限制了预测可靠性。本研究开发并评估了一种将进化粒子滤波（EPF）与中尺度水文模型（mHM）相结合的数据同化方法，特别对极端事件展示了改进的径流预测技能。

---

### TP-HM: A Dual-Graph Framework for Hydroclimatic Forecasting over the Tibetan Plateau

**作者**: Chensong Zhao, Qihua Ke, Shutong Liu, Randongfang Wei, Jinqiang Wang, Jingwei Huang et al.

**期刊**: *Journal of Hydrology* · **DOI**: [10.1016/j.jhydrol.2026.136895](https://doi.org/10.1016/j.jhydrol.2026.136895) · **引用数**: 0

**匹配主题**: runoff
{: .label .label-green }

> 青藏高原的水文气候预报受到树状河流演算和非局地大气依赖的制约，这些在规则网格模型中表示不佳。青藏高原水圈模型（TP-HM）将有向HydroBASINS河流演算图与多尺度图U-Net内基于Granger筛选的滞后依赖图耦合。使用15天输入窗口，TP-HM在10,159个九级子流域预测32个再分析一致的水文气候变量，3天预报水平面，在2014–2020年评估中多个持久陆面变量R²超过0.90。

---

## 多尺度干旱动力学

本周四篇论文从包气带力学到全球地表水等不同尺度共同描绘了干旱传播、归因和影响的详细图景。Zhang等（Science）的论文影响最为广泛：利用150个主要河流盆地和超过120万个卫星监测水体，他们表明2023–2024年创纪录升温期引发了自1991年以来全球尺度最大的径流量和地表水储量同步下降，这不仅仅由温度驱动，而是由复合厄尔尼诺加上热带北大西洋变暖共同抑制了南美洲及以外地区的降水。在另一端，Yuan等（GRL）使用耦合的非饱和-饱和流模型表明地下水干旱传播受包气带储存-传输权衡控制：更厚的包气带增加干旱持续时间和恢复时间，而更高的水力传导率缩短持续性并增加事件频率——这解释了气象干旱和地下水干旱之间常观测到的3–12个月滞后。Keune等（NatComm）对全球20个最重要水塔采用水分追踪方法，发现干旱期间局部水分循环——源自水塔本身的降水比例——随着大尺度大气水分供应下降而显著增加，部分补偿但最终无法抵消降水亏缺。Wang等（ERL）提供了SSP1-2.6、SSP2-4.5和SSP5-8.5情景下的全球多模型干旱预估框架，表明非平稳阈值与经典静态方法相比，大幅修正了预估干旱频率的量级和地理格局。

### Abrupt Surface Water Decline during 2023–2024 Record Warming

**作者**: Yongqiang Zhang, Xian Wang, Jun Xia, Congcong Li, X. Li, Zhenwu Xu et al.

**期刊**: *Science* · **DOI**: [10.1126/science.aei2575](https://doi.org/10.1126/science.aei2575) · **引用数**: 1

**匹配主题**: hydrology, streamflow, surface water
{: .label .label-green }

> 全球变暖预计将加速水文循环，但其对陆地水资源可用性的影响尚不确定。利用150个主要盆地的同化径流观测和超过120万个水体的卫星数据，我们揭示了2023–2024年创纪录升温期间全球尺度径流量和地表水储量的同步下降，这是自1991年以来最大幅度的减少。南美洲贡献了70.4±4.2%的全球径流下降。这次突然的枯竭由复合海洋-大气强迫驱动，同时发生的厄尔尼诺和热带北大西洋变暖共同抑制了美洲及以外地区的降水。

---

### Increased Moisture Recycling over the World's Water Towers during Droughts

**作者**: Jessica Keune, Manuela I. Brunner, Akash Koppa

**期刊**: *Nature Communications* · **DOI**: [10.1038/s41467-026-78573-y](https://doi.org/10.1038/s41467-026-78573-y) · **引用数**: 0

**匹配主题**: water management, drought
{: .label .label-green }

> 山区为全球约22%的人口提供淡水，但随着气候变暖，其冰川和积雪正在减少。因此，这些水塔上的降水变得越来越重要。在此，我们确定了全球20个最重要水塔的降水来源，并分析了干旱的局地和遥远驱动因素。使用受卫星观测约束的水分追踪框架，我们估算了水塔的自供水量，发现干旱期间随着大尺度大气供应下降，水分循环显著增加。

---

### Projection and Uncertainty Quantification of Global Hydrological Drought from a Non-Stationary Perspective

**作者**: Menghao Wang, Huan Wu, Youlong Xia

**期刊**: *Environmental Research Letters* · **DOI**: [10.1088/1748-9326/aec617](https://doi.org/10.1088/1748-9326/aec617) · **引用数**: 0

**匹配主题**: hydrologic model, drought
{: .label .label-green }

> 从非平稳角度对全球水文干旱进行全面预估和不确定性量化仍然有限。我们在解构-重塑框架内开发了时变阈值水平（TLvar）方法来评估非平稳水文干旱。我们将TLvar方法应用于由五种偏差校正的全球气候模型驱动的六种全球水文模型，涵盖三种共享社会经济路径（SSP）的多模型实验。与传统时不变阈值方法的比较表明，TLvar大幅修正了许多地区（尤其是热带地区）预估的干旱频率。

---

### Vadose Zone Storage and Hydraulic Transmission Govern Groundwater Drought Propagation

**作者**: Haochen Yuan, Xiuyu Liang, Jianli Chen, Chengyan Wen, Yunqiu Zhou, Chunmiao Zheng

**期刊**: *Geophysical Research Letters* · **DOI**: [10.1029/2026gl126423](https://doi.org/10.1029/2026gl126423) · **引用数**: 0

**匹配主题**: drought
{: .label .label-green }

> 地下水干旱以持续时间长和恢复延迟为特征，反映气象干旱通过地下缓慢传播的过程。然而，控制这种传播的机制尚不清楚。建立了耦合的非饱和-饱和流模型，表明地下水干旱传播受包气带储存和传输权衡控制。更厚的包气带增加干旱持续时间、严重程度、恢复时间和传播时间，而更高的传导率缩短干旱持续性、促进更频繁的事件并加速恢复。

---

## 气候变化对水量平衡的影响

本周四篇论文针对CO₂、温度和降水变化通过不同机制改变陆地水量平衡进行了研究。Xu等（ERL）利用CMIP6因子实验，在38个主要河流盆地分离了三条CO₂路径（辐射变暖、植被生理响应及其非线性相互作用）：在干旱盆地，生理路径通过减少植物蒸腾主导径流增加，而辐射路径在湿润盆地驱动蒸散发增加，两种效应在中纬度盆地部分抵消，产生强烈的流域特异性净响应。Schneider等（HESS）表明，在温带环境（丹麦）中，气候变化不仅仅改变平均水量平衡——它加剧了季节性水文对比，带来更湿的冬季和更干的夏季，同时增加洪水风险和夏季水分胁迫，综合地下水-地表水模型捕获了集总流域模型遗漏的反馈。Jiang等（JCli）记录了青藏高原雪旱的制度转变：2010年前，降水亏缺（"干型"）干旱为主；2010年后，温度驱动（"暖型"）雪旱成为主导，对下游供水的时机和量级有直接影响。Roque和Valmassoi（HESS）首次提供了欧洲大陆尺度多年对流允许灌溉影响模拟，发现灌溉在超出灌溉区范围的尺度上修改地表能量平衡和降水格局，对不考虑灌溉的区域气候模型模拟有重要影响。

### Attributing Projected Evapotranspiration and Runoff Changes to CO₂ Effect Pathways under Increasing Atmospheric CO₂ across Global Large River Basins

**作者**: Jialing Xu, Ran Lv, Shanlei Sun, Qianrong Ma, Yi Y. Liu, Jinjian Li et al.

**期刊**: *Environmental Research Letters* · **DOI**: [10.1088/1748-9326/aec312](https://doi.org/10.1088/1748-9326/aec312) · **引用数**: 0

**匹配主题**: hydrology, runoff
{: .label .label-green }

> 大气CO₂通过辐射（RAD）、植被生理（BGC）和非线性相互作用（INT）路径影响陆地水文，但这些路径如何驱动未来蒸散发（ET）和径流（Q）变化仍不清楚。我们将六种CMIP6地球系统模型的理想化CO₂因子实验与基于Budyko的水量平衡框架相结合，量化各路径对38个主要全球河流盆地ET和Q预估变化的贡献，并识别其相关的水文控制因素。

---

### Climate Change Intensifies Hydrological Seasonality in Denmark: Insights from an Integrated Model Assessment

**作者**: Raphael Johannes Maria Schneider, Simon Stisen, Lars Troldborg, Jens Christian Refsgaard, Ida Karlsson Seidenfaden

**期刊**: *Hydrology and Earth System Sciences* · **DOI**: [10.5194/hess-30-7265-2026](https://doi.org/10.5194/hess-30-7265-2026) · **引用数**: 1

**匹配主题**: hydrologic model, streamflow, seasonal, climate change
{: .label .label-green }

> 欧洲的温带地区（如丹麦）预计由于气候变化将经历水文循环的重大变化。气候变化可以体现为长期均值、极端值或季节性格局的变化，例如季节对比的减弱或增强。我们使用综合地下水-地表水模型表明，气候变化加剧了丹麦的季节性水文对比，带来更湿的冬季和更干的夏季，同时增加洪水风险和夏季水分胁迫。

---

### The Shift from Dry to Warm Dominance in Snow Drought on the Tibetan Plateau

**作者**: Ye Jiang, Tao Che, Liyun Dai, Xuemei Li, Dongdong Feng

**期刊**: *Journal of Climate* · **DOI**: [10.1175/jcli-d-25-0519.1](https://doi.org/10.1175/jcli-d-25-0519.1) · **引用数**: 0

**匹配主题**: hydrology, drought
{: .label .label-green }

> 在气候变化下，寒冷季节的变暖和缩短导致青藏高原积雪大幅减少，造成广泛而严重的雪旱。本研究调查了1988–2023年青藏高原雪旱的时空动态，重点关注干型、暖型和暖干型雪旱之间的转变。结果表明，1988至2023年间，雪旱越来越多地从降水亏缺（干型）转变为温度超额（暖型）主导，对下游供水时机和量级有直接影响。

---

### Multi-Year Convection-Permitting Irrigation Impacts across the European Continent

**作者**: Jane Leonor Roque, Arianna Valmassoi

**期刊**: *Hydrology and Earth System Sciences* · **DOI**: [10.5194/hess-30-7225-2026](https://doi.org/10.5194/hess-30-7225-2026) · **引用数**: 1

**匹配主题**: irrigation, earth system model
{: .label .label-green }

> 灌溉是一种重要的人类活动，可影响地表和大气条件。全球、区域和地方研究将灌溉纳入地球系统模型，展示了灌溉对不同变量的影响。一些区域和地方模拟研究了欧洲部分地区的灌溉影响，但模拟仅限于一个生长季。然而，涵盖整个欧洲大陆的长期灌溉模拟仍然缺乏。本研究使用多个生长季的对流允许WRF模拟，量化灌溉对地表和大气条件的长期影响。

---

## 水库运行与大型水利基础设施

两篇论文从不同角度研究了大尺度水库建模和优化。Shen等（WRR）提出DamSustain框架，直接在矢量化河流演算模型（mizuRoute）中整合水库优化，消除了早期方法的解耦节点-节点架构。通过将水库入流和出流与物理演算河段耦合而非静态预模拟贡献，DamSustain捕获了节点式优化不可见的下游传播效应和河段尺度变量（水位、流速、淹没）。在300个大坝上的演示显示，对上游运行影响下游入流的多坝级联表示有显著改善。Berkaoui等（GMD）针对互补挑战：在流域到区域过渡处桥接网格基大陆尺度模型和矢量化水力模型，引入了栅格-矢量混合框架，利用网格水文演算的速度优势，同时对河道使用一维水力河段，并在界面处动态耦合。这两篇论文共同推动了能够同时处理大陆覆盖范围和河段尺度物理真实性的框架发展。

### DamSustain: A Flexible Framework for Large-Scale Vector-Based Modeling and Direct Reservoir Optimization

**作者**: Youjiang Shen, Dai Yamazaki, Shervan Gharari, Naoki Mizukami

**期刊**: *Water Resources Research* · **DOI**: [10.1029/2026wr044278](https://doi.org/10.1029/2026wr044278) · **引用数**: 0

**匹配主题**: reservoir, hydropower
{: .label .label-green }

> 水库影响全球水循环，但其优化受到简化建模框架的阻碍。早期方法通常在河流模型外优化参数，将大坝视为孤立的空间节点，其中水库入流通过将上游时滞出流加到从预模拟流量中提取的静态局地贡献来计算。虽然对水电等水库级目标有效，但这种节点-节点方法忽略了河段内的物理演算，遗漏了决定下游流量格局的河段尺度变量。DamSustain直接在mizuRoute矢量演算模型中整合水库优化，实现了300多个大坝及级联相互作用的物理耦合模拟。

---

### A Raster–Vector Framework for Multi-Scale Hydrological–Hydraulic Modeling across Large Domains

**作者**: Mohamed Amine Berkaoui, Mohamed Saadi, François Colléoni, Ngo Nghi Truyen Huynh, Ahmad Akhtari, Kévin Larnier et al.

**期刊**: *Geoscientific Model Development* · **DOI**: [10.5194/gmd-19-11419-2026](https://doi.org/10.5194/gmd-19-11419-2026) · **引用数**: 1

**匹配主题**: hydrologic model
{: .label .label-green }

> 水文模型广泛用于大尺度洪水建模，但通常依赖简化的演算方案和网格离散化，难以很好地捕获河流流动动力学和几何形态。相反，水力模型通过基于物理的演算方案和矢量几何能更精确地表示流动动力学，但其对大区域的应用受到重大参数化挑战的限制。这种栅格-矢量框架通过将网格水文演算与矢量一维水力河道耦合、在界面处动态交换，弥补了这些局限性。

---

## 水文过程研究与测量方法

最后一个主题汇集了四篇推进过程理解和测量能力的论文。Xiao等（GRL）综合了366项研究的9,390个观测，发现火灾诱导土壤结构、化学和生物维度的协调退化，同时不成比例地增加泥沙产量和地表径流；关键地，土壤结构和微生物恢复远落后于先前元分析确定的3–4年水文恢复时间线。Fan等（HESS）将完全综合地表-地下模型（WaSiM）应用于高海拔冰川流域，揭示地表和地下储量之间的日内交换以更简单模型遗漏的方式控制洪峰时机和量级——这直接关系到应用于山区源头水域的演算和陆面模型。Smith等（WRR）通过将预期矩算法替换为广义矩方法，扩展了美国洪水频率基础标准17C，可处理混合分布、测量误差和可传播到风险评估中的参数集合。Zhao等（npj Hydrosphere）检验了稳定同位素生态水文学中的基本可观测性限制，表明同位素分馏、提取伪影和蒸发线几何的组合在现实条件下可能使水源分割不确定——这对基于水分分割研究的陆面和生态水文模型参数化有警示意义。

### Multidimensional Soil Degradation and Contrasting Functional Recovery After Fire

**作者**: Liangang Xiao, Yudi Wang, Rongqin Zhao, Zhixiang Xie, Zengtao You

**期刊**: *Geophysical Research Letters* · **DOI**: [10.1029/2026gl125474](https://doi.org/10.1029/2026gl125474) · **引用数**: 0

**匹配主题**: runoff
{: .label .label-green }

> 火灾在全球范围内正在加剧，但火后侵蚀、土壤退化和缓解结果通常被孤立研究，限制了对火驱动土壤退化和恢复的综合理解。在此，我们综合了366项研究的9,390个观测，量化了火灾诱导的水文、结构、化学和生物土壤性质变化，并评估了火后缓解措施的有效性。火灾诱导土壤结构、营养物质和微生物性质的协调退化，同时不成比例地增加泥沙产量和地表径流。土壤结构和微生物恢复远落后于3–4年的水文恢复窗口。

---

### New Insights from Fully-Integrated Surface-Subsurface Hydrological Modeling in High-Elevation Glaciated Environments

**作者**: Xinyang Fan, Florentin Hofmeister, Bettina Schaefli, Gabriele Chiogna

**期刊**: *Hydrology and Earth System Sciences* · **DOI**: [10.5194/hess-30-7197-2026](https://doi.org/10.5194/hess-30-7197-2026) · **引用数**: 0

**匹配主题**: hydrologic model, streamflow
{: .label .label-green }

> 近期建模工作倾向于使用分布式物理模型以改进水文过程理解。高海拔山区环境稀疏的水文气象观测和复杂地形阻碍了此类数据密集型精密技术的应用。在此，我们实施了完全综合和完全分布式的地表-地下水文模型WaSiM，量化冰川流域地表和地下储量之间的日内交换过程，揭示这些交换以更简单模型遗漏的方式控制洪峰时机和量级。

---

### Extending Bulletin 17C Using the Generalized Method of Moments

**作者**: Cole Haden Smith, Jery R. Stedinger, David A. Margo, John F. England

**期刊**: *Water Resources Research* · **DOI**: [10.1029/2026wr044943](https://doi.org/10.1029/2026wr044943) · **引用数**: 0

**匹配主题**: runoff
{: .label .label-green }

> 预期矩算法（EMA）是美国联邦洪水频率指南的基础，编入17C公告。EMA通过条件矩期望纳入截断、历史和古洪水信息，代表了洪水频率分析的重大进步。然而，如所实施，EMA仅限于对数皮尔逊III型分布，对测量误差的适应有限，且仅产生区间估计而非参数集合。本文使用广义矩方法扩展了17C公告，可处理混合分布并支持蒙特卡洛集合传播到洪水风险评估中。

---

### Observability Limits in Isotope Ecohydrology

**作者**: Ying Zhao, Natalie Orlowski, Yi Wang, Jinzhao Liu

**期刊**: *npj Hydrosphere* · **DOI**: [10.1038/s44592-026-00002-7](https://doi.org/10.1038/s44592-026-00002-7) · **引用数**: 0

**匹配主题**: streamflow
{: .label .label-green }

> 水的稳定同位素在共同的示踪剂空间中联系降水、土壤水、木质部水、径流和地下水，但从测量到水文解释的路径包含多个步骤。蒸发、混合和储存可改变同位素信号；提取和光谱法影响其测量；然后使用蒸发线反投影推断候选水源。利用低温真空提取辩论和已发表的Evaristo来源数据，我们说明校正幅度和重建几何如何共同影响是否能可靠地将重建的植物水来源与土壤和地下水端元区分开来。

---

## 统计信息

| 指标 | 数量 |
|:-----|-----:|
| 检索数据库数 | 2 |
| 检索主题数 | 16 |
| 获取论文总数 | 1128 |
| 去重后 | 997 |
| 黑名单过滤后 | 946 |
| LLM相关性筛选后 | 22 |
| 被拒绝（不相关） | 924 |

### 各期刊论文数

| 期刊 | 论文数 |
|:-----|------:|
| Water Resources Research | 5 |
| Hydrology and Earth System Sciences | 4 |
| Geophysical Research Letters | 3 |
| Geoscientific Model Development | 2 |
| Environmental Research Letters | 2 |
| Journal of Hydrology | 1 |
| Journal of Hydrometeorology | 1 |
| Nature Communications | 1 |
| Science | 1 |
| Journal of Climate | 1 |
| npj Hydrosphere | 1 |

## 筛选标准

**主题关键词**: hydrology, hydrologic model, river, runoff, streamflow, reservoir, water management, flood, drought, seasonal, land surface model, climate change, hydropower, surface water, irrigation, earth system model

**数据库**: Semantic Scholar, OpenAlex

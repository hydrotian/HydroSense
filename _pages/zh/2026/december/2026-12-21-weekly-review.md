---
layout: default
title: "第50周（12月7日 - 12月14日），19篇"
nav_order: 34
nav_exclude: true
lang: zh
lang_link: /2026/december/2026-12-21-weekly-review
date: 2026-12-21
categories: [weekly-zh, 2026, december]
tags: [hydrology, literature-review, research]
paper_count: 19
highlight: "积雪中的吸光颗粒主要改变高亚洲径流的季节分配；在英国698个流域对SHETRAN仅用径流率定可将NSE提高到0.82，但会使地下水位模拟变差。"
---

# 每周文献综述
{: .no_toc }

**第50周** · 12月7日–12月14日，2026年
{: .text-grey-dk-000 }

在**5**个主题中找到**19**篇相关论文
{: .fs-5 .fw-300 }

## 内容摘要

本周文献的主线是让大尺度水文模型既更高效又更可信：机器学习代理模型和可解释LSTM加速了率定与假设生成，而SHETRAN在全英国的自动率定表明，良好的径流拟合可能掩盖不佳的地下水动态。陆面与汇流模拟显示，积雪变暗主要改变高亚洲径流的时间分布；科罗拉多河和塔里木河源区的区域预估则指向水资源供给下降或仅为暂时性增加。水库和干旱研究强调可直接用于决策的运行规则、干旱传播以及未被制图的小型水坝的隐性影响。

---

## 目录
{: .no_toc .text-delta }

1. TOC
{:toc}

---

## 水文模拟中的机器学习与代理模型

四篇论文探讨了机器学习如何融入而非取代过程水文学。Liu等人采用时间差分损失正则化，使LSTM在质量守恒的水桶模型中提取可解释的通量表征，并将其视为可检验的机理假设。Alexander等人构建了XGBoost–遗传算法代理模型，使SWAT、RAVEN、SUMMA和HEC-RAS的率定时间缩短25–67%；Gupta等人则坦率地评估了物理信息DeepONet，在CAMELS-IND上其表现优于普通DeepONet，但不及区域化LSTM。Adikari等人对40项时空图神经网络研究的综述发现，物理知识通常仅通过网络拓扑引入，很少有研究报告与洪水预警相关的事件导向指标。

### Extracting interpretable representation of catchment hydrological processes with deep learning

**作者**: Che-You Liu, Jun-Hao Chen, S Lee, Shijie Jiang, Hsing-Jui Wang, Shao‐Yiu Hsu

**期刊**: *Hydrology and earth system sciences* · **DOI**: [10.5194/hess-30-7691-2026](https://doi.org/10.5194/hess-30-7691-2026) · **引用数**: 1

**匹配主题**: hydrology, hydrologic model, runoff, streamflow
{: .label .label-green }

> 传统上，流域尺度水文行为的可检验函数形式来自野外试验或在假定初边值条件下求解控制方程，但观测的异质性、尺度差距以及不受约束的边界条件限制了其稳健性。本文提出时间差分损失正则化（TDLR）框架，使LSTM网络在质量守恒的概念性水桶架构中并行提取物理上合理的各类水文过程表征。将TDLR应用于三个山区流域，得到稳定的函数表征，并能稳健重建水文过程线；提取的表征涵盖产流、地下径流、地表水汇流、冠层截留和蒸散发，可作为机理假设，并加速新模型开发以应对水文学中的闭合问题。

---

### Knowledge integration and decision-support evaluation in spatio-temporal graph neural networks for hydrological and flood modelling: A structured review with implications for flash flood forecasting

**作者**: Hasitha Adikari, Christian O’Leary, Joe Harrington, Conor Lynch

**期刊**: *Environmental Modelling & Software* · **DOI**: [10.1016/j.envsoft.2026.107263](https://doi.org/10.1016/j.envsoft.2026.107263) · **引用数**: 0

**匹配主题**: hydrologic model, streamflow, flood
{: .label .label-green }

> 时空图神经网络（ST-GNN）越来越多地用于表示水文水力系统的空间连通性和时间动态，但领域知识如何融入模型、其评估是否支持洪水预警决策仍不明确。本结构化综述综合了2020年1月至2026年3月间40项应用ST-GNN的研究，提出了知识整合分类框架，并对32项评估指标进行了评估。物理拓扑见于36项研究，其中24项（60%）仅以此作为物理知识的唯一渠道；仅1项研究将控制方程嵌入架构，4项采用物理损失惩罚，8项利用求解器生成的数据；9项研究（23%）报告了事件导向指标，且没有研究在推理阶段将影像观测与图推理耦合。

---

### Unifying hydrologic and hydraulic models using a machine learning-based generalized emulator

**作者**: Ashlin Ann Alexander, Venkatesh Budamala, Irshad Ansari, Preethi Alle, K. S. Kasiviswanathan, Rajarshi Das Bhowmik

**期刊**: *Applied Computing and Geosciences* · **DOI**: [10.1016/j.acags.2026.100437](https://doi.org/10.1016/j.acags.2026.100437) · **引用数**: 0

**匹配主题**: hydrologic model, streamflow
{: .label .label-green }

> 水文和水力模型从概念型到物理型种类繁多，使率定和整合十分困难，且计算成本高。本研究提出基于极端梯度提升（XGBoost）和遗传算法的统一代理模型优化框架，在保持精度的同时大幅降低计算需求，并在印度马哈纳迪上游流域对SWAT、RAVEN、SUMMA和HEC-RAS四个模型进行验证。KGE分别为0.82、0.89、0.65和0.81，率定时间分别缩短67%、65%、29%和25%。SUMMA的低流量预测受结构限制，HEC-RAS的表现随训练数据增加而提升但训练时间更长。该框架适用于需要反复模拟的敏感性分析、不确定性评估和参数优化。

---

### Application specific evaluation of physics informed DeepONet for rainfall runoff prediction across CAMELS-IND catchments

**作者**: Vinayak Gupta, Sumant Kumar Mohapatra, Biswa Mohan Sahoo, M. Siva, Santosh Kumar Sahoo, Soumya Ranjan Das

**期刊**: *Discover Sustainability* · **DOI**: [10.1007/s43621-026-05395-9](https://doi.org/10.1007/s43621-026-05395-9) · **引用数**: 0

**匹配主题**: runoff, streamflow
{: .label .label-green }

> 在水文气候特征迥异的流域进行可靠的降雨径流预测仍具挑战。本文在CAMELS-IND数据集上检验现有的物理信息深度算子网络（PI-DeepONet），结合气象强迫的时间分支网络、静态流域属性的主干网络、简化通量平衡残差及基于不确定性的损失加权。在242个流域（193个训练、49个留出）上，PI-DeepONet的KGE和NSE中位数为0.12和0.18，高于普通DeepONet（0.07和0.10），但低于区域化LSTM基线（0.21和0.27）。低流量和基流衰减仍是主要局限，简化的通量平衡残差应被视为正则项而非精确的日水量平衡约束。

---

## 大尺度过程模型、陆面与地球系统表征

这些论文关注大尺度模型表征什么以及表征得有多好。McGrady等人在英国698个流域对分布式物理模型SHETRAN进行自动率定，使验证期NSE中位数从0.69提升至0.82，可与概念模型和机器学习模型媲美，但地下水位模拟反而变差，说明仅用径流率定无法约束地下状态。Mizukami等人将社区陆面模式与mizuRoute河网汇流模型结合，表明积雪中的吸光颗粒主要改变高亚洲河流径流的季节分配而非年总量，且半干旱的西部流域最为敏感。Baez-Villanueva等人在GLEAM4中显式加入灌溉，生成伊比利亚半岛日尺度1 km蒸发数据；Maina则指出萨赫勒地区成熟的集水实践在地球系统模式中表征不足。

### National-scale autocalibration of a physically-based hydrological model and evaluation of discharge and groundwater across 698 UK catchments

**作者**: Eleyna McGrady, Stephen Birkinshaw, Elizabeth Lewis, Ben A. Smith, Claire Walsh, Geoff J. C. Darch et al.

**期刊**: *Hydrology and earth system sciences* · **DOI**: [10.5194/hess-30-7651-2026](https://doi.org/10.5194/hess-30-7651-2026) · **引用数**: 3

**匹配主题**: hydrology, hydrologic model
{: .label .label-green }

> 水文模型是预测水资源可用量、洪水和干旱的重要工具，但物理型分布式模型因计算和率定要求高而在大样本水文学中较少使用。本研究为SHETRAN建立了仅基于径流的自动率定框架，并应用于英国698个流域。自动率定使验证期NSE中位数从0.69提高到0.82，85%的流域NSE不低于0.7，与领先的概念模型和机器学习模型相当，同时保留对地表和地下过程的显式表征。但用CAMELS-GB v2的55个钻孔进行独立评估显示，径流改善并未带来地下水位模拟的改善（RMSE中位数由12.03 m升至13.71 m），表明仅用径流率定不足以约束地下水过程。

---

### Incorporating irrigation effects into high-resolution daily land evaporation estimates over the Iberian Peninsula

**作者**: Oscar M. Baez-Villanueva, Alfredo Crespo-Otero, Sara Modanesi, Pierre Laluet, Sergio Martín Vicente-Serrano, Jaap Schellekens et al.

**期刊**: *Hydrology and earth system sciences* · **DOI**: [10.5194/hess-30-7773-2026](https://doi.org/10.5194/hess-30-7773-2026) · **引用数**: 4

**匹配主题**: land surface model, irrigation
{: .label .label-green }

> 陆面蒸发连接水、能量和碳循环，但在灌区实现高时空分辨率估算仍具挑战。本研究在GLEAM4中显式表征灌溉，结合1 km气象强迫、Sentinel-1土壤水分、灌溉范围和作物物候，生成2018–2022年伊比利亚半岛日尺度1 km蒸发估算。显式考虑灌溉后，灌区蒸发最多增加450 mm/年，空间格局与独立灌溉估算一致；在两个灌溉涡度相关站点，日KGE分别提高0.19和0.67。该方法对灌溉掩膜的误判也相对稳健，并将扩展到全球尺度。

---

### Hydrologic implications of light-absorbing particle deposition on snow in High Mountain Asia rivers

**作者**: Naoki Mizukami, Samar Minallah, Cenlin He, Chayan Roychoudhury, William Y. Y. Cheng, Rajesh Kumar

**期刊**: *Hydrology and earth system sciences* · **DOI**: [10.5194/hess-30-7719-2026](https://doi.org/10.5194/hess-30-7719-2026) · **引用数**: 1

**匹配主题**: hydrology, hydrologic model, runoff, streamflow
{: .label .label-green }

> 积雪中吸光颗粒（LAP）的沉降会加速融雪，但对径流的水文影响尚未充分研究。本研究使用社区陆面模式（含详细LAP-积雪辐射模块）和mizuRoute河网模型，在MATCHA气溶胶-气象再分析驱动下进行配对离线模拟，评估高亚洲水文对LAP直接积雪效应的敏感性。LAP可使季节性积雪消失提前一个多月，年径流量最多减少40 mm/年，多数积雪区年蒸散发增加；径流的主要响应是季节再分配而非年总量变化。半干旱的西亚流域（阿姆河、印度河）比受季风控制的东部（雅鲁藏布江–布拉马普特拉河、恒河）更敏感。

---

### Learning from Sahelian water management for Earth system science

**作者**: Fadji Zaouna Maina

**期刊**: *Communications Sustainability* · **DOI**: [10.1038/s44458-026-00192-x](https://doi.org/10.1038/s44458-026-00192-x) · **引用数**: 0

**匹配主题**: runoff, water management, earth system model
{: .label .label-green }

> 萨赫勒常被视为危机之地，水资源短缺是核心叙事，但真正塑造当地生活的是强烈的水文变率：降雨时空极不均匀，在结壳土壤上产生快速径流和短暂蓄水。本观点文章考察了zaï坑、半月形坑、石坝、农民管理的自然再生、退水农业和游牧等成熟做法的水文功能，并指出其影响在地球系统模式中仍表征不足。弥补这些缺口将推进地球系统科学，并使萨赫勒成为旱区水科学与可持续性的参照系统。

---

## 气候变化对径流的影响

三项区域研究量化了气候变暖如何重塑源区水文。Tillman等人用20个全球气候模式驱动科罗拉多河上游耦合的地表水—地下水模型，发现四个源区的产流效率下降、干旱度上升，其中科罗拉多和冈尼森源区持续下降，而春季降水增加缓冲了格林河和扬帕河源区。Wang等人比较了冰川化塔里木河源区在SSP1-1.9与SSP1-2.6情景下的响应，发现升温更高的路径带来更多径流仅因冰川冰储量消耗更多，属于暂时性增益。Luo等人表明，在青藏高原东北部，网格气象数据集的选择是气候与植被径流归因中最大的不确定性来源。

### Response of streamflow and groundwater systems in Colorado River basin headwaters to projected climate change

**作者**: Fred D. Tillman, Melissa D. Masbruch, Jacob E. Knight, John A. Engott, Samuel F. Lopez, Matthew P. Miller et al.

**期刊**: *PLOS Water* · **DOI**: [10.1371/journal.pwat.0000632](https://doi.org/10.1371/journal.pwat.0000632) · **引用数**: 0

**匹配主题**: hydrology, runoff, streamflow
{: .label .label-green }

> 科罗拉多河为4000多万人供水，2000年以来的干旱和气候变化预估引发用水冲突，但考虑地下水—地表水相互作用的上游流域气候影响研究有限。本研究用20个GCM的2099年前预估数据驱动新建的地表水和地下水模型，评估四个关键源区。相对1956–2005年，气温预计升高1.6–3.3 °C，降水增加2.9–10.6%，但产流效率下降、干旱度上升。格林河和扬帕河源区径流变化不大或略降，而科罗拉多和冈尼森源区地表水与地下水系统到本世纪末持续下降；春季降水增加可能抵消升温的负面影响，若降水增幅未能兑现，所有源区的水资源都可能减少。

---

### Hydrological responses of the glacierised Tarim River headwaters, northwest China, to the low-emission CMIP6 pathways SSP1–1.9 and SSP1–2.6

**作者**: Xiaolei Wang, Lin Sun, Yi Luo

**期刊**: *Journal of Hydrology: Regional Studies* · **DOI**: [10.1016/j.ejrh.2026.104305](https://doi.org/10.1016/j.ejrh.2026.104305) · **引用数**: 0

**匹配主题**: hydrologic model, runoff
{: .label .label-green }

> 本研究使用14个GCM和冰川增强的SWAT模型，比较SSP1-1.9与SSP1-2.6下阿克苏、叶尔羌和和田河源区的水文响应。到2071–2100年，SSP1-2.6比SSP1-1.9多升温0.54–0.57 °C，全流域年径流多3.4–5.2%，主要因冰川冰储量消耗更多；融雪提前使季节径流重新分配。各站洪水重现水平的90%置信区间相互重叠；出现总径流峰值的站点峰值发生在2035–2056年，近期增益是暂时的且部分来自储量消耗。

---

### Runoff sensitivity and attribution uncertainty in the northeastern Tibetan Plateau: A comparison across multiple gridded meteorological datasets and Budyko formulations

**作者**: Hao Luo, Zhe Liu, Guoce Xu, Lan Cuo, Ruijie Chen

**期刊**: *Journal of Hydrology: Regional Studies* · **DOI**: [10.1016/j.ejrh.2026.104325](https://doi.org/10.1016/j.ejrh.2026.104325) · **引用数**: 0

**匹配主题**: runoff
{: .label .label-green }

> 青藏高原东北部是黄河上游重要的水源涵养和产流区，但气象数据集之间的差异使径流归因复杂化。本研究以北川河流域为例，在随机森林—Budyko耦合框架下，利用站点观测和多源网格气象数据评估1980–2019年气候和植被变化对径流的相对贡献。气象数据集选择是归因不确定性的最大来源（主要源于对Budyko参数n的约束），表现排序为TPMFD > ERA5-Land > HAR v2 > 站点插值；Budyko公式影响有限。气候变化主导长期径流变化（占82.48~115.76%），植被相关的径流变化小于3 mm。

---

## 干旱与洪水动态

本周的干旱与洪水研究强调传播与过程相互作用。Kumar和Tian追踪了美国本土干旱从气象到土壤水分、径流和植被状态的级联，发现远程前兆可提高次季节土壤水分和植被干旱的预测技巧，但对径流干旱几乎没有增益。Zhang和Yin通过水汽追踪表明，干旱在中国可向下风向自我传播，在旱区最为强烈，上风向植被变绿可缓解这一过程，直至水分限制变得严重。在洪水方面，Xu等人发现层状降雨与对流降雨的协同作用使北京某流域城市洪峰最多增加74%；Saunders等人则利用VIIRS和深度学习绘制分数水体，以增强全球洪水制图。

### Drought Propagation Over Land as a Source of Subseasonal Predictability

**作者**: Sudhanshu Kumar, Di Tian

**期刊**: *Geophysical Research Letters* · **DOI**: [10.1029/2026gl125778](https://doi.org/10.1029/2026gl125778) · **引用数**: 0

**匹配主题**: runoff, drought, land surface model
{: .label .label-green }

> 干旱以级联方式演化，但次季节尺度上干旱如何在气象、土壤水分、径流和植被状态之间传播，以及这些路径是否贡献可预测性，仍不清楚。本研究利用事件耦合分析刻画1982–2024年美国本土的干旱传播，并将最强的局地和远程前兆纳入样本外预测试验。结果显示干旱具有空间一致的前兆–响应关系；远程前兆在较短前兆时滞下显著改善土壤水分干旱预测（大平原、中西部和东部最明显），对植被干旱的预测增益可持续超过10周，但对周尺度径流干旱几乎无增益。

---

### Drought self-propagation is stronger in drylands but more effectively mitigated by upwind vegetation greening

**作者**: Xufang Zhang, Yunhe Yin

**期刊**: *Weather and Climate Extremes* · **DOI**: [10.1016/j.wace.2026.100989](https://doi.org/10.1016/j.wace.2026.100989) · **引用数**: 0

**匹配主题**: drought
{: .label .label-green }

> 气候变暖可能进一步增加气象干旱风险，但植被变绿如何调节由陆–气反馈驱动的干旱空间自传播仍知之甚少。本研究利用SPEI和三维时空连通性方法研究2000–2023年中国陆地大尺度干旱演变，并结合FLEXPART后向拉格朗日水汽追踪、反事实水汽供应分析和PT-JPL植被情景模拟，量化通过水汽供应路径的干旱自传播及植被变化的调节作用。结果表明，新增干旱区的水汽亏缺主要由海洋水汽输入减少驱动，而上风向干旱区蒸散发下降进一步削弱陆地水汽输送、加剧下风向降水亏缺；旱区自传播倾向更强，上风向植被变绿通过维持蒸散发缓解自传播，但在严重水分限制下作用先增强后减弱，局部甚至可能转为放大。

---

### Investigating the Contribution of Stratiform and Convective Rainfall to Urban Flooding Through Radar Observations

**作者**: Jinyu Xu, Xuejian Cao, Youcun Qi, Donghuan Li, Muqi Xiong, Zhanfeng Zhao

**期刊**: *Journal of Geophysical Research Atmospheres* · **DOI**: [10.1029/2026jd047258](https://doi.org/10.1029/2026jd047258) · **引用数**: 0

**匹配主题**: hydrology, runoff, flood
{: .label .label-green }

> 强对流降雨（COV）被认为是城市洪涝的主要驱动因素，而层状降雨（STR）覆盖广、强度低，其作用常被视为次要且未被系统量化。本研究利用雷达定量降水估计和降雨类型标识，在北京清河流域开展水文试验，表明STR通过与COV的协同作用成为城市洪水极值的重要驱动因素：STR使洪峰增加3%–74%、径流量增加7%–74%，并使峰现时间提前0–1小时；协同效应最多贡献总径流量的24.63%和洪峰流量的66.4%。这一机理认识为考虑降雨类型的城市降雨径流过程提供了新视角。

---

### Fractional water detection with VIIRS and deep learning to enhance global flood mapping

**作者**: Alex Saunders, Jonathan Giezendanner, Beth Tellman, D. A. Slayback, Frederick S. Policelli, Rui Zhang et al.

**期刊**: *Remote Sensing of Environment* · **DOI**: [10.1016/j.rse.2026.115826](https://doi.org/10.1016/j.rse.2026.115826) · **引用数**: 1

**匹配主题**: flood, surface water
{: .label .label-green }

> 摘要不可用。

---

## 水库运行与水资源管理

水库方面的论文涵盖预报、规则设计以及观测盲区。Fitriani等人将LSTM入库流量预报与基于规则的修正结合用于Batutegi大坝，R²约为0.51，与ARIMA基准相当，提醒我们业务化机器学习的增益可能相当有限。Dimas等人利用NSGA-II和Muskingum–Cunge/HEC-RAS两阶段框架为希腊某大坝推导状态相关的闸门运行规则，在360场验证洪水中均未发生漫顶。Aviles-Santiago和Obringer预估了美国西部五座水库在变暖下水力发电和蓄水量的下降；Capoane等人在巴西某流域清查出官方数据库遗漏的2,821座小型水坝，说明未被制图的水库会影响水资源可用量建模。

### Integrating LSTM-Based Inflow Forecasting into Decision Support for Sustainable Reservoir Operation: A Case Study of Batutegi Dam

**作者**: Siska Fitriani, Dedi Darwis, Heni Sulistiani

**期刊**: *International Journal of Advances in Data and Information Systems* · **DOI**: [10.59395/ijadis.v7i3.1693](https://doi.org/10.59395/ijadis.v7i3.1693) · **引用数**: 0

**匹配主题**: hydrology, hydropower
{: .label .label-green }

> Batutegi大坝（印度尼西亚楠榜省）承担灌溉、水电、防洪和供水，准确的短期入库流量预报至关重要。本研究构建LSTM与两阶段规则修正（历史均值混合和变化率限制）相结合的混合预报框架，使用11年日降雨和入库流量数据训练。原始LSTM的测试集RMSE为10.52 m³/s、R²为0.415，规则修正后RMSE为9.59 m³/s、R²为0.514，与ARIMA(3,0,1)基准（R²=0.511）无显著差异，但显著优于朴素持续性基线（R²=0.392）。该框架在技术上可作为水库运行决策支持组件，仍待与水库管理者进行业务验证。

---

### Multiobjective Derivation of Gated-Spillway Operating Rules under Hydrologic Uncertainty: A Two-Stage Simulation-Optimization Framework

**作者**: Panagiotis Dimas, Andreas Efstratiadis, Christos Makropoulos

**期刊**: *Journal of Water Resources Planning and Management* · **DOI**: [10.1061/jwrmd5.wreng-7719](https://doi.org/10.1061/jwrmd5.wreng-7719) · **引用数**: 0

**匹配主题**: hydrologic model, hydropower
{: .label .label-green }

> 洪水期间运行闸门式溢洪道需要在大坝安全、下游防洪和水力发电之间权衡，并面对显著的水文不确定性。本文提出两阶段模拟–优化框架，推导将库水位和入流映射为闸门开度的状态相关运行规则表，使用NSGA-II针对多重现期、历时、雨型和前期湿润条件的设计洪水集合，优化最大最小超高、平均发电量和下游最高水位三个目标；第一阶段用Muskingum–Cunge替代模型探索，第二阶段用一维非恒定HEC-RAS对最关键水文过程线精化。应用于希腊Arachthos河Pournari I大坝，在360场独立验证洪水中均未漫顶，超高保持在2 m以上，并将9,060 m³/s的入流削减至约4,350 m³/s（52%）。

---

### Machine Learning Approach to Projecting Hydropower Generation and Water Supply in Multiuse Reservoirs under Climate Change

**作者**: Carlos Aviles-Santiago, Renee Obringer

**期刊**: *Journal of Infrastructure Systems* · **DOI**: [10.1061/jitse4.iseng-3066](https://doi.org/10.1061/jitse4.iseng-3066) · **引用数**: 0

**匹配主题**: hydropower
{: .label .label-green }

> 多用途水库是清洁水电、城市供水、灌溉和休闲的重要来源，其间存在权衡，但多数研究孤立评估各用途。本研究利用机器学习预测美国西部五座水库对气候敏感的发电量和蓄水量，并在气候变化下进行预估。发电量的预测精度高于蓄水量（NRMSE分别为6%–16%和12%–21%），加州水库的蓄水量预测优于科罗拉多河流域水库。随着气候变化加剧，发电量和蓄水量均趋于下降，最坏情景下转向高发电–低蓄水的权衡。

---

### Hydrological invisibility: The challenge of unmapped small reservoirs in the management of the Pardo River Basin, Brazil

**作者**: Viviane Capoane, Patrícia Colombo Mescolotti, Robert Alan Burrow

**期刊**: *Ecohydrology & Hydrobiology* · **DOI**: [10.1016/j.ecohyd.2026.100856](https://doi.org/10.1016/j.ecohyd.2026.100856) · **引用数**: 0

**匹配主题**: hydrologic model, hydropower
{: .label .label-green }

> 小型土坝的激增深刻改变了巴西农村景观，但其累积水文影响在官方管理框架中被严重低估。本研究在帕尔多河流域（17,013.9 km²）利用高分辨率光学影像和Sentinel-2对2,821座在用小型水库进行了系统清查，发现坝密度显著高于官方数据库记录，存在关键监测缺口。这些结构形成隐蔽的纵向阻隔，并在退化牧场中以梯级方式充当泥沙汇。作者认为这种“水文隐形”既是技术局限，也源于环境治理弱化；忽视数以千计的源头屏障会影响水资源可用量建模，并给区域水电项目带来潜在风险。

---

## 统计信息

| 指标 | 数量 |
|:-----|-----:|
| 检索数据库数 | 2 |
| 检索主题数 | 16 |
| 获取论文总数 | 1172 |
| 去重后 | 956 |
| LLM相关性筛选后 | 19 |
| 被拒绝（不相关） | 937 |

### 各期刊论文数

| 期刊 | 论文数 |
|:-----|-----:|
| Hydrology and earth system sciences | 4 |
| Journal of Hydrology: Regional Studies | 2 |
| Environmental Modelling & Software | 1 |
| Applied Computing and Geosciences | 1 |
| Discover Sustainability | 1 |
| Communications Sustainability | 1 |
| PLOS Water | 1 |
| Geophysical Research Letters | 1 |
| Weather and Climate Extremes | 1 |
| Journal of Geophysical Research Atmospheres | 1 |
| Remote Sensing of Environment | 1 |
| International Journal of Advances in Data and Information Systems | 1 |
| Journal of Water Resources Planning and Management | 1 |
| Journal of Infrastructure Systems | 1 |
| Ecohydrology & Hydrobiology | 1 |

## 筛选标准

**主题关键词**: hydrology, hydrologic model, river, runoff, streamflow, reservoir, water management, flood, drought, seasonal, land surface model, climate change, hydropower, surface water, irrigation, earth system model

**数据库**: Semantic Scholar, OpenAlex

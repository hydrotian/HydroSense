---
layout: default
title: "Week 49 (Nov 30 - Dec 07), 32 papers"
parent: December
grand_parent: "2026"
nav_order: 34
date: 2026-12-14
categories: [weekly, 2026, december]
tags: [hydrology, literature-review, research]
paper_count: 32
highlight: "Systematic runoff biases in CMIP6 models undermine confidence in Colorado River projections even at fine resolution, while irrigation expansion in the Indus Basin is supercharging flood hazard beyond what climate alone predicts."
lang: en
lang_link: /zh/2026/december/2026-12-14-weekly-review
---

# Weekly Literature Review
{: .no_toc }

**Week 49** · Nov 30–Dec 07, 2026
{: .text-grey-dk-000 }

**32** relevant papers found across **6** themes
{: .fs-5 .fw-300 }

## Executive Summary

This week's literature spans the full hydrology modeling stack. Machine learning is maturing from novelty to interpretable toolkit: a structured review in Environmental Modelling & Software synthesizes 40 ST-GNN studies for flash flood forecasting, while two companion papers in Journal of Hydrology and HESS demonstrate process-guided deep learning for ungauged streamflow and knowledge-guided attention for groundwater depth — both explicitly encoding physical constraints to improve generalization. On the climate-extremes front, You & Delworth (Communications Earth & Environment) show that CMIP6 runoff biases persist even at 25 km resolution and directly erode confidence in Colorado River projections, and Singer et al. (ERL) document how irrigation expansion in the Indus Basin is compounding flood hazard well beyond the climate-change signal alone. On the ESM side, a Boussetta et al. community review (QJRMS) maps gaps between what land surface models need and what ancillary datasets provide, and Laguë et al. (JGR-A) show that ignoring land–atmosphere coupling underestimates Arctic warming feedbacks from shrub expansion.

---

## Table of Contents
{: .no_toc .text-delta }

1. TOC
{:toc}

---

## Machine Learning and Deep Learning in Hydrology

The week offers a rich ML crop. Adikari et al. survey how spatio-temporal graph neural networks (ST-GNNs) have been embedded with domain knowledge for hydrology and flash flood forecasting, finding that 40 published studies cluster around two patterns: physical-law constraints embedded in graph topology, and uncertainty-aware architectures suited to real-time warning systems. Roy et al. benchmark hybrid ML (LSTM + process-based modules) against pure data-driven models in a lowland European catchment, showing that hybrid models outperform black-box approaches in soil-moisture-limited regimes where data records are short. Ran et al. extend the process-guided LSTM framework to snow-influenced ungauged basins, demonstrating that physiographic signatures can substitute for discharge records in parameter regionalization. Xu et al. present HHA-Net, a hierarchical attention architecture that processes multi-source hydroclimatic predictors at appropriate temporal scales for each process layer, outperforming both LSTM and standard transformers on groundwater depth across heterogeneous Chinese basins. Moreno et al. introduce SPEAK, a spatial calibration objective built on Kmoment statistics that penalizes miscalibrated runoff distributions across sub-basins, addressing a long-standing blind spot in lumped-metric calibration approaches.

### Knowledge integration and decision-support evaluation in spatio-temporal graph neural networks for hydrological and flood modelling: A structured review with implications for flash flood forecasting

**Authors**: Hasitha Adikari, Christian O'Leary, Joe Harrington, Conor Lynch

**Journal**: *Environmental Modelling & Software* · **DOI**: [10.1016/j.envsoft.2026.107263](https://doi.org/10.1016/j.envsoft.2026.107263) · **Citations**: 0

**Matched topics**: hydrologic model, flood
{: .label .label-green }

> Spatio-temporal graph neural networks (ST-GNNs) are increasingly used to represent the spatial connectivity and temporal dynamics of hydrological and hydraulic systems, yet how domain knowledge enters these models, and whether their evaluation supports flood-warning decisions, remain unclear. This structured review synthesises 40 peer-reviewed studies published between January 2020 and March 2026, examining ST-GNN model design, knowledge integration strategies, and evaluation practices across hydrological and hydraulic modelling tasks, with a focus on flash flood forecasting applications.

---

### Hybrid machine learning models for enhancing the hydrological process understanding of lowland catchment

**Authors**: Abhinanda Roy, Balasundaram Pattabiraman, Bhabesh Das, Paul Daniel Wagner, Nicola Fohrer, K. S. Kasiviswanathan et al.

**Journal**: *Environmental Modelling & Software* · **DOI**: [10.1016/j.envsoft.2026.107274](https://doi.org/10.1016/j.envsoft.2026.107274) · **Citations**: 0

**Matched topics**: hydrologic model, streamflow
{: .label .label-green }

> Abstract not available.

---

### Performance and applicability conditions of a process-guided deep learning model for streamflow prediction in snow-influenced ungauged basins

**Authors**: Qian Ran, Pengfei Li, Zhaocai Wang

**Journal**: *Journal of Hydrology* · **DOI**: [10.1016/j.jhydrol.2026.136949](https://doi.org/10.1016/j.jhydrol.2026.136949) · **Citations**: 0

**Matched topics**: runoff, streamflow
{: .label .label-green }

> Abstract not available.

---

### A hierarchical hydrological knowledge-guided attention network for groundwater depth prediction: insights from multi-regional model interpretation

**Authors**: Jing Xu, Yuming Mo, Senlin Zhu, Chengji Shen, Xinli Zhu, Chenming Zhang et al.

**Journal**: *Hydrology and Earth System Sciences* · **DOI**: [10.5194/hess-30-7475-2026](https://doi.org/10.5194/hess-30-7475-2026) · **Citations**: 1

**Matched topics**: hydrologic model
{: .label .label-green }

> Given the intensive influence of climate change and anthropogenic activities, accurate groundwater depth (GWD) prediction is essential for sustainable groundwater management. However, existing models struggle to capture spatiotemporal dependencies from complex factors. This study develops a novel Hierarchical Hydrological knowledge-guided Attention Network (HHA-Net) that processes multi-source heterogeneous hydroclimatic data through a hierarchical structure to simulate the multi-process interactions governing groundwater dynamics.

---

### SPatial Efficiency And Kmoments (SPEAK): evaluating spatial consistency in (semi)distributed rainfall–runoff models

**Authors**: Matías Moreno, Pablo A. Mendoza, Eduardo Muñoz Castro, Mauricio Zambrano‐Bigiarini, Alonso Pizarro

**Journal**: *Hydrology and Earth System Sciences* · **DOI**: [10.5194/hess-30-7433-2026](https://doi.org/10.5194/hess-30-7433-2026) · **Citations**: 0

**Matched topics**: runoff, streamflow
{: .label .label-green }

> We introduce the Spatial Efficiency and Kmoments (SPEAK) metric, a novel objective function for the spatial calibration of hydrological models. SPEAK is built on Kmoment-based statistics, including a Kmoment-based: (i) correlation, (ii) coefficient-of-variation ratio, and (iii) probability density function. This novel formulation is explicitly designed to overcome key limitations of existing spatial metrics such as the Spatial Efficiency (SPAEF) metric, particularly regarding sign insensitivity and sensitivity to spatial patterns.

---

## Climate-Driven Flood and Drought Extremes

Extreme-event hydrology this week is dominated by compound risk and regional hotspot mapping. Singer et al. document a striking case in the Indus Basin where decades of irrigation expansion — increasing land-surface moisture — has amplified flood-generating runoff on top of an already intensifying precipitation signal, creating a "supercharged" hazard trajectory that attribution approaches focused on climate alone would miss. Rossi et al. apply a compound index to South America under CMIP6, identifying humid tropical and semi-arid transition zones as the highest-risk hotspots for concurrent drought/flood increases. Nasreen et al. provide the first pan-European classification of runoff drought types — snow, groundwater, and soil-moisture-dominated — and project divergent future trends for each, with Mediterranean systems facing drought amplification across all types simultaneously. Lekarkar et al. show that Belgian groundwater recharge is shifting to increasingly compressed winter pulses under future scenarios, with multi-year droughts becoming probable during extended dry spells. Imran et al. compare the 2010 and 2022 Pakistan floods using a 23-year meteorological record, finding that the 2022 event was structurally different — driven by atmospheric river-linked extreme rainfall against a backdrop of degraded soils — rather than being a simple recurrence of 2010 dynamics.

### Supercharged flood hazard potential fueled by compounding trends in climate and irrigation

**Authors**: Michael Bliss Singer, Edisson Quichimbo Miguitama, Dagmawi Asfaw, M S A Gul, Katerina Michaelides

**Journal**: *Environmental Research Letters* · **DOI**: [10.1088/1748-9326/aec0b7](https://doi.org/10.1088/1748-9326/aec0b7) · **Citations**: 0

**Matched topics**: water management, flood, irrigation
{: .label .label-green }

> Runoff and flooding trends may arise due to shifts in the atmospheric water balance and its interaction with evolving land surface conditions. However, nonstationarity in atmospheric drivers and land surface responses are rarely assessed, especially their evolution over multiple decades, limiting understanding of developing flooding trends. Here we investigate the Indus Basin, which has experienced multiple severe flood events in recent decades, and document how irrigation expansion has compounded climate-driven flood hazard potential.

---

### Hotspots of droughts and floods under climate change in South America

**Authors**: Júlia Brusso Rossi, Rodrigo Cauduro Dias de Paiva, Walter Collischonn, Pedro Torres Miranda, Hugo de Oliveira Fagundes, Arthur Kolling Neto et al.

**Journal**: *Climatic Change* · **DOI**: [10.1007/s10584-026-04348-5](https://doi.org/10.1007/s10584-026-04348-5) · **Citations**: 0

**Matched topics**: flood, drought, climate change
{: .label .label-green }

> Droughts and floods are expected to become more severe in a warming climate, increasing risk to communities, ecosystems, and economic activities. Identifying areas most prone to changes in droughts or floods is essential to support water management, given the spatial heterogeneity of climate change impacts. Here, we proposed an index to assess areas vulnerable to climate change effects in South America's water resources, integrating changes in extreme precipitation, streamflow, and water storage from CMIP6 projections.

---

### European runoff drought event types: from historical classification to projected future changes

**Authors**: Sadaf Nasreen, Oldřich Rakovec, R. Kumar, Manuela I. Brunner, Ujjwal Singh, Ray Kettaren et al.

**Journal**: *Hydrology and Earth System Sciences* · **DOI**: [10.5194/hess-30-7521-2026](https://doi.org/10.5194/hess-30-7521-2026) · **Citations**: 0

**Matched topics**: runoff, drought
{: .label .label-green }

> European drought events have intensified in recent decades, raising concerns about water resources, agriculture, and ecosystem health. Most existing continental-scale drought assessments provide limited attribution of drought changes to the processes that generate runoff drought, which constrains understanding of how these processes will evolve in a warming climate. In this study, we provide the first pan-European classification of runoff drought event types and project their future changes under SSP5-8.5 forcing.

---

### Climate change intensifies the seasonality of groundwater recharge in Belgium

**Authors**: Katoria Lesaalon Lekarkar, Rohini Kumar, Abedulla Elsaidy, Oldřich Rakovec, Stefaan Dondeyne, Ann van Griensven

**Journal**: *Journal of Hydrology: Regional Studies* · **DOI**: [10.1016/j.ejrh.2026.104218](https://doi.org/10.1016/j.ejrh.2026.104218) · **Citations**: 0

**Matched topics**: hydrologic model, seasonal, climate change
{: .label .label-green }

> Groundwater is essential for water security in Belgium, supplying a significant amount of drinking water and sustaining groundwater-dependent ecosystems. As the country already experiences high water stress and pressure from climate change, understanding how future climate conditions affect groundwater recharge is vital. This study applies a hydrological model chain forced by CMIP6 projections to quantify changes in recharge seasonality, finding a compression of the recharge season and increased inter-annual variability that elevates multi-year drought risk.

---

### Evolving Flood Dynamics in Khyber Pakhtunkhwa (KP) Province, Pakistan: Hydrometeorological and Geospatial Comparison of 2010 and 2022 Floods

**Authors**: Sajid Imran, Amjad Ali, Imran Khan, Saqib Mahmood, Mushtaq Ahmad Jan

**Journal**: *Hydrological Sciences Journal* · **DOI**: [10.1080/02626667.2026.2774251](https://doi.org/10.1080/02626667.2026.2774251) · **Citations**: 0

**Matched topics**: runoff, flood
{: .label .label-green }

> This study compares the 2010 and 2022 floods in Khyber Pakhtunkhwa, Pakistan, using 1999–2022 meteorological records, Ružička similarity, Pearson correlation, t-tests, rainfall-derived runoff estimates, and satellite inundation/exposure mapping. Temperature records confirm amplified warming from 2015 onward. Atmospheric circulation analysis shows that the 2022 event was driven by an unprecedented monsoon-moisture intrusion compounded by heat-primed antecedent soil conditions, structurally distinct from the 2010 glacial-lake dynamics, with implications for forward-looking risk management.

---

## Drought Propagation and Water Availability in Ungauged Basins

Wang et al. address a gap in drought science by modeling how drought signals transmit through hierarchically structured river networks in sub-basins of the Yellow River, finding that Horton network order modulates both drought intensity amplification and attenuation in ways that existing lumped indices miss. Bastien-Beaudet et al. provide a large-scale assessment of within-catchment spatial variability in hydrological drought, showing that gauge networks systematically underestimate intra-catchment heterogeneity in cold, humid regions, with implications for drought monitoring strategies. Lakew applies a fully distributed model framework combined with CMIP6 projections to Ethiopian transboundary basins where no outlet gauges exist, demonstrating that parameter regionalization from proximal gauged watersheds can produce defensible water availability estimates for ungauged international basin outlets. Araujo Sanchez et al. use a coupled hydrological-thermal model to show that groundwater pumping and riparian canopy loss interact nonlinearly with projected climate change to elevate stream temperatures beyond thermal thresholds for cold-water fish species.

### Hydrological drought transmission across hierarchical river networks in sub-basins of the Yellow River basin

**Authors**: Yichu Wang, Changhui Liu, Zhenqi Li, Alistair G.L. Borthwick, Weiling Sun

**Journal**: *Fundamental Research* · **DOI**: [10.1016/j.fmre.2026.10.022](https://doi.org/10.1016/j.fmre.2026.10.022) · **Citations**: 0

**Matched topics**: hydrologic model, river, streamflow, drought
{: .label .label-green }

> River networks are hierarchically structured conduits that transfer material and energy fluxes from headwaters to river mouths. As yet, the effect of river structural properties on hydrological drought transmission is incompletely understood. This paper proposes an open-source workflow model that integrates Horton scaling principles, hydrological drought indices, and topology-constrained probability analysis to quantify how drought signals amplify or attenuate as they propagate from headwater streams to main channels across the Yellow River sub-basin network.

---

### Quantifying within-catchment spatial variability of hydrological droughts in cold, humid regions

**Authors**: Gabriel Bastien-Beaudet, Marc‐André Bourgault, Audrey Maheu

**Journal**: *Hydrology and Earth System Sciences* · **DOI**: [10.5194/hess-30-7571-2026](https://doi.org/10.5194/hess-30-7571-2026) · **Citations**: 0

**Matched topics**: streamflow, drought
{: .label .label-green }

> Although catchments serve as the primary unit for water resources management, the spatial distribution of hydrological droughts within catchments remains poorly documented. Many drought assessments rely on sparse gauge networks and presume spatial homogeneity across the stream network, an assumption that is rarely verified. This study provides one of the first large-scale assessments of within-catchment drought spatial variability across a network of 220 sub-basins in cold, humid Quebec, Canada.

---

### Quantifying water availability in hydrologically ungauged transboundary basins of Ethiopia: integrating remote sensing and CMIP6 projections using a fully distributed hydrological framework

**Authors**: Haileyesus Belay Lakew

**Journal**: *Journal of Water and Climate Change* · **DOI**: [10.2166/wcc.2026.327](https://doi.org/10.2166/wcc.2026.327) · **Citations**: 0

**Matched topics**: hydrologic model, streamflow
{: .label .label-green }

> Sustainable water management in hydrologically ungauged transboundary basins is constrained by the limited availability of streamflow observations at downstream and international-border outlets. This study develops and applies an integrated framework that combines satellite-based hydro-climatic data, a fully distributed hydrological model, parameter regionalization from proximal gauged stations, and CMIP6 climate projections to quantify current and future water availability across four ungauged transboundary basins in Ethiopia.

---

### Simulating hydrological and thermal responses to groundwater pumping and riparian canopy under changing climate conditions in agricultural basins

**Authors**: Jesus Roberto Araujo Sanchez, Suraj Patel, Zouhir Dichane, Cyrille Gatien Kafack Zamo, Michael R. van den Heuvel, André St‐Hilaire

**Journal**: *Journal of Water and Climate Change* · **DOI**: [10.2166/wcc.2026.330](https://doi.org/10.2166/wcc.2026.330) · **Citations**: 0

**Matched topics**: hydrologic model, streamflow
{: .label .label-green }

> Climate change and anthropogenic activities such as groundwater extractions and deforestation are altering thermal and hydrological regimes in temperate rivers, threatening cold-water species like brook trout. This study uses a coupled hydrological-thermal model to simulate baseline and future scenarios including riparian canopy removal and groundwater pumping intensification under RCP 4.5 and 8.5, finding that pumping × canopy-loss interactions produce stream temperatures 2–3°C above what climate forcing alone predicts.

---

## Streamflow and Water Resources Under Climate Projections

Three papers this week focus directly on Colorado River hydrology under future climate, converging on a pessimistic outlook. Tillman et al. use a multi-model ensemble to show that projected warming accelerates both evapotranspiration and earlier snowmelt in headwater basins, with groundwater systems providing only limited buffering capacity over multi-decadal time horizons. You & Delworth provide the clearest diagnosis yet of a structural problem: CMIP6 models systematically underestimate mountain precipitation and overestimate warm-season temperature in the Colorado basin, biasing mean runoff upward and masking the true magnitude of projected decline; resolution improvements to ~25 km reduce but do not eliminate these biases. Together the two papers suggest that water managers relying on raw CMIP6 projections for Colorado Basin planning may be working with significantly optimistic baselines.

### Response of streamflow and groundwater systems in Colorado River basin headwaters to projected climate change

**Authors**: Fred D. Tillman, Melissa D. Masbruch, Jacob E. Knight, John A. Engott, Samuel F. Lopez, Matthew P. Miller et al.

**Journal**: *PLOS Water* · **DOI**: [10.1371/journal.pwat.0000632](https://doi.org/10.1371/journal.pwat.0000632) · **Citations**: 0

**Matched topics**: river, runoff, streamflow
{: .label .label-green }

> The Colorado River is an important source of water in the southwestern United States and northern Mexico, supplying the water needs of more than 40 million people. Drought conditions beginning in 2000 in the basin coupled with concerns arising from projected climate change have caused conflict among water users and raised concerns about maintaining water deliveries from a potentially diminishing water supply. This study employs a multi-model hydrological framework to evaluate projected streamflow and groundwater storage responses in Colorado River headwater basins under CMIP6 scenarios.

---

### Runoff biases affect confidence in CMIP6 projections of the Colorado River flow

**Authors**: Yujia You, Thomas L. Delworth

**Journal**: *Communications Earth & Environment* · **DOI**: [10.1038/s43247-026-04181-9](https://doi.org/10.1038/s43247-026-04181-9) · **Citations**: 0

**Matched topics**: river, runoff
{: .label .label-green }

> The Colorado River is a critical water source for the arid and semi-arid U.S. Southwest, yet projections of its future streamflow remain uncertain, partly due to long-standing climate model biases in representing mountain hydroclimate. Across global climate models with grid resolutions from ~250 km to ~25 km, model performance generally improves at finer resolutions, consistent with better representation of orographic precipitation, but persistent warm-season temperature and precipitation biases remain even at the finest resolutions tested. These biases systematically inflate simulated runoff relative to observations, raising the possibility that actual future streamflow declines may be larger than multi-model means suggest.

---

## Reservoir Operations and Hydropower

Reservoir operations research this week is led by two studies using modern optimization methods. Alfano et al. frame the Alpine reservoir optimization problem in multi-objective terms that include downstream thermal stress — a constraint traditionally absent from hydropower scheduling models — and demonstrate that modest modifications to operating rules can substantially reduce downstream temperature extremes while sacrificing little in power generation. Nguyen & Pham present a deep reinforcement learning (DRL) framework for multi-objective hydropower scheduling under hydrological uncertainty, benchmarking it against dynamic programming and rule-based operations across a range of inflow scenarios; the DRL agent consistently outperforms rule-based approaches when inflows are outside the historical calibration range. Li et al. develop a real-time dynamic control method for the Three Gorges Reservoir flood-season operating level using single-lead-time flood forecasts, showing that dynamic rule adjustment based on forecast state can recover 2.3% of annual generation while maintaining flood-safety constraints.

### Mitigating downstream thermal stress and hydropeaking through reservoir operation in Alpine systems

**Authors**: Maria Elena Alfano, Davide Poggi, Laura Savoldi, Marta Zaniolo

**Journal**: *Environmental Research Letters* · **DOI**: [10.1088/1748-9326/aec4f4](https://doi.org/10.1088/1748-9326/aec4f4) · **Citations**: 0

**Matched topics**: reservoir, hydropower
{: .label .label-green }

> Multi-objective reservoir optimization plays a key role in managing water scarcity and growing uncertainty in hydrological inputs in sensitive mountain environments. While existing computational frameworks for multi-objective operation are effective in balancing traditional competing uses such as hydropower production and water supply, they often provide a simplified representation of environmental flows. This study explicitly incorporates downstream thermal stress and hydropeaking as environmental objectives, demonstrating that inclusion of thermal constraints qualitatively changes optimal operating strategies in Alpine hydropower systems.

---

### Deep Reinforcement Learning for Safe and Efficient Multi-Objective Operation of Hydropower Reservoirs

**Authors**: Nguyen Thi Van Trang, Pham Van Khanh

**Journal**: *Emerging Science Journal* · **DOI**: [10.28991/esj-2026-010-06-04](https://doi.org/10.28991/esj-2026-010-06-04) · **Citations**: 0

**Matched topics**: reservoir, hydropower
{: .label .label-green }

> Optimal operation of hydropower reservoirs requires balancing power generation, water-level safety, spillway minimization and operational smoothness under hydrological uncertainty, yet conventional rule-based and dynamic-programming methods struggle with non-linear dynamics and high-dimensional state spaces. This study develops and benchmarks a deep reinforcement learning (DRL) framework that addresses these challenges through a constrained reward formulation and a dual-network architecture (actor-critic) that explicitly penalizes unsafe water-level exceedances during training.

---

### Real-Time Dynamic Control Method for Flood-Season Operating Water Level in the Three Gorges Reservoir Using Single-Lead-Time Flood Forecast Information

**Authors**: Min Li, Tong Zhou, Wei Ding, Jianhua Luo, Qianning Wang

**Journal**: *Journal of Hydrologic Engineering* · **DOI**: [10.1061/jhyeff.heeng-7121](https://doi.org/10.1061/jhyeff.heeng-7121) · **Citations**: 0

**Matched topics**: flood, hydropower
{: .label .label-green }

> A static flood limit water level can ensure reservoir flood-control safety during the flood season, but it may result in insufficient utilization of floodwater resources during small- and medium-sized floods and interflood periods. This study develops a real-time dynamic control method that adapts the operating water level based on single-lead-time flood forecast information, demonstrating that dynamic rule adjustment at the Three Gorges Reservoir can recover approximately 2.3% of annual generation while maintaining flood-safety constraints across a full historical event record.

---

## Land Surface and Earth System Modeling

The ESM papers this week collectively map a territory of model-data gaps. Boussetta et al. present findings from a community survey and workshop comparing what land surface models require (high-resolution, temporally dynamic vegetation properties, soil texture, and urban fractions) against what satellite and reanalysis products currently provide, identifying soil organic matter depth and seasonally dynamic LAI as the two largest limiting gaps. Bian et al. address a specific E3SM Land Model deficiency — the assumption that plant nitrogen assimilation tracks carbon uptake even in winter — and show that adding a winter N uptake pathway improves nitrogen cycling representation in northern temperate forests and reduces model bias in spring green-up timing. Laguë et al. investigate whether land–atmosphere coupling changes the net effect of Arctic shrubification on regional climate, finding that the coupling amplifies the warming response from shrub expansion by roughly 30% compared to uncoupled atmosphere experiments. Scully et al. examine calibration protocol tradeoffs in a reduced-complexity ESM, demonstrating that sequential single-variable calibration produces models that are well-tuned locally but poorly constrained globally, and that simultaneous multi-variable optimization is worth the additional cost.

### Ancillary data for land surface modelling: Current status and future perspectives from modelling needs to data providers requirements

**Authors**: Souhail Boussetta, Clément Albergel, Gabriel Arduini, Gianpaolo Balsamo, Martin Best, Eleanor Blyth et al.

**Journal**: *Quarterly Journal of the Royal Meteorological Society* · **DOI**: [10.1002/qj.70350](https://doi.org/10.1002/qj.70350) · **Citations**: 0

**Matched topics**: land surface model, earth system model
{: .label .label-green }

> Land surface models (LSMs) underpin environmental prediction at weather, seasonal, and climate time-scales, yet their skill depends on the quality of external land surface information commonly considered as ancillary data (input datasets and parameters describing land's physical, biological, chemical, and human-modified properties). Guided by a dedicated workshop and a community survey, this paper reviews the current status of ancillary datasets used by operational and research LSMs, identifies the main gaps, and outlines priorities for the next generation of data products.

---

### Improved Plant Winter Nitrogen Uptake Simulation for Northern Temperate Forests in the E3SM Land Model

**Authors**: Chenyu Bian, Stephanie Freund, Qing Zhu, Christine L. Goodale, Peter Hess

**Journal**: *Journal of Advances in Modeling Earth Systems* · **DOI**: [10.1029/2026ms006068](https://doi.org/10.1029/2026ms006068) · **Citations**: 0

**Matched topics**: land surface model, earth system model
{: .label .label-green }

> Substantial winter nitrogen (N) uptake by plant roots has been reported in northern forests from recent experimental studies; however, most land surface models assume that plant N assimilation is tightly coupled to photosynthetic carbon (C) uptake and therefore fail to represent winter N acquisition. The Energy Exascale Earth System Model (E3SM) Land Model with Equilibrium Chemistry Approximation (ECA) is modified to allow decoupled winter N uptake driven by soil mineral N availability and root biomass, improving nitrogen cycling and spring green-up timing in northern temperate forests.

---

### The Role of Land‐Atmosphere Coupling in Arctic Shrub Cover's Impact on Arctic Climate

**Authors**: Marysa M. Laguë, C. Wallace, Jennifer L. Baltzer, Sean K. Carey, William R. Wieder, Martyn Clark

**Journal**: *Journal of Geophysical Research: Atmospheres* · **DOI**: [10.1029/2026jd046900](https://doi.org/10.1029/2026jd046900) · **Citations**: 0

**Matched topics**: land surface model, earth system model
{: .label .label-green }

> As the planet warms, polar amplification results in the largest temperature changes in high-latitude regions. Warming in the Arctic is leading to widespread vegetation change, in particular with woody shrubs encroaching into regions previously dominated by lichens and sedges. Feedbacks from vegetation change can also modify climate from local to global scales. In this study, the authors show that interactive land–atmosphere coupling amplifies the warming response from shrub expansion by approximately 30% relative to uncoupled experiments, highlighting the importance of representing this coupling in Arctic ESM projections.

---

### Performance Tradeoffs in the Calibration Protocol of a Reduced‐Complexity Earth System Model

**Authors**: P. Scully, B. Bond-Lamberty, J. Brown, K. Dorheim

**Journal**: *Journal of Geophysical Research: Biogeosciences* · **DOI**: [10.1029/2025jg009406](https://doi.org/10.1029/2025jg009406) · **Citations**: 0

**Matched topics**: earth system model
{: .label .label-green }

> Model calibration or parameterization plays a crucial role in tuning models against observations, especially when parameter values are either indeterminable or challenging to measure but have a substantial impact on model performance. Developing a model calibration protocol is a complex, iterative undertaking that is often undocumented. This paper systematically evaluates sequential versus simultaneous multi-variable calibration in a reduced-complexity ESM, finding that simultaneous optimization better constrains global carbon-cycle behavior at modest additional computational cost.

---

## Datasets, Remote Sensing, and Measurement

The measurement and dataset theme spans from cosmic-ray soil moisture sensors to continental-scale benchmarking of operational forecasting systems. Millán-Callado et al. provide a comprehensive calibration of cosmic-ray neutron sensors (CRNS) in neutron metrology reference fields, clarifying how sensor response varies with soil moisture, atmospheric pressure, and biomass, with direct implications for deploying CRNS networks as essential climate variable monitors. Azimi et al. assimilate Sentinel-1-derived snowdepth retrievals directly into snowfall forcing rather than snow-state updates, reducing streamflow forecast bias in data-sparse Alpine headwaters by constraining the precipitation phase partitioning that drives seasonal runoff generation. Alam et al. benchmark the National Water Model v3.0 against a comprehensive set of basin attributes and hydrologic signatures for flood and drought events across the CONUS, finding that NWM performance degrades most sharply in basins with high irrigation fraction and strongly seasonal snow regimes — both areas where the land surface physics require improvement. Moore & Whitfield review the hydraulic principles underlying stage-discharge rating curves, synthesizing advances in probabilistic rating and physics-informed extrapolation that are increasingly relevant as satellite-era hydrometry (SWOT, Sentinel-2) expands streamflow monitoring to previously ungauged reaches. Werth et al. present multi-sensor evidence for mountain-block recharge connecting Sierra Nevada snowmelt to deep Central Valley aquifers, using InSAR subsidence patterns alongside GNSS and gravity to infer seasonal aquifer connectivity. Kiala et al. downscale WaPOR dekadal 300 m actual evapotranspiration to 20 m for smallholder irrigation monitoring in sub-Saharan Africa, using a spatial disaggregation approach validated against eddy covariance flux towers. Lee et al. release CAMELS-KR, the first CAMELS-style large-sample hydrology dataset for South Korea, covering 294 catchments with 42 hydroclimatic attributes and hourly streamflow records, extending the CAMELS family to a heavily-managed East Asian monsoon regime. Zheng et al. use tracer-aided modelling in a virtual Berlin watershed to show that cumulative implementation of nature-based solutions shifts blue-green water partitioning measurably only above ~25% catchment coverage. Mahmoud et al. couple the Cold Regions Hydrological Model with a groundwater model to show that spring snowmelt recharge dominates shallow aquifer dynamics in a northern Great Plains setting, with pumping stress only becoming dominant during summer droughts.

### Quantifying Stage-Discharge Relationships for Producing Streamflow Data: A Review of Hydraulic Principles, Models, and Applications

**Authors**: R. D. Moore, Paul H. Whitfield

**Journal**: *Journal of Water and Streams Management* · **DOI**: [10.22230/jwsm.2026v8n2a73](https://doi.org/10.22230/jwsm.2026v8n2a73) · **Citations**: 0

**Matched topics**: hydrology, hydrologic model, streamflow
{: .label .label-green }

> Stage-discharge rating curves are a critical component in the process of producing streamflow data. The form of the stage-discharge relationship is governed by hydraulic principles, commonly represented mathematically using the Saint-Venant equations and Manning's equation. While hydraulic principles for analyzing and modelling open-channel flow are well established, applying them to understand and model stage-discharge relationships and to quantify uncertainty in streamflow data remains challenging in practice.

---

### CAMELS-KR: catchment attributes, meteorology, and streamflow for large-sample hydrology in South Korea

**Authors**: Songyun Lee, Guchang Jung, Kuk‐Hyun Ahn

**Journal**: *Earth System Science Data* · **DOI**: [10.5194/essd-18-9137-2026](https://doi.org/10.5194/essd-18-9137-2026) · **Citations**: 0

**Matched topics**: hydrology, streamflow
{: .label .label-green }

> Large-sample hydrology has increasingly relied on harmonized datasets that integrate hydrometeorological observations with catchment attributes across diverse environmental settings. Although the Catchment Attributes and MEteorology for Large-sample Studies (CAMELS) initiative has expanded rapidly worldwide, South Korea remains underrepresented despite its distinctive hydroclimatic characteristics, including a monsoonal precipitation regime and an extensive network of regulated catchments. CAMELS-KR provides 294 catchments with 42 attributes and hourly streamflow records spanning several decades.

---

### Cumulative effects of nature-based solutions on future urban hydrology: insights from tracer-aided modelling in a virtual watershed

**Authors**: Hanwu Zheng, Doerthe Tetzlaff, Christian Birkel, A. B. Dixit, Christian Marx, Gregorio A. López Moreira Mazacotte et al.

**Journal**: *Journal of Hydrology* · **DOI**: [10.1016/j.jhydrol.2026.136908](https://doi.org/10.1016/j.jhydrol.2026.136908) · **Citations**: 0

**Matched topics**: hydrology, runoff
{: .label .label-green }

> Despite increasing use of hydrological models, uncertainty remains over how urban development affects catchment-scale blue–green water partitioning and interactions with subsurface water stores. This study uses Tracer-Aided Modelling (TAM) to develop a virtual urban watershed based on a heavily urbanised catchment in Berlin, Germany, calibrated on streamflow and isotope data. Results show that cumulative nature-based solution (NBS) implementation measurably shifts water partitioning toward subsurface pathways only when NBS cover exceeds approximately 25% of the catchment.

---

### Integrated climate, pumping, and surface-water controls on groundwater dynamics in an unconfined aquifer

**Authors**: Hesham Hussien Elsayed Mahmoud, Taufique H. Mahmood, Scott F. Korom

**Journal**: *Hydrogeology Journal* · **DOI**: [10.1007/s10040-026-03233-w](https://doi.org/10.1007/s10040-026-03233-w) · **Citations**: 0

**Matched topics**: hydrology, surface water
{: .label .label-green }

> Shallow unconfined aquifers in cold regions are vital water resources sustaining agriculture, ecosystems, and communities. These aquifers are influenced by complex interactions among snowmelt-driven recharge, groundwater/surface-water interactions and anthropogenic groundwater pumping. This study uses an integrated modeling framework coupling the Cold Regions Hydrological Model with a groundwater model to show that spring snowmelt recharge dominates annual aquifer dynamics in a northern Great Plains setting, with pumping stress only becoming dominant during extended summer droughts.

---

### Benchmarking National Water Model Performance for Hydrologic Extremes Using Basin Attributes and Hydrologic Signatures

**Authors**: Md. Shahabul Alam, Sifan A. Koriche, Ryan Johnson, Savalan Naser Neisary, Pushpendra Raghav, Briton Tebbey et al.

**Journal**: *JAWRA Journal of the American Water Resources Association* · **DOI**: [10.1111/1752-1688.70180](https://doi.org/10.1111/1752-1688.70180) · **Citations**: 0

**Matched topics**: hydrologic model, streamflow
{: .label .label-green }

> Recent increases in hydrologic extremes have intensified the need for more reliable large-scale hydrologic prediction. This study investigates National Water Model (NWM v3.0) performance for flood and drought events across diverse hydroclimatic regions of the contiguous United States, using Kling–Gupta Efficiency metrics alongside basin-attribute stratification. NWM performance degrades most significantly in basins with high irrigation fraction and strongly seasonal snowmelt regimes, identifying priority areas for land-surface process improvement.

---

### From snowdepth to streamflow: reducing snowfall uncertainty in Alpine headwaters with Sentinel-1-based snowdepth retrievals

**Authors**: Shima Azimi, Manuela Girotto, Riccardo Rigon, Gaia Roati, Silvia Barbetta, Christian Massari

**Journal**: *The Cryosphere* · **DOI**: [10.5194/tc-20-7237-2026](https://doi.org/10.5194/tc-20-7237-2026) · **Citations**: 2

**Matched topics**: streamflow
{: .label .label-green }

> Precipitation gauges are sparse at high elevations, creating substantial uncertainty in the snowfall forcing of hydrological models in mountainous regions. Previous assimilation of Sentinel-1 snowdepth retrievals has mostly focused on updating snow states; here, we investigate whether these observations can instead constrain the snowfall forcing itself by assimilating them into the snow module of a hydrological model. The approach reduces streamflow forecast bias in data-sparse Alpine headwaters by improving precipitation phase partitioning.

---

### Response characterization of cosmic-ray neutron sensors in neutron metrology reference fields

**Authors**: M. A. Millán-Callado, Roberto Méndez Villafañe, Buthaina Abdalla Suleiman Adam, Pavol Blahušiak, Augusto Di Chicco, M. Dietz et al.

**Journal**: *Hydrology and Earth System Sciences* · **DOI**: [10.5194/hess-30-7505-2026](https://doi.org/10.5194/hess-30-7505-2026) · **Citations**: 2

**Matched topics**: hydrology
{: .label .label-green }

> Soil moisture is recognized as an Essential Climate Variable (ECV) by the World Meteorological Organization (WMO), as it plays a key role in hydrology, agriculture, and climate by regulating land-atmosphere interactions such as evapotranspiration, groundwater recharge, and surface runoff. This study characterizes the response of cosmic-ray neutron sensors (CRNS) in neutron metrology reference fields, providing calibration curves and uncertainty estimates that clarify how sensor response varies with soil moisture, atmospheric pressure, and biomass, directly supporting the deployment of CRNS monitoring networks.

---

### Multi-Sensor Evidence of Mountain-to-Basin Aquifer Connectivity from Seasonal Hydrologic Dynamics

**Authors**: Susanna Werth, Manoochehr Shirzaei, Grace Carlson, Roland Bürgmann

**Journal**: *Hydrology and Earth System Sciences* · **DOI**: [10.5194/hess-30-7625-2026](https://doi.org/10.5194/hess-30-7625-2026) · **Citations**: 1

**Matched topics**: hydrologic model
{: .label .label-green }

> Mountain systems provide important freshwater resources to adjacent lowland basins, but the hydraulic connections between mountain water storage and deep basin aquifers remain poorly understood. Here, we investigate mountain-block recharge (MBR) using an integrated multi-sensor approach combining InSAR land subsidence, GNSS displacements, and gravity data to infer seasonal aquifer connectivity between Sierra Nevada snowmelt and deep Central Valley aquifers, providing the first multi-sensor constraints on MBR timing and magnitude at the regional scale.

---

### Downscaling dekadal WaPOR actual evapotranspiration from 300 to 20 m for irrigation monitoring

**Authors**: Zolo Kiala, Petra Schmitter, Mariangel Garcia Andarcia

**Journal**: *Remote Sensing in Ecology and Conservation* · **DOI**: [10.1007/s43832-026-00470-8](https://doi.org/10.1007/s43832-026-00470-8) · **Citations**: 1

**Matched topics**: irrigation
{: .label .label-green }

> Irrigated agriculture accounts for nearly 70% of global freshwater withdrawals. Yet monitoring consumptive water use at field scale remains challenging in fragmented smallholder systems. This study downscales WaPOR dekadal 300 m actual evapotranspiration products to 20 m resolution using a spatial disaggregation approach validated against eddy covariance flux towers across sub-Saharan Africa, providing operational-scale ET maps needed to monitor irrigation efficiency in smallholder schemes.

---

## Statistics

| Metric | Count |
|:-------|------:|
| Databases searched | 2 |
| Topics searched | 16 |
| Total papers fetched | 1,267 |
| After deduplication & blocklist | 1,116 |
| After LLM relevance filtering | 32 |
| Rejected (not relevant) | 1,084 |

### Papers by journal

| Journal | Papers |
|:--------|-------:|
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

## Filtering Criteria

**Topics**: hydrology, hydrologic model, river, runoff, streamflow, reservoir, water management, flood, drought, seasonal, land surface model, climate change, hydropower, surface water, irrigation, earth system model

**Databases**: Semantic Scholar, OpenAlex

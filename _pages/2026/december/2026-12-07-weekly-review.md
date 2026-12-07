---
layout: default
title: "Week 48 (Nov 23 - Nov 30), 22 papers"
parent: December
grand_parent: "2026"
nav_order: 33
date: 2026-12-07
categories: [weekly, 2026, december]
tags: [hydrology, literature-review, research]
paper_count: 22
highlight: "Science documents the largest global-scale synchronized decline of streamflow and surface water storage since 1991 during the 2023–2024 record warming, with South America accounting for 70% of the signal."
lang: en
lang_link: /zh/2026/december/2026-12-07-weekly-review
---

# Weekly Literature Review
{: .no_toc }

**Week 48** · Nov 23–Nov 30, 2026
{: .text-grey-dk-000 }

**22** relevant papers found across **6** themes
{: .fs-5 .fw-300 }

## Executive Summary

The week of November 23–30 delivered a landmark result in global hydrology: Zhang et al. (Science) document an abrupt, globally synchronized decline in streamflow and surface water storage during the 2023–2024 record-warm period—the largest reduction since 1991—driven by compound El Niño and tropical warming, with South America contributing over 70% of the global signal. On the modeling side, Bogenschutz et al. (GMD) demonstrate fully interactive land–atmosphere coupling within E3SM single-column and convection-permitting configurations, while Rodell et al. (JHM) provide an updated overview of the GLDAS multi-model data system now approaching 25 years of operation. Neural-operator approaches for large-scale flood routing continue to mature, with the GRL paper on River-GFNO showing 25–155× speedup over Muskingum–Cunge at continental scale.

---

## Table of Contents
{: .no_toc .text-delta }

1. TOC
{:toc}

---

## Earth System and Land Surface Modeling

The week saw three significant contributions to the earth system and land surface modeling community. Bogenschutz et al. address a long-standing limitation of E3SM process studies: single-column and doubly-periodic convection-permitting runs have historically used prescribed surface fluxes, decoupling the atmosphere from realistic land feedbacks. Their new workflow enables fully coupled ELM-ELM land simulations in both E3SM-SCM and DP-SCREAM, showing that interactive land alters boundary layer development, low cloud fraction, and precipitation diurnal cycles in ways that prescribed fluxes cannot reproduce. For users who run E3SM process configurations for parameterization development, this is a direct upgrade in physical consistency. Rodell et al. provide a timely overview of GLDAS, whose version-2 suite now spans three land surface models (Noah, VIC, CLSM), three forcing datasets, and near-global 0.25° and 1° outputs—with GRACE/GRACE-FO TWS assimilation in one variant—making it one of the most widely used multi-model land data products in operational and research hydrology. Modiri et al. complete the trio with a nuanced assessment of where high-resolution earth observation products actually improve 1-km streamflow simulations across data-rich (Europe) and data-scarce (Africa) basins: satellite precipitation shows variable but often positive impact as both forcing and calibration target, while EO-based evapotranspiration proves more reliably useful for subsurface parameter calibration.

### Assessing the Added Value of Earth Observations for Multi-Model Kilometer-Scale Hydrological Modeling Across Contrasting Basins

**Authors**: Ehsan Modiri, Oldřich Rakovec, Pallav Kumar Shrestha, Almudena García-García, Leandro Avila, Katie R. Blackford et al.

**Journal**: *Water Resources Research* · **DOI**: [10.1029/2025wr042446](https://doi.org/10.1029/2025wr042446) · **Citations**: 3

**Matched topics**: hydrology, hydrologic model, streamflow, land surface model, earth system model
{: .label .label-green }

> Earth observation (EO) products provide spatially and temporally detailed information on key water-cycle processes, yet their value for improving hydrological and land-surface model simulations remains uncertain. Here, we evaluate high-resolution EO data for daily streamflow simulations at 1 km resolution across contrasting hydroclimatic and data-density regimes in Europe and Africa, using up to five model structures. We explore two complementary pathways: replacing conventional meteorological forcing with EO-based precipitation, and using EO-based evapotranspiration as a calibration target.

---

### Interactive Land in E3SM Process-Level Models: Impacts of Land–Atmosphere Coupling in SCM and DP-SCREAM

**Authors**: Peter Bogenschutz, Yunyan Zhang, Hsi-Yen Ma, Cheng Tao, Shaocheng Xie

**Journal**: *Geoscientific Model Development* · **DOI**: [10.5194/gmd-19-11351-2026](https://doi.org/10.5194/gmd-19-11351-2026) · **Citations**: 0

**Matched topics**: land surface model, earth system model
{: .label .label-green }

> Process-level modeling is central to diagnosing and improving atmospheric parameterizations in Earth system models, yet continental single-column and convection-permitting process configurations are often run with prescribed surface fluxes, limiting realism and consistency with fully coupled global simulations. Here we develop, document, and demonstrate a reproducible workflow to enable fully interactive land–atmosphere coupling in both the E3SM single-column model (E3SM SCM) and the doubly periodic configuration of SCREAM (DP-SCREAM). The approach leverages a multi-year offline-forced E3SM/ELM simulation to prescribe time-evolving land states, which are then used as initial conditions for interactive land-atmosphere integrations.

---

### Overview of Global Land Data Assimilation System Datasets and Ongoing Development

**Authors**: M. Rodell, Hiroko Kato Beaudoing, S.V. Kumar, B. Li, Kristi R. Arsenault, A. Getirana et al.

**Journal**: *Journal of Hydrometeorology* · **DOI**: [10.1175/jhm-d-26-0052.1](https://doi.org/10.1175/jhm-d-26-0052.1) · **Citations**: 0

**Matched topics**: land surface model, earth system model
{: .label .label-green }

> The Global Land Data Assimilation System (GLDAS) has evolved significantly since version 1 first began delivering data in 2002. Using the Land Information System (LIS) software as its foundation, GLDAS version 2 currently encompasses three land surface models with three different sets of forcing data, producing near global (60°S–90°N) output grids at 0.25° and 1.0° resolutions. GRACE and GRACE-FO terrestrial water storage data assimilation is included in one of the simulations. Surface water dynamic variables derived from runoff routing are now also included.

---

## Neural Operators and Machine Learning for Flood Routing and Streamflow Prediction

Machine learning surrogate and neural operator approaches for large-scale hydrologic prediction continued to advance this week across four papers covering continental flood routing, spatially-explicit inundation modeling, data assimilation, and graph-network forecasting for the Tibetan Plateau. The River-GFNO paper by Shen et al. (GRL) is the week's methodological standout in this theme: by reformulating Muskingum-Cunge routing as a learned mixture of linear spectral regimes solved in parallel, they achieve 25–155× speedup over classical MC routing while maintaining NSE > 0.99 across the Mississippi River Basin—a potential enabler for real-time continental-scale warning systems and differentiable hybrid training. Behroozi et al. (HESS) take a complementary approach at the inundation scale, developing a multi-resolution deep learning framework that simultaneously captures basin-scale wave propagation and fine-scale inundation boundaries without sacrificing physical consistency. The evolutionary particle filter approach of Rezaei Aderyani et al. (WRR) demonstrates that combining evolvability-based sampling with a process-based model (mHM) substantially improves streamflow prediction skill, particularly for extreme events. Zhao et al. (JoH) address the unique challenge of dendritic river routing on the Tibetan Plateau, coupling a directed HydroBASINS routing graph with a Granger-screened atmospheric dependency graph inside a multiscale Graph U-Net that achieves R² > 0.90 for multiple land-surface variables at a 3-day forecast horizon.

### Continental-Scale Dynamic Flood Routing via Graph Fourier Neural Operator

**Authors**: Chaopeng Shen, Wencong Yang, Haoyu Ji

**Journal**: *Geophysical Research Letters* · **DOI**: [10.1029/2026gl124623](https://doi.org/10.1029/2026gl124623) · **Citations**: 0

**Matched topics**: flood
{: .label .label-green }

(Also featured in daily harvest on 2026-11-25)

> Accurate and timely flood forecasting for large river networks requires fast routing. Muskingum–Cunge (MC) routing captures nonlinear flood dynamics but its sequential time stepping can create barriers to near-real-time warnings and hybrid training. We present River-GFNO, a graph-structured, space-time-decoupled surrogate that approximates MC as a learned mixture of linear regimes, each solved spectrally in parallel. A temporal convolutional neural network blends regimes based on routed flow magnitude, capturing flow-dependent celerity. River-GFNO achieves 25–155× speedup over MC routing while maintaining NSE = 0.995 across the 1,170-segment Mississippi River Basin network.

---

### Physically Anchored Multi-Resolution Neural Operator Framework for Flood Inundation Prediction

**Authors**: Abdolmehdi Behroozi, Kathryn Lawson, Chaopeng Shen

**Journal**: *Hydrology and Earth System Sciences* · **DOI**: [10.5194/hess-30-7345-2026](https://doi.org/10.5194/hess-30-7345-2026) · **Citations**: 1

**Matched topics**: flood
{: .label .label-green }

> Accurate flood inundation modeling using high-resolution hydrodynamic simulations is computationally demanding, limiting their use for large-scale analysis and rapid scenario evaluation. Although machine learning surrogates have been developed, many struggle to reproduce the full spatiotemporal evolution of flood dynamics while maintaining physically meaningful behavior across spatial scales. This study presents a multi-resolution deep learning framework for rapid shallow-water equation emulation that simultaneously captures basin-scale wave propagation and fine-scale inundation boundaries.

---

### Evolutionary Particle Filter Data Assimilation With a Complex Process-Based Hydrologic Model for Enhancing Streamflow Prediction

**Authors**: Fatemeh Rezaei Aderyani, M. Farahani, A. Wood, N. Mizukami, H. Moradkhani

**Journal**: *Water Resources Research* · **DOI**: [10.1029/2026wr043970](https://doi.org/10.1029/2026wr043970) · **Citations**: 0

**Matched topics**: hydrologic model, streamflow
{: .label .label-green }

> Accurate streamflow prediction remains fundamental for water resources management, flood forecasting applications, and climate adaptation strategies. Physics-based hydrological models provide process understanding and spatial transferability, yet uncertainties in model structure, initial conditions, parameter values, and meteorological inputs limit prediction reliability. This research develops and evaluates a data assimilation approach integrating the Evolutionary Particle Filter (EPF) with the mesoscale Hydrological Model (mHM), demonstrating improved streamflow prediction skill particularly for extreme events.

---

### TP-HM: A Dual-Graph Framework for Hydroclimatic Forecasting over the Tibetan Plateau

**Authors**: Chensong Zhao, Qihua Ke, Shutong Liu, Randongfang Wei, Jinqiang Wang, Jingwei Huang et al.

**Journal**: *Journal of Hydrology* · **DOI**: [10.1016/j.jhydrol.2026.136895](https://doi.org/10.1016/j.jhydrol.2026.136895) · **Citations**: 0

**Matched topics**: runoff
{: .label .label-green }

> Hydroclimatic forecasting over the Tibetan Plateau is constrained by dendritic river routing and non-local atmospheric dependencies that are poorly represented by regular-grid models. The Tibetan Plateau Hydrosphere Model (TP-HM) couples a directed HydroBASINS river-routing graph with a Granger-screened lagged-dependency graph within a multiscale Graph U-Net. Using a 15-day input window, TP-HM predicts 32 reanalysis-consistent hydroclimatic variables for a 3-day horizon over 10,159 level-9 sub-basins, achieving R² above 0.90 for several persistent land-surface variables during 2014–2020 evaluation.

---

## Drought Dynamics across Scales

Four papers this week collectively paint a detailed picture of drought propagation, attribution, and consequences at scales ranging from vadose-zone mechanics to global surface water. The Science paper by Zhang et al. is the most broadly significant: using 150 major river basins and over 1.2 million satellite-monitored water bodies, they show that the 2023–2024 record-warm period triggered the largest global-scale synchronized decline of streamflow and surface water storage since at least 1991, driven not simply by temperature but by compound El Niño plus tropical North Atlantic warming that suppressed precipitation over South America. At the other end of the scale, Yuan et al. (GRL) use a coupled unsaturated–saturated flow model to show that groundwater drought propagation is governed by a vadose zone storage-transmission trade-off: thicker vadose zones increase drought duration and recovery time, while higher hydraulic conductivity shortens persistence and increases event frequency—a mechanistic explanation for the often-observed 3–12 month lag between meteorological and groundwater drought. Keune et al. (NatComm) take a moisture-tracking approach to the world's 20 most important water towers, finding that during droughts, local moisture recycling—the fraction of precipitation originating from the water tower itself—increases substantially as large-scale atmospheric moisture supply declines, partially compensating but ultimately unable to offset the precipitation deficit. Wang et al. (ERL) provide a global multi-model drought projection framework under SSP1-2.6, SSP2-4.5, and SSP5-8.5, showing that non-stationary thresholds substantially revise the magnitude and geographic pattern of projected drought frequency compared to classical static methods.

### Abrupt Surface Water Decline during 2023–2024 Record Warming

**Authors**: Yongqiang Zhang, Xian Wang, Jun Xia, Congcong Li, X. Li, Zhenwu Xu et al.

**Journal**: *Science* · **DOI**: [10.1126/science.aei2575](https://doi.org/10.1126/science.aei2575) · **Citations**: 1

**Matched topics**: hydrology, streamflow, surface water
{: .label .label-green }

> Global warming is expected to accelerate the hydrological cycle, yet its impact on terrestrial water availability is uncertain. Using assimilated streamflow observations from 150 major basins and satellite data for over 1.2 million water bodies, we show a global-scale synchronized decline of streamflow and surface water storage during the 2023–2024 record-warm period, the largest reduction since 1991. South America accounted for 70.4 ± 4.2% of the global streamflow decline. This abrupt depletion was driven by compound ocean-atmosphere forcing, in which concurrent El Niño and tropical North Atlantic warming suppressed precipitation across the Americas and beyond.

---

### Increased Moisture Recycling over the World's Water Towers during Droughts

**Authors**: Jessica Keune, Manuela I. Brunner, Akash Koppa

**Journal**: *Nature Communications* · **DOI**: [10.1038/s41467-026-78573-y](https://doi.org/10.1038/s41467-026-78573-y) · **Citations**: 0

**Matched topics**: water management, drought
{: .label .label-green }

> Mountain regions supply around 22% of the world's population with freshwater, but their glaciers and snowpacks are diminishing as we progress into a warmer future. Hence, precipitation over these water towers is becoming increasingly important. Here, we determine the origins of precipitation and unravel local and remote drivers of droughts over the 20 most important water towers worldwide. Using a moisture tracking framework constrained by satellite observations, we estimate water tower self-supply and find that moisture recycling increases substantially during droughts, as large-scale atmospheric supply declines.

---

### Projection and Uncertainty Quantification of Global Hydrological Drought from a Non-Stationary Perspective

**Authors**: Menghao Wang, Huan Wu, Youlong Xia

**Journal**: *Environmental Research Letters* · **DOI**: [10.1088/1748-9326/aec617](https://doi.org/10.1088/1748-9326/aec617) · **Citations**: 0

**Matched topics**: hydrologic model, drought
{: .label .label-green }

> Comprehensive projections and uncertainty quantification of global hydrological drought from a non-stationary perspective remain limited. We develop a time-varying threshold level (TLvar) method within a deconstruct-reshape framework to assess non-stationary hydrological drought. We apply the TLvar method to a multi-model experiment covering six global hydrological models driven by five bias-corrected global climate models under three shared socio-economic pathways (SSPs). Comparison with the traditional time-invariant threshold method shows that TLvar substantially revises projected drought frequency across many regions, particularly in the tropics.

---

### Vadose Zone Storage and Hydraulic Transmission Govern Groundwater Drought Propagation

**Authors**: Haochen Yuan, Xiuyu Liang, Jianli Chen, Chengyan Wen, Yunqiu Zhou, Chunmiao Zheng

**Journal**: *Geophysical Research Letters* · **DOI**: [10.1029/2026gl126423](https://doi.org/10.1029/2026gl126423) · **Citations**: 0

**Matched topics**: drought
{: .label .label-green }

> Groundwater drought is characterized by prolonged persistence and delayed recovery, reflecting slow propagation of meteorological drought through the subsurface. However, the mechanisms governing this propagation remain poorly understood. A coupled unsaturated-saturated flow model is developed to show that groundwater drought propagation is governed by a vadose zone storage and transmission trade-off. A thicker vadose zone increases drought duration, severity, recovery time, and propagation time, whereas higher conductivity shortens drought persistence, promotes more frequent events, and accelerates recovery.

---

## Climate Change Impacts on Water Balance

Four papers this week address distinct mechanisms by which climate change—through CO₂, temperature, and precipitation shifts—alters the terrestrial water balance. Xu et al. (ERL) disentangle three CO₂ pathways (radiative warming, vegetation physiological response, and their nonlinear interaction) across 38 major river basins using CMIP6 factorial experiments: the physiological pathway dominates runoff increases in arid basins by reducing plant transpiration, while the radiative pathway drives increased evapotranspiration in humid basins, with the two effects partially canceling in mid-latitude basins and creating strongly basin-specific net responses. Schneider et al. (HESS) show that in a temperate setting (Denmark), climate change doesn't just shift mean water balance—it intensifies seasonal hydrological contrasts, bringing wetter winters and drier summers that increase both flood risk and summer water stress simultaneously, with integrated groundwater-surface water modeling capturing feedbacks that lumped catchment models miss. Jiang et al. (JCli) document a regime shift in Tibetan Plateau snow drought: before 2010, precipitation-deficit ("dry") droughts dominated; after 2010, temperature-driven ("warm") snow droughts became dominant, with direct consequences for downstream water supply timing and magnitude. Roque and Valmassoi (HESS) provide the first multi-year, continent-spanning convection-permitting simulation of irrigation impacts across Europe, finding that irrigation modifies surface energy balance and precipitation patterns at scales extending well beyond irrigated areas, with implications for regional climate model simulations that do not account for irrigation.

### Attributing Projected Evapotranspiration and Runoff Changes to CO₂ Effect Pathways under Increasing Atmospheric CO₂ across Global Large River Basins

**Authors**: Jialing Xu, Ran Lv, Shanlei Sun, Qianrong Ma, Yi Y. Liu, Jinjian Li et al.

**Journal**: *Environmental Research Letters* · **DOI**: [10.1088/1748-9326/aec312](https://doi.org/10.1088/1748-9326/aec312) · **Citations**: 0

**Matched topics**: hydrology, runoff
{: .label .label-green }

> Atmospheric CO₂ affects terrestrial hydrology through radiative (RAD), vegetation physiological (BGC), and nonlinear interaction (INT) pathways, yet how these pathways drive future evapotranspiration (ET) and runoff (Q) remains poorly understood. We combine idealized CO₂ factorial experiments from six CMIP6 Earth System Models with a Budyko-based water-balance framework to quantify pathway contributions to projected ET and Q changes across 38 major global river basins and identify their associated hydrological controlling factors.

---

### Climate Change Intensifies Hydrological Seasonality in Denmark: Insights from an Integrated Model Assessment

**Authors**: Raphael Johannes Maria Schneider, Simon Stisen, Lars Troldborg, Jens Christian Refsgaard, Ida Karlsson Seidenfaden

**Journal**: *Hydrology and Earth System Sciences* · **DOI**: [10.5194/hess-30-7265-2026](https://doi.org/10.5194/hess-30-7265-2026) · **Citations**: 1

**Matched topics**: hydrologic model, streamflow, seasonal, climate change
{: .label .label-green }

> Temperate regions across Europe, such as Denmark, are projected to be subject to substantial changes in the hydrological cycle due to climate change. Changes in climate can materialize as general changes in long-term means, extremes, or in seasonal patterns, e.g., dampening or intensification of the seasonal contrasts. We use an integrated groundwater-surface water model to show that climate change intensifies seasonal hydrological contrasts in Denmark, bringing wetter winters and drier summers that simultaneously increase flood risk and summer water stress.

---

### The Shift from Dry to Warm Dominance in Snow Drought on the Tibetan Plateau

**Authors**: Ye Jiang, Tao Che, Liyun Dai, Xuemei Li, Dongdong Feng

**Journal**: *Journal of Climate* · **DOI**: [10.1175/jcli-d-25-0519.1](https://doi.org/10.1175/jcli-d-25-0519.1) · **Citations**: 0

**Matched topics**: hydrology, drought
{: .label .label-green }

> Under climate change, the warming and shortening of the cold season have led to substantial snow-cover loss on the Tibetan Plateau, resulting in widespread and severe snow drought. This study investigates the spatiotemporal dynamics of snow drought on the Tibetan Plateau during 1988–2023, with a focus on shifts among dry, warm, and warm-dry snow drought types. The results show that, from 1988 to 2023, snow droughts increasingly transition from precipitation-deficit (dry) to temperature-excess (warm) dominance, with direct implications for downstream water supply timing and magnitude.

---

### Multi-Year Convection-Permitting Irrigation Impacts across the European Continent

**Authors**: Jane Leonor Roque, Arianna Valmassoi

**Journal**: *Hydrology and Earth System Sciences* · **DOI**: [10.5194/hess-30-7225-2026](https://doi.org/10.5194/hess-30-7225-2026) · **Citations**: 1

**Matched topics**: irrigation, earth system model
{: .label .label-green }

> Irrigation is an important anthropogenic activity that can impact surface and atmospheric conditions. Global, regional and local studies that included irrigation in Earth system models have demonstrated the effects of irrigation in different variables. Some regional and local simulations have studied the irrigation impact in some parts of Europe with simulations limited to the duration of one growing season. However, long-term irrigation simulations that cover the whole European continent are still missing. This study quantifies the long-term impact of irrigation on surface and atmospheric conditions using convection-permitting WRF simulations over multiple growing seasons.

---

## Reservoir Operations and Large-Scale Water Infrastructure

Two papers address large-scale reservoir modeling and optimization from contrasting angles. Shen et al. (WRR) introduce DamSustain, a framework that directly integrates reservoir optimization within a vector-based river routing model (mizuRoute), eliminating the decoupled node-to-node architecture of earlier approaches. By coupling reservoir inflows and outflows to physically routed reaches rather than static pre-simulated contributions, DamSustain captures downstream propagation effects and reach-scale variables (stage, velocity, inundation) that are invisible to node-based optimization. The demonstration over 300 dams shows substantially improved representation of multi-dam cascades where upstream operations influence downstream inflows. Berkaoui et al. (GMD) address a complementary challenge: bridging the grid-based continental-scale models and vector-based hydraulic models at the watershed-to-domain transition, introducing a raster-vector hybrid framework that exploits the speed of grid-based hydrological routing while using 1D hydraulic reaches for river channels, with dynamic coupling at their interface. Together, these two papers push toward frameworks that can simultaneously handle continental coverage and reach-scale physical realism.

### DamSustain: A Flexible Framework for Large-Scale Vector-Based Modeling and Direct Reservoir Optimization

**Authors**: Youjiang Shen, Dai Yamazaki, Shervan Gharari, Naoki Mizukami

**Journal**: *Water Resources Research* · **DOI**: [10.1029/2026wr044278](https://doi.org/10.1029/2026wr044278) · **Citations**: 0

**Matched topics**: reservoir, hydropower
{: .label .label-green }

> Reservoirs affect the global water cycle, yet their optimization is hindered by simplified modeling frameworks. Earlier methods typically optimize parameters outside a river model by treating dams as isolated spatial nodes, in which reservoir inflows are calculated by adding time-lagged outflows from upstream to static local contributions extracted from pre-simulated flows. While efficient for reservoir-level objectives like hydropower, this node-to-node approach ignores physical routing within river reaches, missing the reach-scale variables that determine downstream flow patterns. DamSustain integrates reservoir optimization directly within the mizuRoute vector-based routing model, enabling physically coupled simulation of 300+ dams with cascade interactions.

---

### A Raster–Vector Framework for Multi-Scale Hydrological–Hydraulic Modeling across Large Domains

**Authors**: Mohamed Amine Berkaoui, Mohamed Saadi, François Colléoni, Ngo Nghi Truyen Huynh, Ahmad Akhtari, Kévin Larnier et al.

**Journal**: *Geoscientific Model Development* · **DOI**: [10.5194/gmd-19-11419-2026](https://doi.org/10.5194/gmd-19-11419-2026) · **Citations**: 1

**Matched topics**: hydrologic model
{: .label .label-green }

> Hydrological models are widely used for large-scale flood modeling but typically rely on simplified routing schemes and a grid-based discretization that poorly capture river flow dynamics and geometry. Conversely, hydraulic models enable more accurate representation of flow dynamics through physically based routing schemes and vector-based geometry, but their application to large domains is constrained by significant parametrization challenges. This raster-vector framework bridges these limitations by coupling grid-based hydrological routing to vector-based 1D hydraulic channels, with dynamic exchange at their interface.

---

## Hydrologic Process Studies and Measurement Methods

The final theme captures four papers advancing process understanding and measurement capability. Xiao et al. (GRL) synthesize 9,390 observations from 366 studies on post-fire soil degradation and find that fires induce coordinated degradation across structural, chemical, and biological soil dimensions while disproportionately increasing sediment yield and surface runoff; critically, soil structure and microbial recovery lags far behind the 3–4-year hydrological recovery timeline identified in prior meta-analyses. Fan et al. (HESS) apply a fully-integrated surface-subsurface model (WaSiM) to high-elevation glaciated catchments and reveal that sub-daily exchange between surface and subsurface stores governs peak flow timing and magnitude in ways that simpler models miss—a finding directly relevant to routing and land surface models applied to mountain headwaters. Smith et al. (WRR) extend the foundational U.S. Bulletin 17C flood frequency framework by replacing the Expected Moments Algorithm with the Generalized Method of Moments, accommodating mixed distributions, measurement error, and parameter ensembles that can be propagated into risk assessments. Zhao et al. (npj Hydrosphere) examine fundamental observability limits in stable-isotope ecohydrology, showing that the combination of isotope fractionation, extraction artifacts, and evaporation-line geometry can render source water partitioning indeterminate under realistic conditions—a cautionary note for water partitioning studies that inform land surface and eco-hydrological model parameterization.

### Multidimensional Soil Degradation and Contrasting Functional Recovery After Fire

**Authors**: Liangang Xiao, Yudi Wang, Rongqin Zhao, Zhixiang Xie, Zengtao You

**Journal**: *Geophysical Research Letters* · **DOI**: [10.1029/2026gl125474](https://doi.org/10.1029/2026gl125474) · **Citations**: 0

**Matched topics**: runoff
{: .label .label-green }

> Fires are intensifying globally, yet post-fire erosion, soil degradation, and mitigation outcomes are typically studied in isolation, limiting an integrated understanding of fire-driven soil degradation and recovery. Here, we synthesize 9,390 observations from 366 studies to quantify fire-induced changes in hydrological, structural, chemical, and biological soil properties, and assess the effectiveness of post-fire mitigation. Fire induces coordinated degradation of soil structure, nutrients, and microbial properties, while disproportionately increasing sediment yield and surface runoff. Soil structure and microbial recovery lag far behind the 3–4-year hydrological recovery window.

---

### New Insights from Fully-Integrated Surface-Subsurface Hydrological Modeling in High-Elevation Glaciated Environments

**Authors**: Xinyang Fan, Florentin Hofmeister, Bettina Schaefli, Gabriele Chiogna

**Journal**: *Hydrology and Earth System Sciences* · **DOI**: [10.5194/hess-30-7197-2026](https://doi.org/10.5194/hess-30-7197-2026) · **Citations**: 0

**Matched topics**: hydrologic model, streamflow
{: .label .label-green }

> Recent modeling efforts go towards distributed physics-based modeling for improved hydrological process understanding. The sparse hydro-meteorological observations and complex topography in high-elevation mountainous environments have hampered the application of such data-intensive and sophisticated techniques. Here we implement a fully-integrated and fully-distributed surface-subsurface hydrological model, WaSiM, to quantify sub-daily exchange processes between surface and subsurface stores in glaciated catchments, revealing that these exchanges govern peak flow timing and magnitude in ways that simpler models miss.

---

### Extending Bulletin 17C Using the Generalized Method of Moments

**Authors**: Cole Haden Smith, Jery R. Stedinger, David A. Margo, John F. England

**Journal**: *Water Resources Research* · **DOI**: [10.1029/2026wr044943](https://doi.org/10.1029/2026wr044943) · **Citations**: 0

**Matched topics**: runoff
{: .label .label-green }

> The Expected Moments Algorithm (EMA) is the foundation of U.S. federal flood frequency guidelines, as codified in Bulletin 17C. EMA represented a major advance in flood frequency analysis by enabling censored, historical, and paleoflood information to be incorporated through conditional moment expectations. As implemented, however, EMA is restricted to the log-Pearson Type III distribution, provides limited accommodation of measurement error, and produces only interval estimates but not parameter ensembles. This paper extends Bulletin 17C using the Generalized Method of Moments, accommodating mixed distributions and enabling Monte Carlo ensemble propagation into flood risk assessments.

---

### Observability Limits in Isotope Ecohydrology

**Authors**: Ying Zhao, Natalie Orlowski, Yi Wang, Jinzhao Liu

**Journal**: *npj Hydrosphere* · **DOI**: [10.1038/s44592-026-00002-7](https://doi.org/10.1038/s44592-026-00002-7) · **Citations**: 0

**Matched topics**: streamflow
{: .label .label-green }

> Stable isotopes of water link precipitation, soil water, xylem water, streamflow and groundwater in a common tracer space, but the path from measurement to hydrological interpretation contains several steps. Evaporation, mixing and storage can alter the isotope signal; extraction and spectroscopy affect its measurement; and evaporation-line back-projection is then used to infer candidate source waters. Using the cryogenic vacuum extraction debate and published Evaristo source data, we illustrate how correction magnitude and reconstruction geometry jointly affect whether reconstructed plant water sources can be reliably separated from soil and groundwater end-members.

---

## Statistics

| Metric | Count |
|:-------|------:|
| Databases searched | 2 |
| Topics searched | 16 |
| Total papers fetched | 1128 |
| After deduplication | 997 |
| After blocklist filter | 946 |
| After LLM relevance filtering | 22 |
| Rejected (not relevant) | 924 |

### Papers by journal

| Journal | Papers |
|:--------|-------:|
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

## Filtering Criteria

**Topics**: hydrology, hydrologic model, river, runoff, streamflow, reservoir, water management, flood, drought, seasonal, land surface model, climate change, hydropower, surface water, irrigation, earth system model

**Databases**: Semantic Scholar, OpenAlex

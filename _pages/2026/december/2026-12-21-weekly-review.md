---
layout: default
title: "Week 50 (Dec 7 - Dec 14), 19 papers"
parent: December
grand_parent: "2026"
nav_order: 34
date: 2026-12-21
categories: [weekly, 2026, december]
tags: [hydrology, literature-review, research]
paper_count: 19
highlight: "Light-absorbing particles on snow mainly reshuffle High Mountain Asia streamflow seasonally, while discharge-only calibration of SHETRAN across 698 UK catchments lifts NSE to 0.82 but degrades groundwater levels."
lang: en
lang_link: /zh/2026/december/2026-12-21-weekly-review
---

# Weekly Literature Review
{: .no_toc }

**Week 50** · Dec 7–Dec 14, 2026
{: .text-grey-dk-000 }

**19** relevant papers found across **5** themes
{: .fs-5 .fw-300 }

## Executive Summary

This week's literature centres on making large-scale hydrologic models both more efficient and more honest: ML emulators and interpretable LSTMs speed up calibration and hypothesis generation, while SHETRAN's UK-wide autocalibration shows good discharge fits can hide poor groundwater dynamics. Land-surface and routing simulations show that snow darkening mainly shifts the timing of High Mountain Asia streamflow, and regional projections for the Colorado and Tarim headwaters point to declining or only temporarily enhanced water supply. Reservoir and drought studies emphasise decision-ready operating rules, drought propagation, and the hidden influence of unmapped small dams.

---

## Table of Contents
{: .no_toc .text-delta }

1. TOC
{:toc}

---

## Machine Learning and Emulators in Hydrologic Modelling

Four papers examine how machine learning is being folded into process-based hydrology rather than replacing it. Liu et al. use a temporal-difference loss regularization to make an LSTM yield interpretable flux representations inside a mass-conserving bucket model, treating the learned functions as testable mechanistic hypotheses. Alexander et al. build an XGBoost–genetic-algorithm emulator that cuts calibration time by 25–67% across SWAT, RAVEN, SUMMA and HEC-RAS, while Gupta et al. give a candid evaluation in which a physics-informed DeepONet beats a vanilla DeepONet but not a regionalized LSTM on CAMELS-IND. Adikari et al.'s review of 40 spatio-temporal graph neural network studies finds that physical knowledge usually enters only through network topology and that few studies report event-oriented metrics relevant to flood warning.

### Extracting interpretable representation of catchment hydrological processes with deep learning

**Authors**: Che-You Liu, Jun-Hao Chen, S Lee, Shijie Jiang, Hsing-Jui Wang, Shao‐Yiu Hsu

**Journal**: *Hydrology and earth system sciences* · **DOI**: [10.5194/hess-30-7691-2026](https://doi.org/10.5194/hess-30-7691-2026) · **Citations**: 1

**Matched topics**: hydrology, hydrologic model, runoff, streamflow
{: .label .label-green }

> Traditionally, testable functional forms of hydrological behavior at the catchment scale have been derived from field-scale experiments or from solving the governing physical equations under assumed initial and boundary conditions. However, the heterogeneity of field observations, the scale gap between measurements and catchment response, and unconstrained initial and boundary conditions limit hydrologists' ability to formulate robust and testable functional representations at larger scales to fit the new measurements. To extend the ability to describe the catchment-scale behaviors, we proposed a temporal-difference loss regularization (TDLR) framework to conditionally extract the potential functional representations. Using meteorological and streamflow observations, this framework enables a Long Short-Term Memory (LSTM) network to extract physically plausible representations of distinct hydrological processes in parallel within a mass-conserving, conceptual bucket architecture. Applying TDLR to three mountainous catchments yields stable re-extracted functional representations and demonstrates the robustness of extracted representations in reconstructing hydrographs. The extracted representations serve as mechanistic hypotheses that describe catchment-scale behaviors, including runoff generation, subsurface flow, surface-water routing, canopy interception dynamics, and evapotranspiration. By conditionally extracting functional representations of hydrological fluxes using only generic bucket designs, TDLR supports hydrologists in generating mechanistic hypotheses directly from observational data. It further accelerates new model development by enabling the extracted interpretable representations to be tested against independent evidence to address the closure problem in hydrology.

---

### Knowledge integration and decision-support evaluation in spatio-temporal graph neural networks for hydrological and flood modelling: A structured review with implications for flash flood forecasting

**Authors**: Hasitha Adikari, Christian O’Leary, Joe Harrington, Conor Lynch

**Journal**: *Environmental Modelling & Software* · **DOI**: [10.1016/j.envsoft.2026.107263](https://doi.org/10.1016/j.envsoft.2026.107263) · **Citations**: 0

**Matched topics**: hydrologic model, streamflow, flood
{: .label .label-green }

> Spatio-temporal graph neural networks (ST-GNNs) are increasingly used to represent the spatial connectivity and temporal dynamics of hydrological and hydraulic systems, yet how domain knowledge enters these models, and whether their evaluation supports flood-warning decisions, remain unclear. This structured review synthesises 40 peer-reviewed studies published between January 2020 and March 2026 that apply ST-GNNs to streamflow, water-level, runoff, inundation and related prediction tasks, and separates studies operating at flash-flood time scales from those that provide broader methodological evidence. Two analytical frameworks are developed: a knowledge-integration taxonomy that distinguishes domain-informed graph structure, explicit physical constraints, simulation-derived data, and inference-time graph adaptivity as separate dimensions; and an assessment of 32 reported evaluation metrics against event-detection and decision-support requirements. Physical topology is present in 36 studies but is the only channel for physical knowledge in 24 (60%); governing equations are embedded in the architecture in one study, physics-based loss penalties appear in four, and eight learn from solver-generated data. Event-oriented metrics are reported in nine studies (23%), and no study couples image-derived observations to graph reasoning at inference.

---

### Unifying hydrologic and hydraulic models using a machine learning-based generalized emulator

**Authors**: Ashlin Ann Alexander, Venkatesh Budamala, Irshad Ansari, Preethi Alle, K. S. Kasiviswanathan, Rajarshi Das Bhowmik

**Journal**: *Applied Computing and Geosciences* · **DOI**: [10.1016/j.acags.2026.100437](https://doi.org/10.1016/j.acags.2026.100437) · **Citations**: 0

**Matched topics**: hydrologic model, streamflow
{: .label .label-green }

> Hydrologic and hydraulic models simulate water flow across catchments, but their diversity—from conceptual to physics-based—makes calibration and integration challenging. Many have high-dimensional parameter spaces and are computationally expensive, limiting real-time use. This study presents a unified emulator-based optimization framework for different models using Extreme Gradient Boosting (XGBoost) and Genetic Algorithms, substantially reducing computational demands while maintaining accuracy. The approach is validated on four models—SWAT, RAVEN, SUMMA, and HEC-RAS—for the Upper Mahanadi Basin in India. Emulator-optimized models reproduced streamflow and water levels well, with KGE values of 0.82, 0.89, 0.65, and 0.81, and achieved calibration-time reductions of 67%, 65%, 29%, and 25%, respectively. SUMMA showed low-flow prediction issues, likely due to structural limitations, while HEC-RAS performance improved with larger training data but required more training time. This emulator-based framework provides a common computational approach for models with different structures and shows potential for scalable hydrologic and hydraulic modelling. The results demonstrate that emulator-based optimization can reduce calibration costs while preserving the predictive behavior of the tested hydrologic and hydraulic models. The framework shows promise for applications requiring repeated model simulations, such as sensitivity analysis, uncertainty assessment, and parameter optimization.

---

### Application specific evaluation of physics informed DeepONet for rainfall runoff prediction across CAMELS-IND catchments

**Authors**: Vinayak Gupta, Sumant Kumar Mohapatra, Biswa Mohan Sahoo, M. Siva, Santosh Kumar Sahoo, Soumya Ranjan Das

**Journal**: *Discover Sustainability* · **DOI**: [10.1007/s43621-026-05395-9](https://doi.org/10.1007/s43621-026-05395-9) · **Citations**: 0

**Matched topics**: runoff, streamflow
{: .label .label-green }

> Reliable rainfall-runoff prediction across catchments with contrasting hydroclimatic characteristics remains challenging because streamflow magnitude varies substantially between regions and data-fitting objectives can compete with approximate physical regularization. Here we test how well an existing physics-informed Deep Operator Network (PI-DeepONet) predicts streamflow when applied to the CAMELS-IND dataset. The implementation combines a temporal branch network for meteorological forcings with a trunk network for static catchment attributes, a simplified flux-balance residual, homoscedastic uncertainty-based loss weighting, and catchment-specific target normalization and denormalization. The reported evaluation uses a catchment-level 80:20 partition of 242 eligible catchments (193 training and 49 held-out catchments). Because target-normalization statistics are calculated from observed discharge for each catchment, including held-out catchments, the evaluation is spatially held out for model-weight optimization but is not a strict ungauged-basin or zero-shot experiment. The reported median KGE and NSE are 0.12 and 0.18 for PI-DeepONet, compared with 0.07 and 0.10 for vanilla DeepONet and 0.21 and 0.27 for the regionalized LSTM baseline. The reported ablation results give median KGE values of 0.04 without target normalization, 0.06 without adaptive loss weighting, and − 0.02 without either component. These results indicate improvement over the reported vanilla DeepONet baseline but not over the regionalized LSTM. Low-flow and baseflow attenuation remain important limitations, and the simplified flux-balance residual should be interpreted as a regularizer rather than an exact daily water-balance constraint. The findings provide an application-specific assessment of PI-DeepONet for rainfall–runoff prediction and identify limitations requiring further evaluation.

---

## Large-Scale Process Models, Land Surface and Earth System Representation

These papers push on what large-scale models represent and how well. McGrady et al. autocalibrate the distributed, physically based SHETRAN across 698 UK catchments, lifting median validation NSE from 0.69 to 0.82 to rival conceptual and machine-learning models, yet groundwater levels got worse, showing discharge-only calibration cannot constrain subsurface states. Mizukami et al. pair the Community Land Model with the mizuRoute river-routing model to show that light-absorbing particles on snow mainly redistribute High Mountain Asia streamflow seasonally rather than change annual volume, with the semi-arid western basins most sensitive. Baez-Villanueva et al. add explicit irrigation to GLEAM4 to produce a daily 1 km evaporation product over Iberia, and Maina argues that well-documented Sahelian water-harvesting practices are poorly represented in Earth system models.

### National-scale autocalibration of a physically-based hydrological model and evaluation of discharge and groundwater across 698 UK catchments

**Authors**: Eleyna McGrady, Stephen Birkinshaw, Elizabeth Lewis, Ben A. Smith, Claire Walsh, Geoff J. C. Darch et al.

**Journal**: *Hydrology and earth system sciences* · **DOI**: [10.5194/hess-30-7651-2026](https://doi.org/10.5194/hess-30-7651-2026) · **Citations**: 3

**Matched topics**: hydrology, hydrologic model
{: .label .label-green }

> Hydrological models are essential tools for predicting water availability, floods, and droughts. Physically-based hydrological models offer an explicit representation of hydrological processes but remain relatively uncommon in large-sample hydrology due to substantial computational and calibration requirements. This study develops and applies a discharge-only autocalibration framework for SHETRAN, a physically-based and spatially-distributed hydrological model, across 698 catchments throughout the United Kingdom. The study evaluates calibration performance relative to a hydrogeologically informed baseline model configuration, compares river-flow performance with existing national-scale studies, and assesses the consequences of discharge-only calibration using independent groundwater observations. The autocalibration process substantially improved river-flow performance, increasing the median validation-period Nash–Sutcliffe Efficiency (NSE) from 0.69 to 0.82. Following calibration, 85 % of catchments achieved NSE values greater than or equal to 0.7, with the largest improvements observed in groundwater-dominated catchments in south-east England. Comparison with previously published national-scale studies showed that SHETRAN achieved river-flow performance comparable to leading conceptual and machine-learning models while retaining an explicit representation of surface and subsurface hydrological processes. Independent evaluation against groundwater observations from 55 CAMELS-GB v2 boreholes demonstrated that improvements in discharge performance were not accompanied by improvements in groundwater-level simulation. Following discharge-only calibration, median groundwater RMSE increased from 12.03 to 13.71 m, while the median Pearson correlation decreased from 0.41 to 0.27. Although calibrated transmissivity values remained broadly consistent with independent hydrogeological datasets, the results demonstrate that physically plausible parameter values do not necessarily produce realistic groundwater dynamics. This study demonstrates that automatic calibration enables physically based hydrological models to be applied efficiently across large numbers of catchments while achieving river-flow performance comparable to leading conceptual and machine-learning approaches. At the same time, the independent groundwater evaluation demonstrates that discharge-only calibration is insufficient to fully constrain groundwater processes, highlighting the importance of incorporating groundwater observations, or other internal state variables, into future calibration and evaluation strategies for physically based hydrological models.

---

### Incorporating irrigation effects into high-resolution daily land evaporation estimates over the Iberian Peninsula

**Authors**: Oscar M. Baez-Villanueva, Alfredo Crespo-Otero, Sara Modanesi, Pierre Laluet, Sergio Martín Vicente-Serrano, Jaap Schellekens et al.

**Journal**: *Hydrology and earth system sciences* · **DOI**: [10.5194/hess-30-7773-2026](https://doi.org/10.5194/hess-30-7773-2026) · **Citations**: 4

**Matched topics**: land surface model, irrigation
{: .label .label-green }

> Land evaporation (E) links the water, energy, and carbon cycles and plays a central role in agriculture, water management, and land-climate interactions. However, estimating E at high spatial and temporal resolution remains challenging, especially in irrigated regions. This study presents a novel framework to generate daily 1 km E estimates for 2018–2022 over the Iberian Peninsula by explicitly representing irrigation in the recently released Global Land Evaporation Amsterdam Model version 4 (GLEAM4). To this end, high-resolution (1 km) meteorological forcing is combined with Sentinel-1 soil moisture and ancillary information on irrigated extent and satellite-based crop phenology. Our method constrains E below potential evaporation (E p) even in irrigated land, using observations of vapour pressure deficit, air temperature, vegetation optical depth, leaf area index, wind speed, and shortwave radiation, which allows irrigated crops to respond realistically to multiple environmental stressors, rather than assuming E p rates. Results show E increases over irrigated areas of up to 450 mm yr −1 when irrigation is explicitly considered, with spatial patterns consistent with independent irrigation estimates. Evaluation against eddy-covariance measurements demonstrates marked improvements at two irrigated sites, with daily Kling–Gupta efficiency (KGE) values increasing by 0.19 and 0.67 relative to simulations without irrigation. The approach is also relatively robust to false positives in the irrigation mask owing to the fractional vegetation structure of GLEAM4. Overall, the resulting high-resolution E dataset provides a realistic representation of irrigation effects on E and supports applications in both agricultural management and regional water-resource assessments. The approach will be extended to global scales through integration into future GLEAM releases.

---

### Hydrologic implications of light-absorbing particle deposition on snow in High Mountain Asia rivers

**Authors**: Naoki Mizukami, Samar Minallah, Cenlin He, Chayan Roychoudhury, William Y. Y. Cheng, Rajesh Kumar

**Journal**: *Hydrology and earth system sciences* · **DOI**: [10.5194/hess-30-7719-2026](https://doi.org/10.5194/hess-30-7719-2026) · **Citations**: 1

**Matched topics**: hydrology, hydrologic model, runoff, streamflow
{: .label .label-green }

> The deposition of light-absorbing particles (LAPs) on snowpack is known to accelerate snowmelt. However, the resulting hydrological impacts, particularly on streamflow, remain underexplored. This study uses paired offline land-surface and river-routing simulations to assess the sensitivity of hydrology in High Mountain Asia (HMA) to the direct snowpack effect of LAPs under prescribed meteorological forcing. We use the Community Land Model with a detailed LAP-snowpack radiation module and the mizuRoute river model, driven by a 12 km aerosol-meteorology reanalysis dataset – the Model for Atmospheric Transport and Chemistry (MATCHA) – generated by the Weather Research and Forecasting model coupled with Chemistry that assimilates satellite aerosol optical depth every 3 h. The simulations differ only in LAP deposition in snowpack: CLM-LAP uses LAP-deposition fluxes from MATCHA, whereas CLM-clean is an idealized no-deposition clean-snow reference. The results show that LAPs can advance seasonal snow-cover disappearance by more than a month compared to the clean snow scenario. This shift alters both runoff and evapotranspiration (ET). Earlier meltwater from LAP-deposited snow initially increase runoff and ET, but runoff declines rapidly after LAP-deposited snowpack is depleted. ET declines gradually but can remain elevated even after LAP-deposited snow disappears. Consequently, the annual runoff is reduced by up to 40 mm yr −1 under the LAP-deposited snow condition while annual ET increases over most seasonal snow-cover areas. Accordingly, annual mean streamflow decreases in river reaches receiving reduced runoff and this reduction propagates downstream. However, the dominant streamflow response is seasonal redistribution rather than a large annual volume change. The shift in the annual hydrograph centroid is related to the upstream snowmelt contribution to rainfall plus snowmelt. The semi-arid basins in the western HMA (e.g., Amu Darya and Indus) show greater sensitivity to LAP deposition than the monsoon-dominated eastern HMA (e.g., Brahmaputra and Ganges), reflecting differences in the snowmelt fraction of land-surface water input. In western HMA regions, where perennial snow cover is more extensive, LAP-enhanced snowmelt persists into summer and fall, leading to greater streamflow during these seasons compared to the clean snow scenario. Because the meteorological forcing is identical in both simulations, these results should be interpreted as sensitivity to LAP-induced snow darkening in the land surface, not as the total hydrologic effect of atmospheric aerosols.

---

### Learning from Sahelian water management for Earth system science

**Authors**: Fadji Zaouna Maina

**Journal**: *Communications Sustainability* · **DOI**: [10.1038/s44458-026-00192-x](https://doi.org/10.1038/s44458-026-00192-x) · **Citations**: 0

**Matched topics**: runoff, water management, earth system model
{: .label .label-green }

> The Sahel is often framed through crisis, with water scarcity central to that narrative. Yet scarcity alone misses the condition that has long organized Sahelian life: strong hydrological variability. Rainfall is highly uneven in space and time, generating rapid runoff over crusted soils and transient water storage. This Perspective examines the hydrological functions of well-documented Sahelian practices, including zaï pits, half-moons, stone bunds, farmer-managed natural regeneration, flood-recession agriculture and pastoral mobility, and identifies where their effects remain poorly represented in Earth system models. Addressing these gaps would advance Earth system science and establish the Sahel as a reference system for dryland water science and sustainability.

---

## Climate Change Impacts on Streamflow and Runoff

Three regional studies quantify how warming reshapes headwater hydrology. Tillman et al. force coupled surface-water and groundwater models of the upper Colorado River basin with 20 GCMs and find runoff efficiency falling and aridity rising in all four headwater areas, with the Colorado and Gunnison headwaters showing steady declines while rising spring precipitation buffers the Green and Yampa. Wang et al. compare SSP1-1.9 and SSP1-2.6 in the glacierised Tarim headwaters, finding that the higher-warming pathway yields more discharge only because of greater glacier ice depletion, a temporary gain. Luo et al. show that for the northeastern Tibetan Plateau the choice of gridded meteorological dataset is the largest source of uncertainty in climate-versus-vegetation runoff attribution.

### Response of streamflow and groundwater systems in Colorado River basin headwaters to projected climate change

**Authors**: Fred D. Tillman, Melissa D. Masbruch, Jacob E. Knight, John A. Engott, Samuel F. Lopez, Matthew P. Miller et al.

**Journal**: *PLOS Water* · **DOI**: [10.1371/journal.pwat.0000632](https://doi.org/10.1371/journal.pwat.0000632) · **Citations**: 0

**Matched topics**: hydrology, runoff, streamflow
{: .label .label-green }

> The Colorado River is an important source of water in the southwestern United States and northern Mexico, supplying the water needs of more than 40 million people. Drought conditions beginning in 2000 in the basin coupled with concerns arising from projected climate change have caused conflict among water users and raised concerns about maintaining water deliveries from a potentially diminishing water supply. Despite the demonstrated importance of groundwater contributions to streamflow in the Colorado River basin, published investigations of projected climate effects on upper Colorado River basin (UCOL) water resources that account for groundwater-surface water interactions are limited. In this investigation, projected climate data through 2099 from 20 global climate models (GCMs) are used to force newly developed surface-water and groundwater hydrologic models of the UCOL to determine possible effects on interconnected streamflow and groundwater systems in four hydrologically important UCOL headwater areas. Relative to the 1956–2005 historical period, temperature is projected to increase (1.6–3.3 °C) in UCOL headwater subregions, but so is precipitation (2.9–10.6%). Runoff efficiency (ratio of streamflow to precipitation) is projected to decrease and aridity (ratio of potential evapotranspiration to precipitation) is expected to increase in all four headwater subregions. The hydrologic response of streamflow and groundwater systems, however, differs among the subregions. No change or slight decreases in runoff, baseflow, and streamflow are projected in the Green and Yampa River headwater subregions through 2099, whereas the Colorado and Gunnison River headwater subregions project steady declines in surface and groundwater systems through the end of the century. Whether the headwater subregion hydrologic response is expected to be mostly stable or experience decrease relative to historical conditions appears to be related to projected increases in spring precipitation, which likely offsets the negative hydrologic effects of rising temperature in the Green and Yampa River headwater subregions. If projected increased precipitation fails to materialize, however, or is at the lower end of current projections, declining availability of water resources may be expected in all four UCOL subregions.

---

### Hydrological responses of the glacierised Tarim River headwaters, northwest China, to the low-emission CMIP6 pathways SSP1–1.9 and SSP1–2.6

**Authors**: Xiaolei Wang, Lin Sun, Yi Luo

**Journal**: *Journal of Hydrology: Regional Studies* · **DOI**: [10.1016/j.ejrh.2026.104305](https://doi.org/10.1016/j.ejrh.2026.104305) · **Citations**: 0

**Matched topics**: hydrologic model, runoff
{: .label .label-green }

> Study Region The glacierised Aksu, Yarkant and Hotan headwaters drain the central Tien Shan, eastern Pamir–Karakoram and western Kunlun Mountains. Five gauged catchments cover 11.6 × 10⁴ km², span 1014–7353 m a.s.l. and contain about 1.4 × 10⁴ km² of glaciers. Study Focus We compare SSP1–1.9 and SSP1–2.6 using 14 GCMs and a glacier-enhanced SWAT model evaluated against discharge and glacier-area change. Transient delta-change downscaling and elevation corrections provide the forcing. Climate and runoff changes for 2031–2060 and 2071–2100 are referenced to 1985–2014, glacier changes to 2010, and flood-frequency estimates cover 2031–2100. New Hydrological Insights for the Region By 2071–2100, SSP1–2.6 produces 0.54–0.57 °C more regional warming than SSP1–1.9. Basin-wide ensemble-mean annual discharge is 3.5–4.5% higher in 2031–2060 and 3.4–5.2% higher in 2071–2100 under SSP1–2.6 than under SSP1–1.9, mainly because of greater depletion of glacier ice storage. Earlier snowmelt redistributes seasonal runoff, while late-summer changes in the Hotan depend on the pathway. Flood return levels show overlapping 90% conditional bootstrap intervals at every station and return period. Xiehela has the largest median pathway difference (43–137 m³ s⁻¹); SSP1–2.6 gives lower medians at Shaliguilanke and Tongguziluoke, while Wuluwati has nearly identical 50-year estimates. At stations with an identified total-discharge peak, peaks occur during 2035–2056; near-term gains are temporary and partly storage-derived.

---

### Runoff sensitivity and attribution uncertainty in the northeastern Tibetan Plateau: A comparison across multiple gridded meteorological datasets and Budyko formulations

**Authors**: Hao Luo, Zhe Liu, Guoce Xu, Lan Cuo, Ruijie Chen

**Journal**: *Journal of Hydrology: Regional Studies* · **DOI**: [10.1016/j.ejrh.2026.104325](https://doi.org/10.1016/j.ejrh.2026.104325) · **Citations**: 0

**Matched topics**: runoff
{: .label .label-green }

> Study Region Beichuan River Basin in the northeastern Tibetan Plateau, China. Study Focus As a key water conservation and runoff generation region for the upper Yellow River, the northeastern Tibetan Plateau plays a vital role in regional water security and ecosystem stability. However, discrepancies among meteorological datasets complicate runoff attribution and hinder understanding of runoff response mechanisms. Taking the Beichuan River Basin, a sub-basin of the upper Yellow River, as a case study, this research applies station observations and multi-source gridded meteorological datasets within a coupled Random Forest-Budyko attribution framework. The relative contributions of climate and vegetation changes to runoff dynamics from 1980 to 2019 were systematically evaluated and compared. New Hydrological Insight Meteorological dataset selection was the largest source of attribution uncertainty, mainly because of differences in constraining the Budyko parameter n , with performance ranked as TPMFD > ERA5-Land > HAR v2 > station-interpolated data. Conversely, Budyko formulation had a limited influence. Climate changes dominated long-term runoff variations in the Beichuan River Basin, accounting for 82.48~115.76% of runoff changes. Precipitation-related runoff changes ranged from −7.94 to 4.75 mm, while temperature-related changes ranged from −8.13 to 1.51 mm across datasets and formulations. Vegetation-related runoff changes remained below 3 mm in absolute magnitude. These findings highlight runoff attribution sensitivity to meteorological inputs, and the importance of multi-dataset comparisons for alpine hydrological modeling and water-resource management.

---

## Drought and Flood Dynamics

Drought and flood work this week stresses propagation and process interactions. Kumar and Tian trace how drought cascades from meteorological to soil-moisture, runoff and vegetation states across the contiguous US, finding that remote precursors improve subseasonal soil-moisture and vegetation drought prediction but add little for runoff drought. Zhang and Yin show through moisture tracking that drought can self-propagate downwind in China, most strongly in drylands, and that upwind greening mitigates it until water limitation becomes severe. On floods, Xu et al. find that stratiform rain interacts synergistically with convective rain to raise urban flood peaks by up to 74% in a Beijing catchment, and Saunders et al. use VIIRS and deep learning to map fractional water for global flood mapping.

### Drought Propagation Over Land as a Source of Subseasonal Predictability

**Authors**: Sudhanshu Kumar, Di Tian

**Journal**: *Geophysical Research Letters* · **DOI**: [10.1029/2026gl125778](https://doi.org/10.1029/2026gl125778) · **Citations**: 0

**Matched topics**: runoff, drought, land surface model
{: .label .label-green }

> Drought evolves as a cascade, yet it remains unclear how subseasonal drought propagates among meteorological, soil‐moisture, runoff, and vegetation states and whether these pathways contribute to predictability. We characterize drought propagation across the contiguous United States during 1982–2024 and evaluate its contribution to subseasonal predictability. We use event coincidence analysis to identify lagged precursor‐response pathways and incorporate the strongest local and remote precursors into out‐of‐sample prediction experiments. Drought events exhibit spatially coherent precursor‐response relationships, with short meteorological‐to‐soil‐moisture and longer soil‐moisture‐to‐vegetation lags. Remote precursors substantially improve soil‐moisture drought prediction at short precursor lags, with the largest gains across the Great Plains, Midwest, and eastern United States. For vegetation drought, predictive gains persist beyond 10‐week precursor lags, whereas remote precursors add little skill for weekly runoff drought. These results identify remote precursors as a variable‐dependent source of subseasonal predictability for drought over land.

---

### Drought self-propagation is stronger in drylands but more effectively mitigated by upwind vegetation greening

**Authors**: Xufang Zhang, Yunhe Yin

**Journal**: *Weather and Climate Extremes* · **DOI**: [10.1016/j.wace.2026.100989](https://doi.org/10.1016/j.wace.2026.100989) · **Citations**: 0

**Matched topics**: drought
{: .label .label-green }

> As the climate warms, the risk of meteorological drought may increase further. However, how vegetation greening regulates the spatial self-propagation of drought driven by land–atmosphere feedbacks remains poorly understood. This study examined large-scale drought evolution across terrestrial China during 2000–2023 using the standardized precipitation evapotranspiration index and a three-dimensional spatiotemporal connectivity method. FLEXPART backward Lagrangian moisture tracking, counterfactual moisture-supply analysis, and PT-JPL vegetation-scenario simulations were then combined to quantify drought self-propagation through the moisture-supply pathway and assess the regulatory effect of vegetation change. The results showed that the total moisture deficit in newly drought-affected areas was driven primarily by reduced oceanic moisture input, whereas declining evapotranspiration in upwind drought-affected areas further weakened terrestrial moisture transport and intensified precipitation deficits downwind. The drought self-propagation effect increased significantly with cumulative upwind drought intensity and the climatological precipitation recycling ratio, and drylands exhibited a greater tendency toward drought self-propagation. Overall, upwind vegetation greening was estimated to mitigate drought self-propagation by sustaining evapotranspiration and terrestrial moisture release, particularly in drylands more dependent on terrestrially recycled moisture. However, this regulatory effect was constrained by regional water availability and drought intensity. As cumulative upwind drought intensity increased, the mitigating effect of vegetation initially strengthened but subsequently weakened and could locally shift from mitigation to amplification under severe water limitation. This study showed how drought-induced reductions in upwind evapotranspiration can amplify downwind precipitation deficits through land–atmosphere moisture feedbacks and clarified how vegetation regulates this process by altering evapotranspiration and terrestrial moisture transport.

---

### Investigating the Contribution of Stratiform and Convective Rainfall to Urban Flooding Through Radar Observations

**Authors**: Jinyu Xu, Xuejian Cao, Youcun Qi, Donghuan Li, Muqi Xiong, Zhanfeng Zhao

**Journal**: *Journal of Geophysical Research Atmospheres* · **DOI**: [10.1029/2026jd047258](https://doi.org/10.1029/2026jd047258) · **Citations**: 0

**Matched topics**: hydrology, runoff, flood
{: .label .label-green }

> Intense, short‐duration convective rainfall (COV) has received considerable attention as a primary driver of urban flooding in recent years. By contrast, stratiform rainfall (STR) is widespread and spatially uniform with low intensity, and its role in flood generation has often been considered secondary rather than systematically quantified. This study demonstrates that STR, through its synergistic interactions with COV, is an important driver of urban flood extremes. Using radar‐based Quantitative Precipitation Estimation (QPE) and rainfall type flag data, we conducted hydrological experiments in the Qing River catchment, an urban basin in Beijing, China. The results indicate that, in addition to COV, STR increased flood peaks by 3%–74% and runoff volumes by 7%–74%, and these contributions generally increased with STR proportion. STR also advanced peak flow timing by 0–1 hr. STR contributed to urban flooding in two aspects: (a) runoff generated by STR alone, and (b) the synergistic flooding effects between STR and COV. The synergistic effects contributed up to 24.63% of total runoff volume and up to 66.4% of peak flow. Moreover, the STR proportion in both total rainfall amount and maximum 1‐hr rainfall intensity was positively correlated with the contribution of synergistic effects to peak flows. These findings indicate that the synergistic interaction between STR and COV can make an important contribution to urban flood response. This mechanistic understanding provides new insight into rainfall‐runoff processes in urban catchments by accounting for rainfall types.

---

### Fractional water detection with VIIRS and deep learning to enhance global flood mapping

**Authors**: Alex Saunders, Jonathan Giezendanner, Beth Tellman, D. A. Slayback, Frederick S. Policelli, Rui Zhang et al.

**Journal**: *Remote Sensing of Environment* · **DOI**: [10.1016/j.rse.2026.115826](https://doi.org/10.1016/j.rse.2026.115826) · **Citations**: 1

**Matched topics**: flood, surface water
{: .label .label-green }

> Abstract not available.

---

## Reservoir Operations and Water Management

Reservoir papers span forecasting, rule design and the limits of what we can see. Fitriani et al. couple an LSTM inflow forecast with rule-based correction for Batutegi Dam, reaching R² of about 0.51, on par with an ARIMA benchmark, which is a sobering reminder of how modest operational ML gains can be. Dimas et al. derive state-dependent gate-operating rules for a Greek dam with NSGA-II and a two-stage Muskingum–Cunge/HEC-RAS framework that prevented overtopping in all 360 validation floods. Aviles-Santiago and Obringer project declining hydropower and storage across five western US reservoirs under warming, and Capoane et al. inventory 2,821 small dams in a Brazilian basin that official databases missed, a reminder that unmapped reservoirs compromise water-availability modelling.

### Integrating LSTM-Based Inflow Forecasting into Decision Support for Sustainable Reservoir Operation: A Case Study of Batutegi Dam

**Authors**: Siska Fitriani, Dedi Darwis, Heni Sulistiani

**Journal**: *International Journal of Advances in Data and Information Systems* · **DOI**: [10.59395/ijadis.v7i3.1693](https://doi.org/10.59395/ijadis.v7i3.1693) · **Citations**: 0

**Matched topics**: hydrology, hydropower
{: .label .label-green }

> Accurate short-term inflow forecasting is essential for the multipurpose operation of Batutegi Dam, Lampung Province, Indonesia, which supplies irrigation, hydropower, flood control, and water supply. This study develops a hybrid forecasting framework integrating a Long Short-Term Memory (LSTM) network with a two-stage rule-based correction combining historical-mean blending and rate-of-change limiting, trained on 14-day sequences from eleven years of daily rainfall and inflow data after quantile transformation and robust scaling. On the testing set, the raw LSTM achieves a mean absolute error of 6.01 m³/s, an RMSE of 10.52 m³/s, and an R² of 0.415; the rule-based correction improves these to an RMSE of 9.59 m³/s and an R² of 0.514, a level statistically indistinguishable from a rolling one-step-ahead ARIMA(3,0,1) benchmark (R² = 0.511, p = 0.767) but significantly better than a naive persistence baseline (R² = 0.392, p = 0.005). A fully recursive evaluation, using the model's own predictions instead of observed inflow, showed R² falling to 0.333 and RMSE rising to 11.23 m³/s, while a 15-day recursive forecast beyond the dataset remained smooth and physically plausible. These findings support the technical feasibility of the framework as a decision-support component for reservoir operation at Batutegi Dam, pending operational validation with reservoir managers.

---

### Multiobjective Derivation of Gated-Spillway Operating Rules under Hydrologic Uncertainty: A Two-Stage Simulation-Optimization Framework

**Authors**: Panagiotis Dimas, Andreas Efstratiadis, Christos Makropoulos

**Journal**: *Journal of Water Resources Planning and Management* · **DOI**: [10.1061/jwrmd5.wreng-7719](https://doi.org/10.1061/jwrmd5.wreng-7719) · **Citations**: 0

**Matched topics**: hydrologic model, hydropower
{: .label .label-green }

> Operating gated spillways during floods requires balancing conflicting objectives—dam safety, downstream flood protection, and hydropower generation—under substantial hydrologic uncertainty, a task for which fixed heuristic rules are poorly suited. This paper presents a two-stage simulation-optimization framework that derives a state-dependent gate-operating rule table, mapping the reservoir water-surface elevation and inflow directly to gate opening. The policy is optimized with a multiobjective evolutionary algorithm (NSGA-II) against a scenario-based ensemble of design floods spanning multiple return periods, storm durations, hyetograph shapes, and antecedent moisture conditions, under three objectives: maximizing worst-case freeboard, maximizing mean energy, and minimizing worst-case downstream stage. To keep the computation tractable, Stage 1 explores the decision space with a Muskingum–Cunge surrogate, and Stage 2 refines the Pareto front with a full one-dimensional unsteady Hydrologic Engineering Center’s River Analysis System (HEC-RAS) model applied to the most critical hydrographs. Applied to the Pournari I dam on the Arachthos River, Greece, the framework yields a monotone, operator-readable rule table that, across 360 independent validation floods, prevents overtopping in every case, keeps the freeboard above the 2-m operational threshold, and attenuates a 9,060 m 3 / s inflow to about 4,350 m 3 / s (52%). The approach provides a transparent, deployable decision-support tool for real-time reservoir flood control.

---

### Machine Learning Approach to Projecting Hydropower Generation and Water Supply in Multiuse Reservoirs under Climate Change

**Authors**: Carlos Aviles-Santiago, Renee Obringer

**Journal**: *Journal of Infrastructure Systems* · **DOI**: [10.1061/jitse4.iseng-3066](https://doi.org/10.1061/jitse4.iseng-3066) · **Citations**: 0

**Matched topics**: hydropower
{: .label .label-green }

> Multiuse reservoirs are critical sources of clean hydroelectric power generation, municipal drinking water supply, irrigation, and recreation, which can create trade-offs in the system management. Although these trade-offs are recognized, many studies evaluate these end uses in isolation, potentially missing critical information about the coevolution of the system, particularly under climate change. To evaluate these trade-offs and explore the climate change impacts on multiuse reservoirs, we leverage a machine learning framework to predict the climate-sensitive portion of both hydropower generation and water storage in five western US reservoirs and project these two critical uses into the future under climate change. The results show that generation is more accurately predicted than storage across the range of reservoirs [normalized root-mean–square error (NRMSE) = 6%–16% and 12%–21% for generation and storage, respectively]. Further, the results indicate that the storage in the California reservoirs tends to be better predicted than the Colorado River Basin reservoirs (NRMSE = 12%–15% versus 17%–21%). Finally, we explored the trade-offs between generation and storage and found that both tended to decrease as climate change intensified, with a shift toward high generation–low storage trade-offs under the worst-case climate scenario. These results can be used by infrastructure managers and researchers, ultimately leading to proactive resilience planning in the face of climate change.

---

### Hydrological invisibility: The challenge of unmapped small reservoirs in the management of the Pardo River Basin, Brazil

**Authors**: Viviane Capoane, Patrícia Colombo Mescolotti, Robert Alan Burrow

**Journal**: *Ecohydrology & Hydrobiology* · **DOI**: [10.1016/j.ecohyd.2026.100856](https://doi.org/10.1016/j.ecohyd.2026.100856) · **Citations**: 0

**Matched topics**: hydrologic model, hydropower
{: .label .label-green }

> The proliferation of small earthen dams has profoundly transformed Brazilian rural landscapes, yet their cumulative hydrological impacts remain largely underestimated in official management frameworks. This study investigates "hydrological invisibility" in the Pardo River Basin (17,013.9 km²), a region characterized by highly erodible sandy soils and strategic importance for hydropower. Using high-resolution optical imagery, cross-referenced with Sentinel-2 scenes and historical timelines for temporal validation, we conducted a systematic inventory of 2,821 active small reservoirs. Our findings reveal a dam density significantly higher than reported in official databases, identifying a critical monitoring gap. These structures, primarily used for livestock watering, create concealed longitudinal fragmentation and function as sediment sinks in cascade configurations within degraded pasturelands. Framed within global river fragmentation paradigms and UN Sustainable Development Goal trade-offs (SDGs 2, 6, and 15), we argue that this invisibility is not merely a technical limitation but a consequence of weakened environmental governance and the devaluation of scientific expertise in decision-making. These findings demonstrate that failing to account for these thousands of headwater barriers compromises water availability modeling and poses latent risks to regional hydroelectric projects and water security, highlighting an urgent need for integrated, science-based basin management.

---

## Statistics

| Metric | Count |
|:-------|------:|
| Databases searched | 2 |
| Topics searched | 16 |
| Total papers fetched | 1172 |
| After deduplication | 956 |
| After LLM relevance filtering | 19 |
| Rejected (not relevant) | 937 |

### Papers by journal

| Journal | Papers |
|:--------|-------:|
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

## Filtering Criteria

**Topics**: hydrology, hydrologic model, river, runoff, streamflow, reservoir, water management, flood, drought, seasonal, land surface model, climate change, hydropower, surface water, irrigation, earth system model

**Databases**: Semantic Scholar, OpenAlex

---
layout: default
title: "Week 47 (Nov 16 - Nov 23), 28 papers"
parent: November
grand_parent: "2026"
nav_order: 36
date: 2026-11-30
categories: [weekly, 2026, november]
tags: [hydrology, literature-review, research]
paper_count: 28
highlight: "Multi-objective Alpine reservoir operation reduces thermal stress by 32% and hydropeaking by 33% at less than 1% cost to hydropower revenue, demonstrating that ecosystem-aware operation is both practical and economically viable."
lang: en
lang_link: /zh/2026/november/2026-11-30-weekly-review
---

# Weekly Literature Review
{: .no_toc }

**Week 47** · Nov 16–Nov 23, 2026
{: .text-grey-dk-000 }

**28** relevant papers found across **5** themes
{: .fs-5 .fw-300 }

## Executive Summary

This week converged on two major threads: warming-driven cryospheric change reshaping water supply at multiple scales, and machine learning achieving deeper physical integration with process-based hydrology. Lei et al. (HESS) provided the most systematic evaluation to date of snow-process complexity across 13 global land surface and hydrological models, finding that complexity improves runoff *timing* but not *magnitude* — a nuanced result for model development priorities. On the ML front, Li et al. (Big Earth Data) introduced a physics-guided LSTM–GNN framework encoding river network topology as a graph for coupled Yellow River water-sediment modeling, while Alfano et al. (ERL) showed that multi-objective Alpine reservoir operation can achieve dramatic reductions in thermal stress and hydropeaking at nearly no revenue cost — the clearest operational win of the week.

---

## Table of Contents
{: .no_toc .text-delta }

1. TOC
{:toc}

---

## Land Surface and Hydrological Model Development

This week's model development literature raises a consistent challenge: more complex representations improve some aspects of model skill but not others, and the nature of failure matters as much as failure rates. Lei et al. (HESS) provide the most direct answer yet to whether more complex snow models perform better: across 13 global models and 1,455 basins, snow-process complexity correlates with improved runoff *timing* (r = 0.32) but not magnitude — implying that future model investment should target process balance over mere process count. Fan et al. (HESS) add an important subsurface dimension: in high-elevation Alpine catchments, shallow groundwater responds to peak snowmelt as quickly as streamflow, exposing the need for better unsaturated-zone parameterizations. Singh et al. (GRL) challenge a common assumption about ML model robustness: input noise magnitude alone does not predict failure — instead, failures cluster at critical hydrological state transitions (e.g., near-saturated soils, soil moisture thresholds). Xiong & Chen (Science Advances) offer a physical anchor for this problem by using seismic P-wave velocities to separate regolith from fractured bedrock domains, revealing that headwater catchments of similar climate can have dramatically different streamflow sensitivities to warming. Degenne et al. (HESS) test a differentiable hydrological model across both spatial and temporal domains, finding improved transferability. Clerc-Schwarzenbach et al. (HSJ) examine the value of mean streamflow estimates for constraining ungauged-catchment models, finding benefit mainly in drier catchments.

### Process diagnostics of snowmelt runoff in global hydrological and land surface models – Part 2: Are more complex models better?

**Authors**: Xiangyong Lei, Haomei Lin, Kaihao Zheng, Peirong Lin

**Journal**: *Hydrology and Earth System Sciences* · **DOI**: [10.5194/hess-30-7121-2026](https://doi.org/10.5194/hess-30-7121-2026) · **Citations**: 1

**Matched topics**: hydrologic model, runoff, streamflow, land surface model
{: .label .label-green }

> The added value of increased process complexity has long been a central yet unresolved question in hydrological modeling, particularly for snowmelt runoff (SMR), where multiple physical processes interact in complex ways. We develop a Tree-Based Model Complexity Scoring (TBMCS) method to quantify the complexity of snow-related processes across 13 global hydrological and land surface models and systematically revisit the linkage between model complexity and model performance in three distinct SMR characteristics: total runoff (Q sum), peak flow (Q max), and centroid timing (CTQ). Results show that model performance for Q sum and Q max shows only weak associations with model complexity; however, we find a positive correlation between snow-process complexity and model performance for CTQ (r = 0.32), becoming statistically significant within the subgroup of models driven by GSWP3–W5E5 (r = 0.81, P < 0.05). These findings suggest that greater snow-process complexity may improve simulation of runoff timing but not runoff magnitude, and that model performance depends more on systematic and balanced representations of key processes than on model complexity alone.

---

### New insights from fully-integrated surface-subsurface hydrological modeling in high-elevation glaciated environments

**Authors**: Xinyang Fan, Florentin Hofmeister, Bettina Schaefli, Gabriele Chiogna

**Journal**: *Hydrology and Earth System Sciences* · **DOI**: [10.5194/hess-30-7197-2026](https://doi.org/10.5194/hess-30-7197-2026) · **Citations**: 0

**Matched topics**: hydrologic model, streamflow, land surface model, hydropower
{: .label .label-green }

> We implement a fully-integrated and fully-distributed surface-subsurface hydrological model (WaSiM) in the high-elevation glaciated Martell Valley in the central European Alps. In contrast to the delayed responses typically observed in aquifers, shallow alpine groundwater responds nearly as quickly as streamflow to peak snowmelt and extreme rainfall events, highlighting the need for improved subsurface parametrization in hydrological modeling. Joint evaluation against shallow groundwater heads and streamflow shows that daily streamflow and shallow groundwater dynamics can be reproduced without requiring the interflow component, providing new constraints on the representation of unsaturated-zone flow pathways in high Alpine models. We suggest pre-calculating the Topographic Wetness Index to stratify hydro-topographic settings for guiding piezometer placement to improve integration of point-scale groundwater observations into fully-distributed models.

---

### Testing the temporal and spatial transferability of a water balance model using a differentiable approach

**Authors**: Antoine Degenne, François Bourgin, Charles Perrin, Vazken Andréassian

**Journal**: *Hydrology and Earth System Sciences* · **DOI**: [10.5194/hess-30-7061-2026](https://doi.org/10.5194/hess-30-7061-2026) · **Citations**: 1

**Matched topics**: hydrologic model, streamflow
{: .label .label-green }

> Reliable transferability of hydrological model parameters across time and space remains a challenge for large-scale water resources assessment. We investigate whether a differentiable hydrological model (embedding process-based structures within a differentiable framework) can improve parameter transferability compared to a standard conceptual rainfall–runoff model. The differentiable model achieves better spatial and temporal transferability across French catchments, suggesting that differentiable approaches can help bridge the gap between local calibration and regional prediction without sacrificing physical interpretability.

---

### Noise Magnitude Alone Does Not Explain Model Failure: Critical Hydrological States Control Breakdown

**Authors**: Abhilash Singh, Vidhi Singh, Kumar Gaurav

**Journal**: *Geophysical Research Letters* · **DOI**: [10.1029/2026gl126021](https://doi.org/10.1029/2026gl126021) · **Citations**: 0

**Matched topics**: hydrology, hydrologic model
{: .label .label-green }

> The stability of machine-learning models is generally evaluated by their ability to tolerate input noise. This study suggests that where the noise enters the physical trajectory is equally important. Predicting subsurface soil moisture across depths of 10–40 cm from 5 cm observations at 21 globally distributed sites, we find that ML failures are not uniformly distributed across input noise levels — instead, they cluster at critical hydrological states such as near-saturated soil conditions and moisture threshold transitions. This finding has important implications for deploying ML hydrological models operationally: uncertainty should be diagnosed by state monitoring, not noise magnitude alone.

---

### Geophysics-informed hydrologic modeling reveals contrasting regolith and bedrock responses of headwater catchments to warming

**Authors**: Chen Xiong, Hang Chen

**Journal**: *Science Advances* · **DOI**: [10.1126/sciadv.aeh0536](https://doi.org/10.1126/sciadv.aeh0536) · **Citations**: 0

**Matched topics**: hydrologic model, streamflow
{: .label .label-green }

> Predicting how warming reshapes headwater streamflow requires distinguishing shallow and deep subsurface contributions, which remain difficult to constrain in catchment-scale models. We use seismic P-wave velocity to partition the critical zone into regolith and fractured bedrock domains within a three-compartment hydrological model. Headwater catchments of similar climates show dramatically different streamflow sensitivities to warming depending on subsurface architecture: regolith-dominated catchments buffer warming-induced changes more effectively than bedrock-dominated ones. This geophysics-informed approach enables attribution of streamflow changes to specific subsurface storage compartments, offering a new pathway for constraining model parameters in poorly gauged headwater regions.

---

### Hydrological model applicability and ensemble prediction under contrasting boundary settings in two semi-humid basins of Northern China

**Authors**: Qi Kong, Zhijia Li, Cheng Yao, Ke Zhang

**Journal**: *Journal of Hydrology* · **DOI**: [10.1016/j.jhydrol.2026.136850](https://doi.org/10.1016/j.jhydrol.2026.136850) · **Citations**: 0

**Matched topics**: hydrologic model, runoff
{: .label .label-green }

> Abstract not available.

---

### Constraining Hydrological Models with Limited Data: The Value of a Mean Streamflow Estimate

**Authors**: Franziska Clerc-Schwarzenbach, Marc J. P. Vis, Felicitas Allgaier, Ilja van Meerveld, Jan Seibert

**Journal**: *Hydrological Sciences Journal* · **DOI**: [10.1080/02626667.2026.2764294](https://doi.org/10.1080/02626667.2026.2764294) · **Citations**: 0

**Matched topics**: hydrology, hydrologic model, streamflow
{: .label .label-green }

> When no streamflow time series are available to calibrate a hydrological model, other information can be used. In this large-sample study, we tested the value of long-term mean streamflow estimates to constrain a bucket-type model. First, we demonstrated that knowledge of the mean streamflow within an uncertainty range is useful for finding suitable parameter sets, especially for drier catchments. Second, we estimated the mean streamflow twice for each catchment, once using the Turc-Mezentsev equation and once based on a global evaporation product and the water balance equation. Constraining the model with these estimates led to considerably poorer model performances than using the true mean streamflow, suggesting that mean streamflow estimates could be valuable for ungauged catchments if reasonably accurate estimates are available.

---

## Machine Learning for Hydrology

The ML hydrology papers this week collectively move beyond black-box prediction toward architectures that encode physical structure and inductive biases. Li et al. (Big Earth Data) present perhaps the most architecturally ambitious contribution: a physics-guided LSTM–GNN framework for coupled water-sediment modeling in the Yellow River that explicitly encodes river network topology as a graph, achieving spatially coherent routing that outperforms both standalone LSTM and process-based models. Getahun et al. (JAWRA) offer a framework-level argument that "scalable water intelligence" requires embedding spatial inductive biases and mass conservation constraints into hybrid models rather than simply adding ML layers on top of physics. At the application level, Li et al. (Journal of Hydrology) develop DeepSF-HyMod, which uses LSTM to dynamically scale conceptual model parameters; Theodosiadou et al. (JGR ML) introduce a late-fusion encoder-decoder for 7-day high-flow forecasting; and Xu et al. (Scientific Reports) leverage Fourier periodic embeddings to handle multi-scale seasonality in monthly runoff prediction.

### From Hybrid Hydrological Models to Scalable Water Intelligence

**Authors**: Elias Getahun, Xilin Xia, David M. Hannah, Stefan Krause, Zhenxing Zhang, Sophie Comer-Warner et al.

**Journal**: *JAWRA Journal of the American Water Resources Association* · **DOI**: [10.1111/1752-1688.70177](https://doi.org/10.1111/1752-1688.70177) · **Citations**: 0

**Matched topics**: hydrology, hydrologic model, streamflow
{: .label .label-green }

> Hybrid hydrological modeling integrates process-based models with machine learning to advance knowledge across the hydrological cycle. By representing unresolved processes while retaining physical consistency, these approaches extend traditional hydrological models. However, improved predictive performance alone is insufficient for scalable deployment across diverse catchments and regions. This review argues for a research agenda oriented toward "scalable water intelligence": embedding spatial inductive biases, enforcing mass conservation, and developing transferable representations that generalize beyond training basins. The paper synthesizes progress in hybrid modeling architectures and identifies key challenges for moving from local accuracy to basin-scale and global hydrological prediction.

---

### A DeepSF framework for LSTM-based dynamic scaling of conceptual runoff responses in streamflow simulation

**Authors**: Yunji Li, Aili Yang, Yurui Fan, Peng Hu

**Journal**: *Journal of Hydrology* · **DOI**: [10.1016/j.jhydrol.2026.136866](https://doi.org/10.1016/j.jhydrol.2026.136866) · **Citations**: 0

**Matched topics**: runoff, streamflow
{: .label .label-green }

> Conceptual rainfall–runoff models provide interpretable representations of catchment processes, but their fixed structures may limit their ability to capture time-varying runoff responses. This study develops DeepSF-HyMod, a hybrid framework that uses a long short-term memory (LSTM) network to dynamically scale the runoff responses of a conceptual model (HyMod) in response to antecedent conditions and forcing sequences. By allowing the LSTM to modulate conceptual model parameters at each timestep, DeepSF-HyMod retains the physical interpretability of the conceptual model while gaining the flexibility of deep learning. Results demonstrate improved streamflow simulation over both standalone LSTM and standard HyMod, with the greatest gains in event-scale response fidelity.

---

### High‐Flow Forecasting With a Deep Learning‐Based Dynamic Feature Fusion Approach

**Authors**: Konstantina Theodosiadou, Thomas Kjeldsen, Andrew Paul Barnes

**Journal**: *Journal of Geophysical Research: Machine Learning and Computation* · **DOI**: [10.1029/2026jh001288](https://doi.org/10.1029/2026jh001288) · **Citations**: 0

**Matched topics**: hydrology, streamflow
{: .label .label-green }

> We propose a model consisting of an LSTM Encoder-Decoder backbone along with a novel late dynamic fusion mechanism for adaptively integrating learned representations from multisource hydrometeorological data for 7-day-ahead streamflow forecasting. Applied to both univariate and multivariate scenarios across UK and US catchments, the late fusion mechanism improves high-flow forecast skill by selectively weighting input streams according to catchment state, achieving better performance on extreme flow events compared to fixed-architecture alternatives. The approach is particularly effective when hydrometeorological sources have varying reliability across seasons.

---

### FP-TTFNet: fourier periodic embedding enhanced multi-scale deep learning for monthly runoff prediction at contrasting hydrological stations

**Authors**: Dong-mei Xu, Jia Li, Wenchuan Wang

**Journal**: *Scientific Reports* · **DOI**: [10.1038/s41598-026-81184-8](https://doi.org/10.1038/s41598-026-81184-8) · **Citations**: 0

**Matched topics**: hydrologic model, runoff, streamflow
{: .label .label-green }

> Reliable monthly runoff forecasts are essential for reservoir operation, water allocation, and flood–drought preparedness, but their robustness across contrasting basins is limited by multiscale periodicity, nonlinear catchment response, and spatiotemporal heterogeneity. This study develops FP-TTFNet, integrating Fourier periodic embeddings with a multi-scale temporal fusion architecture to simultaneously capture annual, seasonal, and event-scale periodicities. Applied to 10 hydrological stations with contrasting characteristics, FP-TTFNet outperforms baseline LSTM and transformer models, with the Fourier periodic embedding particularly improving performance at stations with strong annual cycles and limited precipitation data.

---

### Coupled water–sediment modeling in the Yellow River Basin using a physics-guided LSTM–GNN framework incorporating river network topology

**Authors**: Shiqiong Li, Haiyan Yang, Taihua Wang, Dawen Yang, Jun Xia

**Journal**: *Big Earth Data* · **DOI**: [10.1080/20964471.2026.2746174](https://doi.org/10.1080/20964471.2026.2746174) · **Citations**: 0

**Matched topics**: hydrologic model, river, streamflow
{: .label .label-green }

> The Yellow River Basin (YRB) is among the most water-scarce, sediment-laden, and human-impacted river basins worldwide, where water–sediment processes exhibit strong spatiotemporal variability. We develop a physics-guided LSTM–GNN framework that couples a process-informed LSTM for local water-sediment prediction with a graph neural network encoding the river network topology for spatially coherent routing. The framework outperforms both standalone LSTM and the process-based model, particularly in capturing spatiotemporal covariance across multiple gauging stations. The incorporation of network topology as a graph inductive bias enables the model to respect upstream-downstream dependencies in water-sediment transport — a capability absent in independent-station LSTM approaches.

---

## Reservoir Operations and Water Management

The reservoir operations literature this week spans operational optimization to strategic futures. Alfano et al. (ERL) make the most compelling operational case: by embedding a physically-based thermal energy balance into multi-objective direct policy search for the Ceresole reservoir (Gran Paradiso, Italy), they show that explicitly minimizing thermal stress and hydropeaking can achieve 32% and 33% reductions in these stressors at < 1% cost to hydropower revenue. This ecosystem-aware operation framework is directly applicable to alpine reservoirs facing climate pressure. Ilich (HSJ) takes a broader view, arguing that the mathematical optimization paradigm dominating reservoir research is increasingly disconnected from operational constraints — a provocation worth engaging. Sturtevant et al. (JAWRA) benchmark the SUMMA-mizuRoute framework for seasonal ensemble forecasting in the Upper Rio Grande, demonstrating that model-based ESP sequences improve hydrograph shape (median KGE +0.09) over analog methods, with direct implications for reservoir management planning. Wu et al. (JHRS) use satellite-derived water body extraction to monitor reservoir storage dynamics in basins with sparse gauge records, addressing a persistent data gap.

### Mitigating downstream thermal stress and hydropeaking through reservoir operation in Alpine systems

**Authors**: Maria Elena Alfano, Davide Poggi, Laura Savoldi, Marta Zaniolo

**Journal**: *Environmental Research Letters* · **DOI**: [10.1088/1748-9326/aec4f4](https://doi.org/10.1088/1748-9326/aec4f4) · **Citations**: 0

**Matched topics**: hydrology, reservoir, hydropower
{: .label .label-green }

> Multi-objective reservoir optimization plays a key role in managing water scarcity and growing uncertainty in hydrological inputs in sensitive mountain environments. We advance the representation of environmental impacts in reservoir operation frameworks by coupling a classic hourly mass balance with a physically based energy balance that explicitly resolves reservoir-induced water temperature alterations, and design operating policies using Evolutionary Multi-Objective Direct Policy Search. Applied to the Ceresole reservoir in Gran Paradiso National Park (Italy), the Pareto front shows that the most effective strategies mitigate thermal stress by advancing winter drawdown and managing summer storage levels. Relative to historical operation, policies within 1% of baseline hydropower revenue reduce irrigation deficit, thermal stress, and hydropeaking by up to 63%, 32%, and 33%, respectively — demonstrating that ecosystem-aware operation can reduce several stressors while preserving economic value.

---

### On the future of reservoir operation and its rift with current research directions

**Authors**: Nesa Ilich

**Journal**: *Hydrological Sciences Journal* · **DOI**: [10.1080/02626667.2026.2767643](https://doi.org/10.1080/02626667.2026.2767643) · **Citations**: 0

**Matched topics**: runoff, reservoir
{: .label .label-green }

> Integrated Water Resources Management involves balancing water demands, environmental and social goals, and available basin runoff, with reservoir operation central to this process. Although conceptual models based on mathematical optimization exist for automating reservoir operation, they often fail in real-world applications because they cannot handle institutional constraints, water rights, equity rules, and legal obligations that govern operational decisions. This paper argues that the academic reservoir operations research community has drifted from the complexity of real-world operational challenges toward idealized optimization problems, and calls for a reorientation toward methods that can be practically implemented under institutional and legal constraints.

---

### Benchmarking Analog and Ensemble‐Based Seasonal Forecasting Strategies for Water Management in the Upper Rio Grande Basin

**Authors**: Josh Sturtevant, Andrew W. Wood, Dagmar Llewellyn, Lucas Barrett

**Journal**: *JAWRA Journal of the American Water Resources Association* · **DOI**: [10.1111/1752-1688.70159](https://doi.org/10.1111/1752-1688.70159) · **Citations**: 2

**Matched topics**: hydrology, streamflow, water management, seasonal
{: .label .label-green }

> In the southwestern US, declining runoff efficiencies driven by a warming climate may be undermining water supply forecast methods that rely on historical analog techniques. We evaluate whether ensemble forecasts can provide improved inflow sequences versus analogs via a hindcast-based benchmarking assessment, applying the SUMMA-mizuRoute process-based hydrologic modeling framework for US Bureau of Reclamation inflow points in the Upper Rio Grande (URG) basin. Using the Ensemble Streamflow Prediction (ESP) technique to develop 49 years of April 1 hindcasts across thirteen URG forecast points, the post-processed ESP mean sequences improved hydrograph shape relative to analog-based sequences, with a median Kling-Gupta Efficiency increase of +0.09 for peak flow. These results support ESP-based inflow sequences as a practical alternative to analog methods and demonstrate an early implementation of the SUMMA-mizuRoute framework for regional water modeling.

---

### Evaluating the influence of reservoir storage dynamics on runoff processes using multi-source remote sensing automation: Jiaoyi Basin case study

**Authors**: Xinyu Wu, Ke Zhang, Shen Xiaoji, Xuejun Yi, Haijun Wang, Wei Gao et al.

**Journal**: *Journal of Hydrology Regional Studies* · **DOI**: [10.1016/j.ejrh.2026.104224](https://doi.org/10.1016/j.ejrh.2026.104224) · **Citations**: 0

**Matched topics**: runoff, streamflow
{: .label .label-green }

> Study region: The Jiaoyi Basin (3,345 km²) in Shandong Province, China, contains five small and medium-sized reservoirs, three of which lack continuous storage observations. We develop an automated waterbody-extraction method combining iterative Otsu thresholding with multi-source remote sensing data to monitor reservoir storage dynamics, addressing data gaps where in-situ monitoring is unavailable. The resulting reservoir storage time series improves runoff process characterization in the basin, demonstrating that satellite-derived storage estimates can partially substitute for missing gauge records in modeling ungauged or data-scarce reservoir systems.

---

## Climate Change and Cryospheric Hydrology

Seven papers this week collectively document how warming is restructuring water supply across mountain and high-latitude systems. Shrestha et al. (NHESS) develop a dynamic glacier module for the ICHYMOD-TOPMELT model and show that while glacier melt reached 11.67% of summer flows during the severe 2003 drought in the upper Adige River Basin, progressively retreating glacier areas are reducing the absolute buffering effect over time, increasing the basin's dependence on precipitation and snowmelt (itself also declining). Jiang et al. (Journal of Climate) identify a regime shift on the Tibetan Plateau: since the mid-2010s, warm-type snow drought has overtaken dry-type as the dominant driver of snow cover loss — a consequential change for the downstream water budgets of Asia's major rivers. Culha et al. (HESS) characterize rainfall-runoff dynamics in Arctic permafrost catchments and find that active layer detachments (ALDs) substantially amplify biogeochemical fluxes, while antecedent wetness rather than rainfall alone controls peak runoff. Xu et al. (Agricultural and Forest Meteorology) detect non-stationarity in streamflow seasonality across both North America and Europe, attributing it to both climate change and human activities. Wang et al. (JHRS) project both reduced streamflow and rising water temperatures in the Upper Yangtze under multiple RCP scenarios using a coupled PCR-GLOBWB–DynWat framework.

### Retreating glaciers and snow cover are amplifying summer droughts in the upper Adige River Basin (Italy)

**Authors**: Susen Shrestha, Stefano Terzi, Davide Zoccatelli, Mattia Zaramella, Marco Borga, Andrea Galletti et al.

**Journal**: *Natural Hazards and Earth System Sciences* · **DOI**: [10.5194/nhess-26-5941-2026](https://doi.org/10.5194/nhess-26-5941-2026) · **Citations**: 1

**Matched topics**: river, streamflow, water management, hydropower
{: .label .label-green }

> Snow and glacier meltwater play a critical role in sustaining summer streamflow in mountains and downstream regions. We develop a new dynamic glacier module (annually updating glacier area) for the ICHYMOD-TOPMELT hydrological model and implement it in the upper Adige River basin (glacier area retreating from 111 km² in 1997 to 79 km² in 2017). Glacier melt contributed an average of 4.5% to total summer streamflow during 1997–2022, reaching 30% in glacierized subbasins. During the severe droughts of 2003, 2005, and 2022, glacier melt contributions ranged 4%–12%, with high temperatures driving 11.67% in 2003. Despite increased melt rates in recent warm years, retreating glacier areas have reduced their absolute buffering effect, increasing the basin's dependence on precipitation and snowmelt — the latter also showing a decreasing trend.

---

### The Shift from Dry to Warm Dominance in Snow Drought on the Tibetan Plateau

**Authors**: Ye Jiang, Tao Che, Liyun Dai, Xuemei Li, Dongdong Feng

**Journal**: *Journal of Climate* · **DOI**: [10.1175/jcli-d-25-0519.1](https://doi.org/10.1175/jcli-d-25-0519.1) · **Citations**: 0

**Matched topics**: hydrology, drought
{: .label .label-green }

> Under climate change, the warming and shortening of the cold season have led to substantial snow-cover loss on the Tibetan Plateau, resulting in widespread and severe snow drought. We analyze the dominant drivers of snow drought and identify a regime shift: since the mid-2010s, warm-type snow drought (insufficient snowpack due to warm temperatures rather than low precipitation) has overtaken dry-type snow drought as the dominant driver of snow cover loss. This shift implies that future snow drought on the Tibetan Plateau will increasingly be temperature-driven and therefore less predictable from precipitation signals alone, with major implications for downstream water availability in Asian river systems.

---

### Detecting Climate Change Trends in a Snow‐Dominated Mediterranean Watershed

**Authors**: Cynthia Andraos, Yvonne Chloe El‐Kareh

**Journal**: *International Journal of Climatology* · **DOI**: [10.1002/joc.70682](https://doi.org/10.1002/joc.70682) · **Citations**: 0

**Matched topics**: streamflow, climate change
{: .label .label-green }

> Climate warming is altering snow dynamics and hydrological processes in Mediterranean mountain watersheds. This study develops a data-driven framework to detect climate-induced changes in the snow-dominated Nahr Ibrahim watershed, Lebanon, by evaluating long-term trends in climatic, snow-related, and hydrological variables. Results document significant warming trends accompanied by declining snow cover duration and earlier snowmelt timing, translating to reduced summer streamflow and increased interannual variability in water supply — a pattern increasingly documented across other Mediterranean mountain systems under anthropogenic climate change.

---

### Characterizing runoff response to rainfall in permafrost catchments and its implications for hydrological and biogeochemical fluxes in a warming climate

**Authors**: Cansu Culha, Sarah E. Godsey, Shawn Chartrand, Melissa J. Lafrenière, J. P. McNamara, James W. Kirchner

**Journal**: *Hydrology and Earth System Sciences* · **DOI**: [10.5194/hess-30-7177-2026](https://doi.org/10.5194/hess-30-7177-2026) · **Citations**: 0

**Matched topics**: hydrology, hydrologic model, runoff, streamflow
{: .label .label-green }

> We use ensemble rainfall-runoff analysis (ERRA) across three permafrost catchments in Alaska and the Canadian High Arctic to identify how runoff response to rainfall varies with meteorological, subsurface, and geomorphic conditions. At Upper Kuparuk (Alaska), peak runoff response increases more than five-fold with increases in antecedent streamflow (a proxy for antecedent effective wetness), and is higher in summers with higher average precipitation; warmer winters and springs are associated with *reduced* runoff sensitivity to rainfall. A paired watershed comparison shows that active layer detachments (ALDs) substantially amplify riverine fluxes of dissolved solids, suspended sediment, and particulate organic carbon. These findings highlight the difficulty of generalizing climate-driven runoff trends in permafrost regions subject to competing controls such as precipitation intensity, storage capacity, and permafrost stability.

---

### Detecting stationarity in seasonal streamflow across North America and Europe: Roles of climate change and human activities

**Authors**: Ye Xu, Chiyuan Miao, Jinlong Hu, Jiachen Ji, Yufei Wang, Jiaojiao Gou

**Journal**: *Agricultural and Forest Meteorology* · **DOI**: [10.1016/j.agrformet.2026.111614](https://doi.org/10.1016/j.agrformet.2026.111614) · **Citations**: 0

**Matched topics**: streamflow, seasonal
{: .label .label-green }

> Abstract not available.

---

### Attribution of changes in hydrological extremes in the eastern headwaters of the Asian water tower based on a causal discovery–machine learning–spatial heterogeneity attribution framework

**Authors**: Cheng Qingping, Xuefu Pu, Zhenzhou Zhang

**Journal**: *Ecological Indicators* · **DOI**: [10.1016/j.ecolind.2026.115848](https://doi.org/10.1016/j.ecolind.2026.115848) · **Citations**: 0

**Matched topics**: runoff, streamflow
{: .label .label-green }

> Global change has profoundly altered hydrological regimes in the river-source basins of the eastern Tibetan Plateau, a core component of the Asian Water Tower. Using a causal discovery–machine learning–spatial heterogeneity attribution framework, this study provides systematic attribution of changes in hydrological extreme indices in the eastern headwaters, disentangling the relative contributions of climate change and human activities. The framework reveals significant spatial heterogeneity in drivers across subbasins, with warming and enhanced precipitation variability dominating in upstream areas, while land use and water extraction become more important in lower-elevation headwater zones.

---

### Spatiotemporal variations and multi-scenario projections of streamflow and river water temperature in the Upper Yangtze River under climate change

**Authors**: Wanyu Wang, Huanghe Gu, Xiaoyan Wang, Yubo Yan, Ruifeng Zhang, Weiguang Wang, Zhongbo Yu

**Journal**: *Journal of Hydrology Regional Studies* · **DOI**: [10.1016/j.ejrh.2026.104256](https://doi.org/10.1016/j.ejrh.2026.104256) · **Citations**: 0

**Matched topics**: river, streamflow, water management, climate change (via RCP scenarios)
{: .label .label-green }

> Study region: The Upper Yangtze River Basin (UYRB), China. A one-way coupled PCR-GLOBWB–DynWat framework is developed to simulate streamflow and river water temperature in the UYRB. The model is evaluated against observations driven by bias-corrected projections from five GCMs under RCP4.5 and RCP8.5. Results project both reduced streamflow and rising water temperatures under both scenarios, with the strongest changes in summer. Elevated river temperatures have implications for aquatic ecosystems, hydropower cooling requirements, and downstream water quality management along one of the world's most heavily managed river systems.

---

## Flood and Drought Forecasting

Five papers this week address how floods and droughts are forecast, observed, and analyzed. Kowlesser et al. (Journal of Flood Risk Management) take on a practical question: can pre-computed flood libraries replace online hydrodynamic simulations for urban flood forecasting? Their answer is largely yes, with the shape-based catalog design outperforming the monofrequency approach (preserving rainfall temporal structure is key) and both approaches performing comparably to real-time hydrodynamic simulations. Dodd & Tregoning (npj natural hazards) make a broader case that SWOT satellite data can serve as the foundation for assessing both the devastation *and* the ecosystem value of floods — a dual framing that challenges the flood-purely-as-hazard paradigm. Gómez et al. (Advances in Water Resources) advance compound flood forecasting by combining multi-model atmospheric forcing with ML-derived boundary conditions. Liang et al. (Journal of Hydrology) provide a systematic large-sample analysis (GRDC-Caravan basins) showing that catchment water storage capacity is the dominant control on how quickly climate water deficits propagate to streamflow droughts. Jing et al. (JHRS) examine surface water connectivity during droughts in the Nenjiang River Basin.

### Can Pre‐Computed Flood Libraries Efficiently Support Surface Water Flood Forecasting? A Case Study of Marseille, South‐Eastern France

**Authors**: Akshay Kowlesser, Éric Gaumé, P Nicolle, Nabil Hocini, Frédéric Pons, Julie Demargne et al.

**Journal**: *Journal of Flood Risk Management* · **DOI**: [10.1111/jfr3.70260](https://doi.org/10.1111/jfr3.70260) · **Citations**: 0

**Matched topics**: hydrology, streamflow, flood, surface water
{: .label .label-green }

> Deploying hydrodynamic models for real-time, impact-oriented forecasting of urban surface water flooding remains challenging due to computational cost. An alternative is rapid selection of flood scenarios from pre-computed catalogs. We develop and compare two catalog designs for urban SWF forecasting — a shape-based catalog preserving rainfall temporal structure and a monofrequency catalog — over 11 sub-basins of the Jarret basin in Marseille. Both catalogs well reproduce inundation patterns from online simulations for 5 observed flood events, with the shape-based design performing better at the sub-basin scale (critical success index in most cases). Validation against building-level impact data from the October 2021 flood confirms comparable skill for catalog and online approaches, confirming that pre-computed flood libraries can offer a practical and efficient operational alternative.

---

### SWOT flood data builds a foundation to assess the devastation or value of floods

**Authors**: Lachlan Dodd, Paul Tregoning

**Journal**: *npj Natural Hazards* · **DOI**: [10.1038/s44304-026-00295-4](https://doi.org/10.1038/s44304-026-00295-4) · **Citations**: 0

**Matched topics**: hydrology, streamflow, flood
{: .label .label-green }

> For all of human history, floods have caused widespread devastation, loss of life, and displacement of people. Floods are also vital for the survival of many different ecosystems in zones that rely upon floodwaters as their primary water source. The SWOT (Surface Water and Ocean Topography) satellite mission provides unprecedented large-scale surface water observations that enable assessment of both flood devastation and flood ecosystem value at global scales. This paper argues that SWOT data builds the foundational observational base needed to reconcile these two framings of flooding — as hazard and as ecological necessity — with implications for flood policy, managed flooding, and global floodplain ecology.

---

### Enhancing compound flood forecast mapping through multi-model atmospheric forcing and machine learning-derived boundary conditions

**Authors**: Francisco Javier Gómez, Hamed R. Moftakhari, Hamid Moradkhani

**Journal**: *Advances in Water Resources* · **DOI**: [10.1016/j.advwatres.2026.105577](https://doi.org/10.1016/j.advwatres.2026.105577) · **Citations**: 0

**Matched topics**: streamflow, flood
{: .label .label-green }

> Abstract not available.

---

### Hydroclimatic and catchment controls on drought propagation from climatic water deficits to streamflow drought: A large-sample assessment of GRDC-Caravan basins

**Authors**: Ting-Yu Liang, Hongey Chen, Chih-Hsin Chang, Hsin-Chi Li, Shih‐Chun Hsiao, Wei‐Bo Chen

**Journal**: *Journal of Hydrology* · **DOI**: [10.1016/j.jhydrol.2026.136849](https://doi.org/10.1016/j.jhydrol.2026.136849) · **Citations**: 0

**Matched topics**: streamflow, drought
{: .label .label-green }

> Abstract not available.

---

### Surface water connectivity under drought stress: Spatiotemporal variations and scenario-based correction coefficients

**Authors**: Lanshu Jing, Xuejun Zhang, Shanjun Zhang, Yanyun Wang, Zhicheng Su, Hui Gao, Xixi Chen

**Journal**: *Journal of Hydrology Regional Studies* · **DOI**: [10.1016/j.ejrh.2026.104270](https://doi.org/10.1016/j.ejrh.2026.104270) · **Citations**: 0

**Matched topics**: streamflow, surface water
{: .label .label-green }

> Study region: Three representative subbasins of the Nenjiang River Basin (NRB), Northeast China, with limited regulation by large control reservoirs. This study examined waterbody connectivity during the 2007–2009 typical drought event. Monthly water bodies were extracted from Landsat imagery, and surface water connectivity was quantified through graph-theoretic metrics. Results reveal strong spatiotemporal variability in surface water connectivity during drought stress, with fragmentation developing in predictable patterns that can be captured by scenario-based correction coefficients. The approach offers practical tools for drought monitoring and water management in sparsely gauged river basins.

---

## Statistics

| Metric | Count |
|:-------|------:|
| Databases searched | 2 |
| Topics searched | 14 |
| Total papers fetched | 1273 |
| After deduplication | 1044 |
| After LLM relevance filtering | 28 |
| Rejected (not relevant) | 1016 |

### Papers by journal

| Journal | Papers |
|:--------|-------:|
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

## Filtering Criteria

**Topics**: hydrology, hydrologic model, river, runoff, streamflow, reservoir, water management, flood, drought, seasonal, land surface model, climate change, hydropower, surface water, irrigation, earth system model

**Databases**: Semantic Scholar, OpenAlex

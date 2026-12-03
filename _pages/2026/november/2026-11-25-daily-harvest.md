---
layout: default
title: "Nov 25, 3 papers"
parent: November
grand_parent: "2026"
nav_order: 25
date: 2026-11-25
categories: [daily, 2026, november]
tags: [hydrology, paper-harvest, research]
paper_count: 3
highlight: "AI-powered continental-scale flood routing (River-GFNO) achieves 25–155× speedup over classical Muskingum–Cunge while maintaining NSE = 0.995 across the Mississippi Basin (GRL)."
lang: en
lang_link: /zh/2026/november/2026-11-25-daily-harvest
---

# Paper Harvest Report
{: .no_toc }

**Date range**: November 25, 2026
{: .text-grey-dk-000 }

**3** top-tier papers selected out of **126** total publications
{: .fs-5 .fw-300 }

## Today's Highlights

A graph Fourier neural operator (River-GFNO) trained on the Mississippi River Basin achieves 25–155× speedup over classical Muskingum–Cunge routing while maintaining near-perfect NSE, opening the door to continental-scale real-time flood forecasting. A complementary study at the Wax Lake Delta reveals that nonlinear hydrodynamic interactions can amplify water levels beyond water depth in shallow deltaic environments, with direct implications for storm surge and compound flooding prediction. A global meta-analysis of post-fire soil degradation rounds out today's harvest, showing that runoff and sediment yield recover within 3–4 years but deeper soil functions recover far more slowly.

---

## Table of Contents
{: .no_toc .text-delta }

1. TOC
{:toc}

---

## Top-Tier Journal Papers

### Continental‐Scale Dynamic Flood Routing via Graph Fourier Neural Operator

**Authors**: Chaopeng Shen, Wencong Yang, Haoyu Ji

**Journal**: *Geophysical Research Letters* · **DOI**: [10.1029/2026gl124623](https://doi.org/10.1029/2026gl124623)

**Matched topics**: river, flood
{: .label .label-green }

> Accurate and timely flood forecasting for large river networks (or "graphs") requires fast routing. Muskingum–Cunge (MC) routing captures nonlinear flood dynamics but its sequential time stepping can create barriers to near‐real‐time warnings and hybrid training. Linear time‐invariant (LTI) spectral methods are fast but miss flow‐dependent celerity effects. We present River‐GFNO, a graph‐structured, space‐time‐decoupled surrogate that approximates MC as a learned mixture of linear regimes, each solved spectrally in parallel. A temporal convolutional neural network blends regimes based on routed discharge, capturing nonlinear flood propagation while closely conserving mass. Applied to the Mississippi River Basin, River‐GFNO achieves overall median outlet Nash‐Sutcliffe efficiency (NSE) = 0.995, reduces NRMSE by 45%–81% over LTI for medium‐to‐large subgraphs and runs 25–155× faster than differentiable MC. Appropriate trunk–leaf decomposition is crucial for accurate cascaded inference across the network, including arid regions where LTI fails. This scheme enables continental‐scale knowledge learning on river networks.

---

### Multidimensional Soil Degradation and Contrasting Functional Recovery After Fire

**Authors**: Liangang Xiao, Yudi Wang, Rongqin Zhao, Zhixiang Xie, Zengtao You

**Journal**: *Geophysical Research Letters* · **DOI**: [10.1029/2026gl125474](https://doi.org/10.1029/2026gl125474)

**Matched topics**: runoff
{: .label .label-green }

> Fires are intensifying globally, yet post‐fire erosion, soil degradation, and mitigation outcomes are typically studied in isolation, limiting an integrated understanding of fire‐driven soil degradation and recovery. Here, we synthesize 9,390 observations from 366 studies to quantify fire‐induced changes in hydrological, structural, chemical, and biological soil properties, and assess the effectiveness of post‐fire mitigation in alleviating post‐fire disturbances. Fire induces coordinated degradation of soil structure, nutrients, and microbial properties, while disproportionately increasing sediment yield relative to runoff. Runoff and sediment recover within 3–4 years, whereas many soil functional properties show slower and more variable recovery, with structural and nutrient indicators showing greater degrees of recovery than microbial and biochemical functions. This synthesis reveals coordinated but asynchronous patterns of soil degradation and recovery. The contrast between relatively rapid erosion control and more limited soil functional responses highlights a fundamental constraint on post‐fire ecosystem resilience under intensifying fire regimes.

---

### Hydrodynamic Nonlinear Interactions in River‐Dominated Deltas: Wax Lake Delta (Louisiana, USA)

**Authors**: Sajjad Feizabadi, Sarah M. Brannum, Chunyan Li, Matthew Hiatt, Madoche Jean Louis

**Journal**: *Geophysical Research Letters* · **DOI**: [10.1029/2026gl126237](https://doi.org/10.1029/2026gl126237)

**Matched topics**: river, flood, coastal
{: .label .label-green }

> Understanding nonlinear interactions is essential for predicting storm surge, compound flooding, and coastal management. While individual forcing mechanisms are well studied, quantitative assessments of nonlinear interactions within shallow deltaic environments remain largely unexplored. Here, numerical experiments are conducted to quantify nonlinear interactions influencing water level and range, flow velocities, and momentum‐balance in Wax Lake Delta, a river‐dominated delta. Nonlinear interactions in the shallow delta can intensify water level variability to exceed the water depth, leading to inundation of floodplains that would remain dry under linear forcing; amplify peak velocities; and produce divergent effects across geomorphic zones—enhancing tidal range and velocity magnitude by more than a factor of two in sub‐aerial regions, while damping them in deeper channels and floodplains. Momentum analysis reveals the strongest nonlinear variability in pressure‐gradient, friction, and advective acceleration. Findings underscore the role of nonlinearity in shaping deltaic processes with implications for geomorphology and ecosystem function.

---

## AI for Science

### How AI is changing research

- **[A new scaling law for biological foundation models](https://www.nature.com/articles/s42256-026-01351-4)** (Nature Machine Intelligence, 2026-11-25) — Empirical scaling laws reveal how much data and compute are needed to train performant domain-specific foundation models in biology. The same framework should inform how the earth-science community sizes investments in geoscience foundation models like EarthPT and Prithvi — predicting performance gains before committing large-scale training runs is now tractable with this methodology.

## Statistics

| Metric | Count |
|:-------|------:|
| Journals searched | 11 |
| Total papers fetched | 126 |
| Passed deterministic filter | 12 |
| After LLM relevance filtering | 3 |
| Rejected (not relevant) | 9 |
| AI for Science items picked | 1 |

### Papers by journal

| Journal | Papers |
|:--------|-------:|
| Geophysical Research Letters | 3 |

## Filtering Criteria

**Topics**: hydrology, hydrologic model, river, runoff, streamflow, reservoir, water management, flood, drought, seasonal, land surface model, climate change, hydropower, surface water, irrigation, earth system model, estuary, coastal, freshwater discharge, river plume, ocean biogeochemistry, marine heatwave, paleohydrology, paleoclimate, Quaternary, Holocene, Pleistocene, fluvial geomorphology, river terrace, loess, drainage network, river capture, landscape evolution, luminescence dating

**Fields**: engineering, environmental science, computer science, geology, geography

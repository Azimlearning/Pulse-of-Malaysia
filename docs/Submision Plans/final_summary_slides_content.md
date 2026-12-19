# Final Summary Slides Content (1 to 25)

## Slide 1: Title Slide
* **Slide Title:** Mapping Suicide Vulnerability in Malaysia
* **Content/Bullets:**
  * Economic Stress, Geographic Inequality, and Access Gaps
  * Team: Dang Wangi
* **Visual:** [Official UKM Datathon 2026 Logos Top Right]
* **Speaker Note:** Welcome the judges.

## Slide 2: The Problem Definition
* **Slide Title:** Beyond an Isolated Crisis
* **Content/Bullets:**
  * Suicide in Malaysia cannot be understood merely as an individual clinical issue.
  * We observed 1,068 deaths in 2023, a 66% rise since 2020.
  * Our hypothesis: Suicide trends intersect heavily with economic stress, geographic inequality, and healthcare access gaps.
* **Visual:** Clean bullet points on a dark background. Large '1,068' callout text.
* **Speaker Note:** Emphasize the +66% jump.

## Slide 3: SDG Alignment
* **Slide Title:** Sustainable Development Goals
* **Content/Bullets:**
  * SDG 3: Good Health and Well-being.
  * SDG 8: Decent Work and Economic Growth.
  * We cannot achieve SDG 3 without strengthening the economic foundations of SDG 8.
* **Visual:** Official SDG 3 (Green) and SDG 8 (Burgundy) icons.
* **Speaker Note:** Mention how intertwined health and economics are.

## Slide 4: Research Objectives
* **Slide Title:** Project Objectives
* **Content/Bullets:**
  1. Identify significant temporal trends in national suicide rates (2012 to 2023).
  2. Examine associative links with unemployment, inflation, and poverty.
  3. Map geospatial disparities and state-level vulnerability profiles.
  4. Output an interactive, evidence-informed policy simulator.
* **Visual:** 4 numbered boxes or a chevron flowchart.

## Slide 5: The Solution
* **Slide Title:** Why Build a Dashboard?
* **Content/Bullets:**
  * A static PDF report is outdated the moment it is printed.
  * Our live dashboard allows policymakers to filter specific states, manipulate risk sliders, and see real-time shifts in vulnerability scoring.
* **Visual:** [Dashboard Screenshot: Executive Overview Hero KPIs]
* **Speaker Note:** The goal was actionable technology.

## Slide 6: Validated Data Sources
* **Slide Title:** Official Data Pipeline
* **Content/Bullets:**
  * Main Outcomes: DOSM Causes of Death, Royal Malaysia Police (RMP).
  * Economics: OpenDOSM Labour Force (LFS), Household Income (HIES).
  * Timelines: National trends use 12 years (2012 to 2023). State analysis relies on a continuous 4-year panel (2020 to 2023).
* **Visual:** Data architecture diagram (Icons of DOSM / data.gov.my).

## Slide 7: Ethical Governance
* **Slide Title:** Ethical Framework and Limitations
* **Content/Bullets:**
  * **Not a clinical tool:** We map macro-environmental associations, not individual causality.
  * **Missing Data:** Household survey data (income/poverty) is linearly interpolated between collection years to support continuous time-series modelling.
* **Visual:** Bold text block under a "Notice" banner.
* **Speaker Note:** Be completely transparent to build judge trust.

## Slide 8: Analytical Pipeline
* **Slide Title:** Methodology Funnel
* **Content/Bullets:**
  * Descriptive Data ➡️ Non-Parametric Trend Testing.
  * Correlation Analysis (Pearson, Spearman).
  * Unsupervised Learning (PCA composite indexing, K-Means clustering).
  * Supervised Learning (Random Forest regressor for feature importance).
* **Visual:** A top-down funnel infographic.

## Slide 9: Feature Proxies
* **Slide Title:** Structuring the Variables
* **Content/Bullets:**
  * **Economic Pressure:** Unemployment Rate, Poverty Rate, Median Household Income.
  * **System Capacity Proxy:** Total Healthcare Staff and General Hospital Beds per 100k population.
  * Note: Official psychiatric capacity data lacks consistent annual state-level coverage, requiring this broader health system proxy.
* **Visual:** Two pillars (Economics vs Capacity).

## Slide 10: National Macro Trend
* **Slide Title:** Recognizing the Upward Curve
* **Content/Bullets:**
  * A distinct and alarming rise in suicide deaths nationally.
  * A pronounced shock in 2021 (1,142 deaths), co-occurring with stringent pandemic lockdowns and peak unemployment (4.6%).
* **Visual:** [Dashboard Screenshot: National Suicide Trend 2012-2023 Area Chart]
* **Speaker Note:** Point directly at the 2021 spike on the graph.

## Slide 11: Statistical Proof
* **Slide Title:** Mann-Kendall Significance Testing
* **Content/Bullets:**
  * Is this a true trend, or random variance?
  * We ran a rigorous Mann-Kendall test on the 12-year national dataset.
  * Result: A highly statistically significant monotonic upward trend (p < 0.05).
* **Visual:** [Dashboard Screenshot: Mann-Kendall Output metrics]
* **Speaker Note:** Explain why state tests were omitted (N=4 is too small for M-K testing).

## Slide 12: Geography Mapping
* **Slide Title:** Where is the burden?
* **Content/Bullets:**
  * National average rate is 3.2 per 100k (2023).
  * Four states command over half the total burden: Selangor (305), W.P. Kuala Lumpur, Johor, and Pulau Pinang.
  * The burden skews heavily toward highly urbanized, high-density environments.
* **Visual:** [Dashboard Screenshot: Selangor highlighted on Choropleth Map]

## Slide 13: Correlation Heatmap
* **Slide Title:** The Economic Link
* **Content/Bullets:**
  * Pairwise correlation analysis across 64 state-year observations.
  * **Positive Association:** Unemployment correlates positively with higher suicide rates.
  * **Negative Association:** Median Household income holds an inverse relationship with suicide rates.
* **Visual:** [Dashboard Screenshot: Pairwise Correlation Matrix]

## Slide 14: PCA Vulnerability Index
* **Slide Title:** A Unified Vulnerability Score
* **Content/Bullets:**
  * We used Principal Component Analysis (PCA) to collapse isolated economic and health indicators into a single risk dimension.
  * A higher score (out of 100) indicates compounded systemic stress.
* **Visual:** [Dashboard Screenshot: State Rankings Bar Chart and PCA Map]

## Slide 15: K-Means Typology
* **Slide Title:** Grouping States by Typology
* **Content/Bullets:**
  * Used K-Means clustering (K=4) to separate states into actionable typologies based on economic and health traits.
  * Clusters: 1) Critical Overlap Risk. 2) Economic Pressure States. 3) Resource-Constrained Exposure. 4) Lower Relative Vulnerability.
* **Visual:** [Dashboard Screenshot: Strategy Tab Matrix]

## Slide 16: Dashboard Demo (Part 1)
* **Slide Title:** Exploring the Disparities Live
* **Content/Bullets:** No text. Let the dashboard interface take center screen.
* **Visual:** [Embedded Video File: demo_part1.mp4] 
* **Speaker Note:** [Autoplaying video demoing the Overview and Map tabs].

## Slide 17: Dashboard Demo (Part 2)
* **Slide Title:** The Prevention Simulator Live
* **Content/Bullets:** No text.
* **Visual:** [Embedded Video File: demo_part2.mp4]
* **Speaker Note:** [Autoplaying video demoing the Risk Model Simulator interactions].

## Slide 18: Strategic Action
* **Slide Title:** The Priority Intervention Matrix
* **Content/Bullets:**
  * Data must drive actionable impact.
  * States plotted by Suicide Rate vs. Unemployment Rate.
  * Top-Right Quadrant signals states facing elevated levels of both, requiring the most urgent dual-sector response.
* **Visual:** [Dashboard Screenshot: 4-Quadrant Intervention Matrix]

## Slide 19: Translating Data to Action 1
* **Slide Title:** Cluster 1: Critical Overlap Risk
* **Content/Bullets:**
  * States exhibiting severe economic stress alongside high baseline suicide burdens.
  * **Action:** Immediate multi-sector funding. Implement rapid wage subsidies, emergency cost-of-living relief, and surge deployment of mental health professionals.
* **Visual:** [Dashboard Screenshot: Critical Overlap Card]

## Slide 20: Translating Data to Action 2
* **Slide Title:** Cluster 2: Economic Pressure States
* **Content/Bullets:**
  * Elevated unemployment and inflation, currently moderating suicide rates. High leading-indicator risk.
  * **Action:** Expand targeted youth employment programs (SDG 8) to decouple economic stagnation from community well-being outcomes.
* **Visual:** [Dashboard Screenshot: Economic Pressure Card]

## Slide 21: Translating Data to Action 3
* **Slide Title:** Cluster 3: Resource Constrained
* **Content/Bullets:**
  * Rural or sprawling geographic states struggling with severe healthcare access deficits.
  * **Action:** Scale up mobile health clinics (SDG 3) and tele-psychiatry funding to offset the shortage of physical healthcare infrastructure.
* **Visual:** [Dashboard Screenshot: Resource Constrained Card]

## Slide 22: Translating Data to Action 4
* **Slide Title:** Cluster 4: Lower Relative Vulnerability
* **Content/Bullets:**
  * States showing robust economic baselines and lower overall suicide rates.
  * **Action:** Maintain strong existing safety nets. Reallocate surplus federal mental health funding toward the Critical Overlap states.
* **Visual:** [Dashboard Screenshot: Lower Vulnerability Card]

## Slide 23: Scaling National Impact
* **Slide Title:** The Value Proposition
* **Content/Bullets:**
  * Allows the Ministry of Health and Ministry of Human Resources to coordinate dynamically.
  * Shifts planning away from lagging indicators (past deaths) toward leading variables (current economic pressures).
* **Visual:** Custom flowchart: "Lagging Data ➡️ Leading Strategy".

## Slide 24: Conclusion
* **Slide Title:** Conclusion
* **Content/Bullets:**
  * We proved that suicide vulnerability has a distinctly economic profile in Malaysia.
  * Strengthening SDG 8 (Economy) is a direct, evidence-based mechanism for improving SDG 3 (Well-Being).
  * Systemic mapping allows us to triage resources where they are needed most.
* **Visual:** Team Dang Wangi Logo alongside SDG Badges.

## Slide 25: Resources & QA
* **Slide Title:** Live Deployment and References
* **Content/Bullets:**
  * Live URL: malaysia-suicide-dashboard.onrender.com (Scan QR)
  * Data citations: OpenDOSM, dataset methodologies.
  * **Need help?** Befrienders (03-7627 2929) or HEAL Line (15555).
* **Visual:** Large QR Code.
* **Speaker Note:** Thank the judges. Invite questions.

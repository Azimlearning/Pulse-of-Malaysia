# Project Summary Slides Plan (Max 25 Slides)
*Requirement: Maximum 25 slides. Maximum 10 minutes. Includes embedded Video Demo.*
*Mandatory: Official UKM Datathon logos only. No university logos.*

**Theme:** Dark Mode (`#0f172a`), Teal (`#14b8a6`) accents. High contrast, highly visual.

## Block 1: The Context (Slides 1-5) 
**Goal: Hook the judges in the first 2 minutes.**
* **Slide 1: Title Slide.** "Mapping Suicide Vulnerability in Malaysia." Team Dang Wangi. [Official Logos].
* **Slide 2: The Problem Definition.** Suicide is rising, but it is not just an isolated clinical crisis. It intersects heavily with systemic economic pressures.
* **Slide 3: SDG Alignment.** Align explicitly with **SDG 3** (Good Health & Well-being) and **SDG 8** (Decent Work & Economic Growth).
* **Slide 4: Research Objectives.** 1) Track national & state trends. 2) Prove the correlation to economic stress. 3) Map the most vulnerable states to guide policymakers.
* **Slide 5: Why a Dashboard?** Why we chose to build an interactive policy tool rather than a static PDF report.

## Block 2: Methodological Rigour (Slides 6-9)
**Goal: Prove the data is defendable.**
* **Slide 6: Open Data Sources.** DOSM, data.gov.my, and Royal Malaysia Police (RMP). 
* **Slide 7: Ethical Guardrails.** Explicit declaration: This is an *environmental risk-assessment tool* using statistical association, *not* a clinical diagnostic engine.
* **Slide 8: Analytical Pipeline flowchart.** Descriptive Stats ➡️ Trend Testing (Mann-Kendall) ➡️ Correlation (Pearson/Spearman) ➡️ Unsupervised Learning (PCA & K-Means) ➡️ Modeling (Random Forest).
* **Slide 9: Missing Data & Proxies.** Transparently explain HIES interpolation and using Total Healthcare Staff as a proxy for access.

## Block 3: The Findings (Slides 10-15)
**Goal: Deliver the "Aha!" moments.**
* **Slide 10: National Macro Trend.** The 12-year chart. Highlight the 66% spike driven by the 2020-2021 COVID shock. 
* **Slide 11: Statistical Proof.** Cite the Mann-Kendall test confirming a statistically significant national upward trend.
* **Slide 12: Geography Mapping.** The Choropleth map. Where is the highest burden? (Selangor, KL, Johor).
* **Slide 13: The Economic Link.** Correlation matrix. Show how Unemployment and CPI correlate positively, while Median Income correlates negatively.
* **Slide 14: PCA Vulnerability Index.** Explain the weighted composite score (0-100) combining economics and health into one leading indicator.
* **Slide 15: K-Means Typology.** The 4 clusters (Critical Overlap Risk, Economic Pressure States, Resource Constrained, Lower Vulnerability).

## Block 4: The Live Demonstration (Slides 16-17)
**Goal: Show off the UI and interactivity.**
* **Slide 16: Dashboard Demo Video (Part 1).** Embedded Canva Video element. Narrate over a recording of navigating from the Executive Overview ➡️ Geography Explorer ➡️ Trends Lab. Show how fast and clean it is.
* **Slide 17: Dashboard Demo Video (Part 2).** Narrate the **Risk Model & What-If Simulator**. Show the user dragging the unemployment slider down by 2% and the Vulnerability Score responding live.

## Block 5: Actionable Strategy & Conclusion (Slides 18-25)
**Goal: Translate the data into real-world impact.**
* **Slide 18: The Priority Intervention Matrix.** 4-quadrant scatterplot comparing Suicide Rate vs Unemployment. Target the top-right.
* **Slide 19: Strategy for "Critical Overlap" States.** E.g., Immediate multi-agency deployment, wage subsidies.
* **Slide 20: Strategy for "Economic Pressure" States.** E.g., Targeted youth employment programs and cost-of-living relief (SDG 8).
* **Slide 21: Strategy for "Resource Constrained" States.** E.g., Deploying mobile tele-health clinics to rural areas with low healthcare capacity (SDG 3).
* **Slide 22: Scaling National Impact.** How the Ministry of Health and Ministry of Human Resources can use this tool jointly.
* **Slide 23: Deployed & Live.** Share the Render.com URL and a large QR Code for judges to open on their phones.
* **Slide 24: Conclusion.** Wrap up. Systemic problems require systemic, data-driven solutions.
* **Slide 25: References.** Data citations, dependencies, and Crisis Helpline numbers (Befrienders, HEAL Line).

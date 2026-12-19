# Final Video Script (Max 10 Minutes)

*Goal Duration: 9 minutes, 30 seconds.*
*Rules: Do NOT read robotically. Speak conversationally. All members must speak.*

---

## Segment 1: The Context (0:00 - 1:30)
**Speaker 1 (Anchor)**
*(Slide 1 shows)*
"Good afternoon judges. We are Team Dang Wangi, and we present to you our dashboard: Mapping Suicide Vulnerability in Malaysia." 

*(Slide 2 shows)*
"Suicide is frequently treated as an isolated clinical crisis. But the data tells us a different story. In 2023, Malaysia recorded 1,068 suicide deaths, marking an alarming 66 percent increase since 2020. Our hypothesis is straightforward: this rising trend intersects heavily with broader systemic stressors."

*(Slide 3 shows)*
"Specifically, we cannot achieve Sustainable Development Goal 3, which guarantees Good Health, without strengthening the economic foundations mandated by SDG 8."

*(Slide 4 & 5 show in rapid succession)*
"Our objective was to identify these temporal trends and map the exact geographic regions where economic stress triggers high vulnerability. Instead of submitting a static PDF report, we built a fully interactive, open-source dashboard that policymakers can use dynamically to triage their resources."

---

## Segment 2: Data & Methodology (1:30 - 3:00)
**Speaker 2 (Data Scientist)**
*(Slide 6 shows)*
"To ensure absolute validity, our data pipeline pulls strictly from official sources: the Department of Statistics Malaysia, data.gov.my, and the Royal Malaysia Police. Our national trends analyze 12 uninterrupted years of data, while our deeper state-level modeling utilizes a highly detailed 4-year panel from 2020 to 2023."

*(Slide 7 & 8 show)*
"To be fully transparent on our limitations, we linearly interpolated the Household Income surveys between collection years. Ethically, we must state that this dashboard models statistical associations, not definitive clinical causation. Our resulting pipeline moves from non-parametric trend testing, straight through to K-Means clustering and Random Forest regression."

*(Slide 9 & 10 show)*
"Let's look at the actual numbers. The national macro trend shows a distinct upward curve for suicide deaths, peaking brutally at 1,142 deaths in 2021. This directly co-occurred with peak pandemic lockdowns and a spiked national unemployment rate of 4.6 percent."

*(Slide 11 shows)*
"This isn't random variance. We ran a 12-year Mann-Kendall test confirming a statistically significant upward trend, returning a p-value of less than 0.05."

---

## Segment 3: Mapping & Correlation (3:00 - 4:15)
**Speaker 3 (Analyst)**
*(Slide 12 shows)*
"But when we map this data geographically, we see the burden is highly centralized. In 2023, the national rate was 3.2 per 100,000. Yet just four states, led by Selangor with 305 deaths, carry over half of the entire national burden."

*(Slide 13 & 14 show)*
"The correlation matrix explains why. Across 64 state-year observations, we found a moderate-to-strong positive association between unemployment and suicide rates, alongside an inverse relationship with median household income. Because these variables overlap, we used Principal Component Analysis to collapse them into a single, unified Vulnerability Index score out of 100."

*(Slide 15 shows)*
"From that index, we applied a K-Means algorithm to group the Malaysian states into 4 distinct typologies, helping us separate states with high economic pressure from those struggling strictly with rural resource deficits."

---

## Segment 4: The Live Demonstration (4:15 - 6:30)
**Speaker 4 (Developer/Modeller)** *(Or pass back to Speaker 1 if a 3-person team)*
*(Slide 16 shows - Dashboard Video Part 1 plays)*
"Rather than just taking our word for it, let's see the Dang Wangi dashboard in action. The Executive Overview provides decision-makers with instant clarity on national KPIs. Diving into the Geography Explorer, users can swap metrics instantly, visualizing the exact disparity in unemployment or income across all states."

*(Slide 17 shows - Dashboard Video Part 2 plays)*
"But the true competitive advantage of this project is the Risk Simulator, powered by our Random Forest model. If a policymaker in Selangor wants to know how to lower their Vulnerability Score, they don't have to guess. They can slide the Unemployment Target down by 2 percent, and increase the corresponding Healthcare capacity. The interface projects the new tier dynamically, shifting the state from a high vulnerability zone into a safer bracket in real-time."

---

## Segment 5: Strategy & Conclusion (6:30 - 9:30)
**Speaker 1 (Anchor returning)**
*(Slide 18 & 19 show)*
"Data without action is useless. By plotting the states on our Priority Intervention Matrix, we isolate the top-right quadrant: The Critical Overlap Risk. For states trapped here—like Selangor—we recommend immediate, multi-sector intervention through rapid wage subsidies and emergency cost-of-living relief."

*(Slide 20 & 21 show)*
"Conversely, our 'Economic Pressure' states require broad youth-employment initiatives under SDG 8 to decouple economic stagnation from well-being outcomes. Finally, our 'Resource Constrained' states—which suffer from massive deficits in our healthcare capacity index—must be targeted with mobile tele-psychiatry funding."

*(Slide 23 & 24 show)*
"By combining the Ministry of Health data with Ministry of Human Resources data, this dashboard shifts policy planning away from lagging records of past deaths, and toward leading variables of current economic pressure. We have proven that suicide vulnerability has a distinctly economic profile here in Malaysia."

*(Slide 25 shows)*
"The Dang Wangi dashboard is fully deployed, stable, and live. We invite you to scan the QR code to explore the data firsthand. Thank you, and we welcome your questions."

<div align="center">

<img src="docs/readme/logo.png" width="140" alt="Team Dang Wangi owl logo">

# Pulse of Malaysia

**Where economic stress and suicide risk overlap.**<br>
The early prototype behind Team Dang Wangi's UKM Data Challenge 5.0 entry: a map of Malaysia's 16 states and federal territories with a what-if policy simulator.

<p>
  <a href="https://github.com/hafizmnazman/suicide-vulnerability-dashboard"><img src="https://img.shields.io/badge/Main_project-go_to_the_final_repo-2dd4bf?style=for-the-badge&logo=github&logoColor=white" alt="Main project: go to the final repo"></a>
  <img src="https://img.shields.io/badge/UKM_Data_Challenge_5.0-2026-7a0019?style=for-the-badge" alt="UKM Data Challenge 5.0, 2026">
  <img src="https://img.shields.io/badge/Phase_1-joint_24th_of_60_teams-b45309?style=for-the-badge" alt="Phase 1: joint 24th of 60 teams">
</p>

<sub>built with</sub>

<p>
  <img src="https://img.shields.io/badge/Next.js_16-000000?style=flat&logo=nextdotjs&logoColor=white" alt="Next.js 16">
  <img src="https://img.shields.io/badge/React_19-20232a?style=flat&logo=react&logoColor=61dafb" alt="React 19">
  <img src="https://img.shields.io/badge/TypeScript-3178c6?style=flat&logo=typescript&logoColor=white" alt="TypeScript">
  <img src="https://img.shields.io/badge/D3-f9a03c?style=flat&logo=d3&logoColor=white" alt="D3">
  <img src="https://img.shields.io/badge/Python-3776ab?style=flat&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/pandas-150458?style=flat&logo=pandas&logoColor=white" alt="pandas">
</p>

<sub>SDG 3 Good Health and Well-being · SDG 8 Decent Work and Economic Growth · Team Dang Wangi</sub>

</div>

---

> [!IMPORTANT]
> **This repo is finished and no longer developed.** The dashboard the team submitted lives in
> **[hafizmnazman/suicide-vulnerability-dashboard](https://github.com/hafizmnazman/suicide-vulnerability-dashboard)**, including its live version.
> This prototype was never deployed, but you can run it locally.

Suicide is often discussed only as a clinical problem. This project asked whether public data on jobs and prices could help show where support is needed. The prototype, also called Resilience Radar, came first. The team then built and submitted a separate, fuller dashboard in Python and Dash.

<p align="center">
  <img src="docs/readme/proto-whatif.jpg" width="820" alt="The prototype with unemployment raised by 2 points: every state on the map shifts to a higher risk colour">
</p>

## Run it locally

Needs Node.js 20.9 or newer. No API keys.

```bash
git clone https://github.com/Azimlearning/Pulse-of-Malaysia && cd Pulse-of-Malaysia
npm install
npm run dev
```

Open <http://localhost:3000>.

To rebuild the data file, with Python and pandas installed, run `python tools/calculate_risk_score.py`.

## What it does

| | |
|---|---|
| **State map** | Colours each state by a Resilience Index from 0 to 100, built from suicide rate, unemployment and consumer prices. |
| **What-if simulator** | Three sliders, for unemployment, inflation and income support, recolour the map as you move them. |
| **Hotspots and suggestions** | Lists the three states with the lowest scores and a short policy suggestion for each. |
| **Sources panel** | Shows where each input came from. |

## Architecture

<p align="center">
  <img src="docs/readme/architecture.png" width="820" alt="Architecture: Python turns the CSV files into one JSON file, which the Next.js app loads, adjusts with the simulator and draws on the map">
</p>

<details>
<summary>Diagram source (Mermaid)</summary>

```text
flowchart TB
    csv[("data/<br/>OpenDOSM CSV files")]
    typed["2023 suicide counts and population<br/>typed into the script"]
    py["tools/calculate_risk_score.py<br/>builds the Resilience Index"]
    json[("public/data/master.json")]
    subgraph web["Browser · Next.js"]
        side["Sidebar<br/>three sliders"]
        sim["src/lib/simulator.ts<br/>recalculates every state"]
        map["MapView<br/>D3 state map"]
        panel["InsightPanel<br/>hotspots and suggestions"]
    end
    csv --> py
    typed --> py
    py --> json
    json --> sim
    side --> sim
    sim --> map
    sim --> panel
```

</details>

There is no server or database. Python prepares one JSON file ahead of time, and everything else runs in the browser.

## How the final entry did

Team Dang Wangi scored **75 in Phase 1, joint 24th of the 60 teams listed**. The top 20 went on to the final.

The judges called the submitted dashboard "impressive and well-developed" with "detailed analysis". They also asked for clearer data sources and validation, which is fair.

## Honest limits

**This prototype is a design exercise, not a source of statistics.**

- The index and simulator weights were chosen by hand. They were not fitted to data.
- The 2023 state suicide counts were typed in by hand, and the Labuan and Putrajaya figures are estimates. They differ from the figures in the main repo.
- States missing from the unemployment or price data use an average of the other states.
- A slider moves every state by the same amount, so it does not show which state would be hit hardest.

**One correction to the submitted poster and video script.** They describe economic indicators as predicting suicide risk, with every correlation significant. The dashboard panel on the poster shows otherwise for unemployment: r = -0.024, p = 0.85 across 64 state-years, which means no clear link. The rise in national suicide deaths from 2012 to 2023 does hold up on the totals used (Mann-Kendall, p < 0.001).

For real figures, go to [OpenDOSM](https://open.dosm.gov.my) and the Department of Statistics Malaysia.

## Repository layout

```text
src/            the Next.js app
tools/          Python data scripts
data/           input CSV files
public/data/    the map and data file the app loads
architecture/   notes on the data pipeline, simulator and design
docs/           planning, competition and submission documents
docs/readme/    pictures for this README
```

There is no automated test suite.

## Documentation

| Doc | What's in it |
|---|---|
| [Product requirements](docs/Project%20documentation/prd.md) | What the prototype was meant to do |
| [Simulator logic](architecture/simulator-logic.md) | The formula behind the sliders |
| [Data pipeline](architecture/data-pipeline.md) | How the CSV files become one JSON file |
| [Poster](docs/Project%20submission%20document/DangWangi_PosterDC5.pdf) | The submitted A3 poster. See the correction above |

The submitted slide deck is over GitHub's 100 MB file limit, so it is not here.

## Screens

<table>
  <tr>
    <td width="50%"><img src="docs/readme/proto-baseline.jpg" alt="Prototype map of Malaysia at baseline with sliders on the left and hotspots on the right"><br><sub><b>Prototype, baseline.</b> The map before any slider moves.</sub></td>
    <td width="50%"><img src="docs/Project%20Screenshots/01_Executive_Overview.webp" alt="Final dashboard executive overview page"><br><sub><b>Final dashboard, overview.</b> National figures and key findings.</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="docs/Project%20Screenshots/02_Geography_Explorer.webp" alt="Final dashboard geography explorer page"><br><sub><b>Final dashboard, geography.</b> State maps and rankings.</sub></td>
    <td width="50%"><img src="docs/Project%20Screenshots/05_Vulnerability_Index.webp" alt="Final dashboard vulnerability index page"><br><sub><b>Final dashboard, vulnerability index.</b> A combined score for each state.</sub></td>
  </tr>
</table>

## Team: Dang Wangi

<table>
  <tr>
    <td align="center" width="25%"><img src="docs/readme/harry.png" width="140" alt="Harry"><br><b><a href="https://github.com/hafizmnazman">Harry</a></b><br><sub>Data Engineer</sub></td>
    <td align="center" width="25%"><img src="docs/readme/azim.png" width="140" alt="Azim"><br><b><a href="https://github.com/Azimlearning">Azim</a></b><br><sub>Data Scientist</sub></td>
    <td align="center" width="25%"><img src="docs/readme/farah.png" width="140" alt="Farah"><br><b><a href="https://github.com/farahjayy">Farah</a></b><br><sub>Front End Developer</sub></td>
    <td align="center" width="25%"><img src="docs/readme/khaidhir.png" width="140" alt="Khaidhir"><br><b><a href="https://github.com/Aidirrr">Khaidhir</a></b><br><sub>Backend Developer</sub></td>
  </tr>
</table>

## If you need support

In Malaysia, you can call Befrienders Kuala Lumpur at any time on **03-7627 2929**. It is free and confidential.

## Licence

No open-source licence has been chosen, so all rights are reserved by the team.

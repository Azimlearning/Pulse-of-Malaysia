# Pulse of Malaysia (early prototype)

> **This repo is archived work. The main project is here:**
> **[hafizmnazman/suicide-vulnerability-dashboard](https://github.com/hafizmnazman/suicide-vulnerability-dashboard)**
>
> Live dashboard: <https://malaysia-suicide-dashboard.onrender.com> (free hosting, so the first load can take a couple of minutes)

Pulse of Malaysia, also called Resilience Radar, was Team Dang Wangi's first prototype for UKM Data Challenge 5.0. It explored how economic stress and suicide rates overlap across Malaysia's 16 states and federal territories.

The team submitted a separate Python and Dash dashboard, which lives in the main repo above. This repo keeps the prototype and the planning documents.

## What the prototype does

- **State map**: colours each state by a "Resilience Index" built from suicide rate, unemployment and consumer prices.
- **What-if simulator**: sliders for unemployment, inflation and income support update the map.
- **Insight panel**: lists the states most affected by the chosen changes.

## Read the numbers with care

This is a design prototype, not a source of statistics.

- The index and simulator weights were chosen by hand. They were not fitted to data.
- The 2023 state suicide counts were typed in by hand, and the Labuan and Putrajaya figures are estimates. They differ from the figures in the main repo.
- States missing from the unemployment or price data use an average of the other states.
- The results show overlap between indicators. They do not show cause, and they say nothing about any individual.

For real figures, go to [OpenDOSM](https://open.dosm.gov.my) and the Department of Statistics Malaysia.

## Run it

```bash
npm install
npm run dev
```

Then open <http://localhost:3000>.

To rebuild the data file (needs Python and pandas):

```bash
python tools/calculate_risk_score.py
```

## What is in here

| Folder | Contents |
|:--|:--|
| `src/` | The Next.js app |
| `tools/` | Python data scripts |
| `data/` | Input CSV files |
| `public/data/` | The map and data file the app loads |
| `architecture/` | Notes on the data pipeline, simulator and design |
| `docs/` | Planning documents, competition documents, and screenshots and submission files from the final dashboard |

The submitted slide deck is not included because it is larger than GitHub's 100 MB file limit. The competition guideline book and the video link are left out because they contain private details.

Built with Next.js 16, React 19, CSS Modules and D3.

## Goals

- **SDG 3**: Good Health and Well-being
- **SDG 8**: Decent Work and Economic Growth

## If you need support

In Malaysia, you can call Befrienders Kuala Lumpur at any time on **03-7627 2929**. It is free and confidential.

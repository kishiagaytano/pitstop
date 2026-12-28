<div align="center">

# Pit Stop: Health Checks Where Riders Already Stop

A proposal to turn fuel station forecourts into ten-minute health stations
for Metro Manila's delivery and motorcycle-taxi riders: recovery, screening and clean-air protection,
free to the rider. This repository is the proposal website.

[![Website](https://img.shields.io/badge/Website-live-0F5F66?style=flat-square&logo=githubpages&logoColor=white)](https://kishiagaytano.github.io/pitstop/)
![Status: concept](https://img.shields.io/badge/Status-concept_proposal-F5C542?style=flat-square)
![HTML and CSS](https://img.shields.io/badge/Built_with-HTML_%2B_CSS-E34F26?style=flat-square&logo=html5&logoColor=white)
![JavaScript: none](https://img.shields.io/badge/JavaScript-none-16A34A?style=flat-square)
![Hosting](https://img.shields.io/badge/Hosting-GitHub_Pages-475569?style=flat-square&logo=github&logoColor=white)
[![Licence: MIT](https://img.shields.io/badge/Licence-MIT-475569?style=flat-square)](LICENSE)

*Go Healthy with Taiwan 2026 · FEU Institute of Technology · Metro Manila, Philippines*

</div>

---

## Overview

| | |
|---|---|
| **The problem** | Most riders are independent contractors, so no employer looks after their health at work. A risk can stay hidden until it becomes an emergency. |
| **The idea** | Bring a ten-minute health stop to the place riders already visit: the fuel station. |
| **The hook** | Riders come for relief from back pain. The other checks happen during the same visit. |
| **The cost to riders** | Free. Delivery platforms and insurers, who already carry the cost of rider risk, would pay. |
| **The pilot** | A proposed 8,000 riders, three hubs and twelve months. |
| **The technology** | Seven Taiwan Excellence devices, plus software the team would build. |

> **What this repository is:** a website that presents the proposal. The software it describes has not been built, no pilot has run, and no company named on the website has agreed to take part.

Diagram colours:
![Rider](https://img.shields.io/badge/Rider-475569?style=flat-square)
![Station](https://img.shields.io/badge/Station-0F766E?style=flat-square)
![Software](https://img.shields.io/badge/Software-2563EB?style=flat-square)
![Clinical partner](https://img.shields.io/badge/Clinical_partner-BE185D?style=flat-square)
![Funders](https://img.shields.io/badge/Funders-FF9900?style=flat-square)

---

## Demo

Recorded from the [live website](https://kishiagaytano.github.io/pitstop/).

![Pit Stop website: the gap, the ten-minute visit, the software, devices and partners](docs/demo/pitstop-demo.gif)

---

## How it would work

```mermaid
flowchart TB
    R([Rider at the fuel station]) --> ST

    subgraph ST["One visit · ten minutes"]
        direction LR
        A["Relief"] --> B["Screening"]
        B --> C["Protection"]
        C --> D["Record"]
        D --> E["Exposure"]
    end

    ST --> T["Technician app<br/>works offline, syncs later"]
    T --> K["Rider risk level<br/>with the reason shown"]
    T --> X["Exposure map<br/>air quality by route and hour"]
    K --> CL["Clinical partner<br/>keeps records, handles referrals"]
    CL -->|"anonymised summaries only"| F["Platforms and insurers<br/>fund the service"]

    classDef rid fill:#475569,stroke:#1E293B,color:#FFFFFF
    classDef sta fill:#0F766E,stroke:#134E4A,color:#FFFFFF
    classDef sw fill:#2563EB,stroke:#1E40AF,color:#FFFFFF
    classDef cli fill:#BE185D,stroke:#831843,color:#FFFFFF
    classDef fun fill:#FF9900,stroke:#B36B00,color:#111827

    class R rid
    class A,B,C,D,E sta
    class T,K,X sw
    class CL cli
    class F fun
    style ST fill:none,stroke:#0F766E,stroke-width:2px,stroke-dasharray:6 4
```

### The five stops

| Stop | What happens | Proposed device |
|:-:|---|---|
| **1 · Relief** | Five minutes of guided muscle release for the lower back and neck | XBlade Smart Muscle Release Device |
| **2 · Screening** | A blood pressure reading, shown as a clear risk level | Bluetooth blood pressure monitor |
| **3 · Protection** | Powered air filtration that a rider can wear in the heat | Mask Personal Air Purifier, wearable purifier with earphones |
| **4 · Record** | Footage the rider controls, useful after a disputed crash | DrivePro Body 10 |
| **5 · Exposure** | Air readings from the route and the hub | Air Quality Detector II, Air Monitor Pro |

### The software to be built

| Part | Purpose |
|---|---|
| **Technician app** | Runs the ten-minute visit on one tablet, and saves readings when there is no signal |
| **Rider risk level** | Combines blood pressure, hours of exposure, recovery and years of riding into one level, and shows why |
| **Exposure map** | Shows which roads and hours have the worst air |

---

## Who does what

| Partner type | Role |
|---|---|
| **Delivery platform** | Brings in riders in large numbers |
| **Fuel retailer** | Provides the space, so no clinic has to be built |
| **Insurer** | Funds the work of lowering risk |
| **Clinical partner** | Approves the protocol, the thresholds and the referral path |

Companies named on the website are **intended** partners. None has agreed to or endorsed the proposal.

---

## Privacy and safety

| Rule | What it means |
|---|---|
| **Records stay with the clinical partner** | Platforms and insurers would see anonymised summaries only. |
| **Riders control their footage** | The body camera is for the rider's protection. |
| **The reason is shown** | A risk level always comes with its explanation. |
| **Clinical review first** | The software would be reviewed with a clinical partner before any rider data is collected. |
| **No diagnosis** | Pit Stop supports prevention and does not replace medical care. |

---

## Running the website

> **Prerequisites:** a modern browser. There is nothing to install or build.

<details open>
<summary><b>1 · Open it</b></summary>

Visit the [live website](https://kishiagaytano.github.io/pitstop/), or get a copy:

```bash
git clone https://github.com/kishiagaytano/pitstop.git
cd pitstop
```

Then double-click `index.html`.
</details>

<details>
<summary><b>2 · Run it on a local server</b> (optional)</summary>

```bash
python -m http.server 8000
```

Open http://localhost:8000.
</details>

<details>
<summary><b>3 · Publish changes</b></summary>

GitHub Pages serves the site from the root of `main`, so a merged change goes live after a short wait.
</details>

---

## Design notes

| Decision | Reason |
|---|---|
| **Start with back pain** | It gives riders a reason to stop today. A health check alone may not. |
| **Use fuel stations** | Riders already go there, so no new clinic is needed. |
| **Offline first** | A weak signal should never lose a reading. |
| **One page, no JavaScript** | It is simple to host and has little that can break. |
| **Works on phones** | The layout adapts to small screens. |

---

## Limits

| Limit | What it means |
|---|---|
| **Concept stage** | The technician app, risk level and exposure map are designs, not working software. |
| **Estimates only** | Rider numbers and pilot figures are plans, not results. |
| **No confirmed partners** | Devices, companies and institutions are proposed. |
| **Risk level not validated** | It would need clinical review before any real use. |

---

## Project structure

```text
pitstop/
├── index.html      the website: content, styles and illustrations
├── docs/demo/      demo recording
├── LICENSE
└── README.md
```

---

## Troubleshooting

| Symptom | Fix |
|---|---|
| The fonts look different offline | They load from Google Fonts. Without internet, the browser uses its own. |
| A published change isn't showing | Wait a few minutes, then refresh with Ctrl+F5. |

---

<div align="center">

**Built with** HTML · CSS · [Google Fonts](https://fonts.google.com/) · [GitHub Pages](https://pages.github.com/)

MIT licensed, see [LICENSE](LICENSE)

</div>

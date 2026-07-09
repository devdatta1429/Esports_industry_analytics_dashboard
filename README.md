#
#
#
#
#
#
#
#
#



# 🎮 Esports Industry Analytics Dashboard

An interactive **Power BI** dashboard analyzing global esports industry data — prize money, player participation, tournament activity, and genre performance across 666+ games from 1981 to 2025.

![Dashboard Preview](Esports_dashboard.png)

---

## 📌 Problem Statement

The global esports industry has grown into a multi-billion dollar ecosystem spanning dozens of genres, thousands of tournaments, and hundreds of titles — but stakeholders (publishers, tournament organizers, sponsors, and investors) often lack a single consolidated view of how prize money, participation, and tournament activity have evolved over time and across genres.

This project consolidates two raw esports datasets into one interactive Power BI dashboard to help answer:

- Which games and genres generate the highest prize money and attract the most players?
- How has industry earnings and tournament activity evolved by release year?
- What is the split between offline (LAN) and online earnings for top titles?
- Which genres dominate global prize money distribution?
- What trends can inform future investment, sponsorship, and tournament-planning decisions?

---

## 📊 Dashboard Overview

**Live KPIs:** `$1.89bn` Total Earnings · `67K` Total Tournaments · `166K` Total Players · `666` Total Games

The dashboard includes two interactive slicers (**Genre**, **ReleaseDate**) and five core visuals:

| # | Visualization | Type | Insight |
|---|---|---|---|
| 1 | Top Games by Earnings, Players | Table | Ranks games by prize money, players, and tournaments |
| 2 | Total Games & Total Earnings by ReleaseDate | Dual-line chart | Compares release volume vs. prize money over time |
| 3 | Prize Money Distribution by Genre | Donut chart | Share of total earnings per genre |
| 4 | Total Games by ReleaseDate | Column chart | Industry growth in new title releases per year |
| 5 | Offline vs Online Earnings by Game | 100% stacked bar | LAN vs. online prize money split for top titles |

---

## 🗂️ Dataset

### `GeneralEsportData.csv`
669 rows × 8 columns — lifetime totals per game.

| Column | Description |
|---|---|
| `Game` | Name of the esports title |
| `ReleaseDate` | Year the game was released |
| `Genre` | Game category (MOBA, FPS, Strategy, Sports, Battle Royale, etc.) |
| `TotalEarnings` | Cumulative prize money earned (USD) |
| `OfflineEarnings` | Portion of earnings won at offline/LAN events (USD) |
| `PercentOffline` | Share of total earnings from offline events |
| `TotalPlayers` | Number of distinct players who competed |
| `TotalTournaments` | Number of recorded tournaments |

### `HistoricalEsportData.csv`
10,239 rows × 5 columns — time-series granularity per event date.

| Column | Description |
|---|---|
| `Date` | Date of the tournament/earnings event (DD-MM-YYYY) |
| `Game` | Name of the esports title |
| `Earnings` | Prize money awarded on that date (USD) |
| `Players` | Number of players participating |
| `Tournaments` | Number of tournaments held on that date |

---

## 💡 Key Insights

- **Concentrated earnings:** MOBA, FPS, and Battle Royale genres account for over **80%** of all industry prize money (~$1.52B of $1.89B).
- **Dota 2** alone contributes ~19% of total global earnings ($360M+) despite a relatively small player base — reflecting extremely high-stakes tournaments.
- **CS:GO** has the broadest grassroots base: highest player count (16,518) and tournament count (7,033) of any title.
- Game releases accelerated sharply after 2010, peaking around 2018–2020, then plateaued — signaling market maturity.
- Earnings spikes don't track release volume — a handful of legacy franchises drive most prize money.
- Legacy titles (Dota 2, StarCraft II) earn ~87% offline, while newer titles like Fortnite lean more online (~29%), reflecting a generational shift in tournament formats.

---

## 🛠️ Tech Stack

- **Power BI Desktop** — data modeling, DAX measures, and dashboard visuals
- **CSV** — raw source data (General & Historical Esports Data)
- **Power Query** — data cleaning and transformation

---

## 📁 Repository Structure

```
├── GeneralEsportData.csv        # Game-level lifetime totals
├── HistoricalEsportData.csv     # Event-level time-series data
├── Esports_dashboard.pbix       # Power BI dashboard file
├── Esports_dashboard.png        # Dashboard screenshot
├── Esports_Executive_Summary.docx  # Executive summary report
└── README.md
```

---

## 🚀 How to Use

1. Clone this repository.
2. Open `Esports_dashboard.pbix` in **Power BI Desktop**.
3. Use the **Genre** and **ReleaseDate** slicers to filter the dashboard interactively.
4. Refer to `Esports_Executive_Summary.docx` for the full written analysis, dataset documentation, and recommendations.

---

## 📈 Recommendations

- Prioritize sponsorship/investment in MOBA, FPS, and Battle Royale titles for maximum ROI.
- Invest in high-participation titles (e.g., CS:GO) for grassroots/community growth goals.
- Balance offline flagship events with online formats to capture digitally-native titles.
- Extend the dataset with sponsor names, regional breakdowns, and viewership data for deeper future analysis.

---

## 👤 Author

Devdatta — Cloud Data Engineering & AI/GenAI enthusiast, PG Diploma in Big Data Analytics (CDAC Mumbai).

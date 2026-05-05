# PRISM
PRISM is a market intelligence dashboard and analytical framework built to support GAIL (India) Limited in assessing its competitive position in the Indian and global polymer markets — specifically Polyethylene (PE) and Polypropylene (PP).
# PRISM — Polymer Research & Intelligence for Strategic Market-planning

> **Tools:** Power BI · SQL · Microsoft Excel  
> **Domain:** Energy & Petrochemicals | Market Intelligence | Strategic Planning

---

## Overview

PRISM is a market intelligence dashboard and analytical framework built to support **GAIL (India) Limited** in assessing its competitive position in the Indian and global polymer markets — specifically Polyethylene (PE) and Polypropylene (PP).

The project delivers an **8-year retrospective analysis (FY2017–FY2024)** alongside a **forward-looking 2025 demand outlook**, helping stakeholders make data-driven strategic decisions.

---

## Key Features

- 📊 **8-Year Demand Analysis** — Tracked PE & PP demand trends across FY2017–FY2024 using SQL and Excel, identifying long-term growth trajectories and market inflection points
- 🌍 **Global vs. Indian Market Contrast** — Benchmarked Indian polymer consumption against global patterns to surface structural differences and opportunities
- 🏭 **Competitive Benchmarking** — Evaluated 5+ major competitors to map GAIL's relative market position and strategic standing
- 📈 **2025 Demand Outlook** — Forward projection model supporting GAIL's capacity planning and go-to-market strategy
- 🖥️ **Interactive Power BI Dashboard** — End-to-end visual reporting layer for executive consumption and drill-down analysis

---

## Project Structure

```
PRISM/
│
├── Gail_Dash.pbix          # Power BI dashboard (main deliverable)
├── README.md               # Project documentation
│
├── data/                   # Source data (SQL exports, Excel workbooks)
│   ├── raw/                # Raw demand datasets (FY2017–FY2024)
│   └── processed/          # Cleaned and transformed data
│
├── sql/                    # SQL queries used for data extraction & transformation
│   ├── pe_demand.sql
│   └── pp_demand.sql
│
└── excel/                  # Excel models and working files
    ├── demand_model.xlsx
    └── competitor_benchmarking.xlsx
```

---

## Dashboard Highlights
<img width="1375" height="770" alt="image" src="https://github.com/user-attachments/assets/7b833cb5-4661-40db-adac-54236d486f5c" />


| Module | Description |
|---|---|
| **Market Overview** | Global & India PE/PP demand (FY2017–FY2024) |
| **Trend Analysis** | YoY growth, CAGR, and inflection point markers |
| **Competitive Landscape** | 5+ competitor comparison across capacity & market share |
| **2025 Outlook** | Projected demand scenarios for India PE & PP |
| **GAIL Position** | Strategic assessment of GAIL's market standing |

---

## How to Use

1. **Clone the repo**
   ```bash
   git clone https://github.com/<your-username>/PRISM.git
   cd PRISM
   ```

2. **Open the Dashboard**  
   Open `Gail_Dash.pbix` in **Power BI Desktop** (free download from Microsoft)

3. **Refresh Data** *(if source files are connected)*  
   Go to `Home → Refresh` in Power BI Desktop

---

## Tech Stack

| Tool | Usage |
|---|---|
| **Power BI** | Dashboard design, data modelling, DAX measures |
| **SQL** | Data extraction, aggregation, and transformation |
| **Microsoft Excel** | Demand modelling, competitor benchmarking, calculations |

---

## Key Insights (Summary)

- Indian PE & PP demand has grown at a CAGR significantly above global averages, driven by packaging and infrastructure sectors

  <img width="1373" height="775" alt="image" src="https://github.com/user-attachments/assets/e9fb6bf8-8eac-44dc-8baa-e35e795a387b" />

- Clear inflection points observed post-FY2020, aligned with policy shifts and post-COVID manufacturing recovery
- GAIL faces intensifying competition from new capacity additions by domestic and international players

  <img width="1375" height="771" alt="image" src="https://github.com/user-attachments/assets/7aacb3c0-8b35-4e4a-a8e7-35acf13b4fa8" />

- 2025 outlook indicates continued demand growth with supply-side risks that present both challenges and opportunities for GAIL

---

## Author

Built as part of a strategic market research initiative focused on India's polymer sector.

---

*For queries or collaboration, feel free to open an issue or reach out via LinkedIn.*

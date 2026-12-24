# East Asia Politics Open Data (Japan & South Korea)

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](LICENSE)
[![Live Explorer](https://img.shields.io/badge/Live%20Explorer-eastasiainsights.com-1e3a8a)](https://eastasiainsights.com/)
[![Data Format](https://img.shields.io/badge/Format-UTF--8%20CSV-16a34a)](data/)

Clean, normalized sample datasets of **Japan's National Diet (House of Representatives & House of Councillors)**, **South Korea's 22nd National Assembly**, **Japan Cabinet approval ratings**, and **South Korea post-democratization presidential approval benchmarks (1988–2026)** — curated and maintained by [**East Asia Insights**](https://eastasiainsights.com/).

> **Looking for the full interactive archive (5,400+ pages, free to browse)?**
> Explore all 1,013 sitting lawmakers, 81 parliamentary committees, 149 historical cabinets, and 18 live polling agencies in English, Japanese, Korean, and Chinese at **[eastasiainsights.com](https://eastasiainsights.com/)**.

---

## Included Sample Files (`data/`)

| File | Rows | Description | Live Interactive Page |
| :--- | :---: | :--- | :--- |
| [`japan_diet_members_sample_20.csv`](data/japan_diet_members_sample_20.csv) | 20 | Sample of sitting Shugiin (10) & Sangiin (10) lawmakers with normalized `terms_count`, ISO `birth_date`, party, district, and verified website/X links | [Japan Shugiin](https://eastasiainsights.com/archive/en/member/shugiin/) · [Japan Sangiin](https://eastasiainsights.com/archive/en/member/sangiin/) |
| [`korea_assembly_members_sample_20.csv`](data/korea_assembly_members_sample_20.csv) | 20 | Sample of South Korea's 22nd National Assembly lawmakers with English + Korean names, party, district, gender, birth date, and normalized seniority | [Korea National Assembly](https://eastasiainsights.com/archive/en/member/korea/) |
| [`korea_presidents_gallup_benchmarks.csv`](data/korea_presidents_gallup_benchmarks.csv) | 9 | Post-democratization South Korean Presidents (Roh Tae-woo to Lee Jae-myung): first-quarter, peak, low, and exit/latest Gallup Korea approval benchmarks | [Korea Presidential Approval](https://eastasiainsights.com/archive/en/approval/korea/) |
| [`japan_cabinet_approval_sample_20.csv`](data/japan_cabinet_approval_sample_20.csv) | 20 | Latest 20 Japan Cabinet approval/disapproval polls across major agencies (NHK, Kyodo, Yomiuri, Asahi, JNN, Nikkei, etc.) | [Japan Cabinet Approval](https://eastasiainsights.com/archive/en/approval/japan/) |

---

## Key Highlights: South Korean Presidents' Gallup Korea Benchmarks (1988–2026)

| Gen | President | Ideology | Term | Peak Approval | Low Approval | Exit / Latest | Interactive Profile |
| :---: | :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| 13th | Roh Tae-woo (노태우) | Conservative | 1988–1993 | 57.0% (Y1Q2) | 12.0% (Y4Q1) | 12.0% (Y5Q4) | [View Chart](https://eastasiainsights.com/archive/en/figures/korea/roh-tae-woo/) |
| 14th | Kim Young-sam (김영삼) | Conservative | 1993–1998 | **83.0% (Y1Q2)** | **6.0% (Y5Q4)** | 6.0% (Y5Q4) | [View Chart](https://eastasiainsights.com/archive/en/figures/korea/kim-young-sam/) |
| 15th | Kim Dae-jung (김대중) | Liberal | 1998–2003 | 71.0% (Y1Q1) | 24.0% (Y5Q4) | 24.0% (Y5Q4) | [View Chart](https://eastasiainsights.com/archive/en/figures/korea/kim-dae-jung/) |
| 16th | Roh Moo-hyun (노무현) | Liberal | 2003–2008 | 60.0% (Y1Q1) | 12.0% (Y4Q4) | 27.0% (Y5Q4) | [View Chart](https://eastasiainsights.com/archive/en/figures/korea/roh-moo-hyun/) |
| 17th | Lee Myung-bak (이명박) | Conservative | 2008–2013 | 52.0% (Y1Q1) | 21.0% (Y1Q2) | 23.0% (Y5Q4) | [View Chart](https://eastasiainsights.com/archive/en/figures/korea/lee-myung-bak/) |
| 18th | Park Geun-hye (박근혜) | Conservative | 2013–2017 | 58.2% (Y1Q2) | 12.5% (Y4Q3) | 12.5% (Y4Q3) | [View Chart](https://eastasiainsights.com/archive/en/figures/korea/park-geun-hye/) |
| 19th | Moon Jae-in (문재인) | Liberal | 2017–2022 | 79.9% (Y1Q1) | 33.7% (Y4Q4) | **43.6% (Y5Q4)** | [View Chart](https://eastasiainsights.com/archive/en/figures/korea/moon-jae-in/) |
| 20th | Yoon Suk Yeol (윤석열) | Conservative | 2022–2025 | 41.8% (Y1Q1) | 16.2% (Y3Q3) | 16.2% (Y3Q3) | [View Chart](https://eastasiainsights.com/archive/en/figures/korea/yoon-suk-yeol/) |
| 21st | Lee Jae-myung (이재명) | Liberal | 2025– | 65.4% (Y1Q4) | 33.0% (Y2Q3) | 33.0% (Y2Q3) | [View Chart](https://eastasiainsights.com/archive/en/figures/korea/lee-jae-myung/) |

---

## Quickstart (Python / pandas)

```python
import pandas as pd

jp = pd.read_csv("data/japan_diet_members_sample_20.csv")
kr = pd.read_csv("data/korea_assembly_members_sample_20.csv")
pres = pd.read_csv("data/korea_presidents_gallup_benchmarks.csv")

print("Japan sample average terms:", jp["terms_count"].mean())
print("Korea sample gender breakdown:\n", kr["gender"].value_counts())
print(pres[["president_en", "peak_approve_pct", "latest_or_exit_approve_pct"]])
```

---

## Explore More Interactive Political Archives (Free)

- [Japan LDP Factions & Post-1955 Genealogy Diagram](https://eastasiainsights.com/archive/en/factions/japan/)
- [Japan Post-War Historical Cabinets (1947–2026)](https://eastasiainsights.com/archive/en/cabinet/history/japan/)
- [South Korea Historical Cabinets Archive (1963–2026)](https://eastasiainsights.com/archive/en/cabinet/history/korea/)
- [Japan & South Korea Parliamentary Committees Roster](https://eastasiainsights.com/archive/en/committees/japan/)
- [Japan vs. South Korea Lawmaker Salary & Asset Disclosures](https://eastasiainsights.com/archive/en/salary/)

---

## Need the Complete Full-Size Datasets?

This repository provides clean open sample slices for quick prototyping and academic reference. If you need the **complete, continuously auto-updated 7-in-1 Excel workbook (.xlsx) & UTF-8 CSVs** — covering all **1,013 sitting lawmakers** (with verified official websites, X, and YouTube links), **all 18 Japan & Korea pollsters**, **full 20-quarter Gallup Korea series for 9 presidents**, **149 historical cabinets**, and **2x high-resolution PNG charts** — you can access the full dataset hub here:

👉 **[East Asia Insights Pro Data Hub](https://eastasiainsights.com/archive/en/pro/)**

---

## License & Citation

This open sample dataset is released under **CC BY 4.0** ([LICENSE](LICENSE)).
When citing in papers, journalism, blogs, or Kaggle notebooks, please attribute:

> **Source:** East Asia Insights — Japan & South Korea Parliamentary Archive (https://eastasiainsights.com/)

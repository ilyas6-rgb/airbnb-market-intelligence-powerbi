# airbnb-market-intelligence-powerbi
An end-to-end Airbnb Market Intelligence analysis across 279,712 listings and 1.05M reviews in 10 global cities using MySQL and Power BI.

# Airbnb 10-City Market Intelligence, Pricing & Guest Experience Analytics

An end-to-end Business Intelligence and SQL data engineering project analyzing **279,712 Airbnb listings** and **1,048,575 historical guest reviews** across **10 global cities**, built under a strict **No-Excel Policy** for the **AnalystLab Africa Internship (Week 1, Track A)**.



## Project Links & Full Deliverables

All downloadable project files, including the interactive Power BI report (`.pbix`), exported dashboard PDF, complete MySQL script (`.sql`), Data Quality Assessment, KPI Definition Sheet, and data dictionaries, are hosted in the project folder below:

* **Full Deliverables & Files (Google Drive):** [https://drive.google.com/drive/folders/139pxXJw2AASPA6WxJ2mJJLCX0VbF8leq]
* **Part 1 — The Technical Workflow behind this Airbnb project (Substack):** [https://ilyasbalogun.substack.com/p/the-technical-workflow-behind-this?utm_source=share&utm_medium=android&r=6lp9v6]
* **Part 2 — The Insights from ~280,000 Airbnb listings across 10 cities (Substack):** [https://ilyasbalogun.substack.com/p/the-insights-from-280000-airbnb-listings?utm_source=share&utm_medium=android&r=6lp9v6]
* **Project Summary (LinkedIn):** [https://lnkd.in/p/dBKN-J6t]



## Business Problem & Objectives

Short-term rental marketplaces span diverse cities with different housing mixes, host habits, and local currencies. Without structured data auditing and currency standardization, comparing supply concentration, nightly advertised pricing, and host responsiveness across international markets leads to distorted conclusions.

This project answers 10 core business questions across **Paris, New York, Sydney, Rome, Rio de Janeiro, Istanbul, Mexico City, Bangkok, Cape Town, and Hong Kong**:
1. **Market Supply & Footprint:** How are listings distributed across cities, neighborhoods, room types, and property types?
2. **Pricing & Capacity Dynamics:** What property features drive upper-tier nightly rates once local currencies are standardized?
3. **Host Operational Benchmarks:** How do host response rates, booking acceptance rates, and communication scores compare across cities?
4. **Guest Ratings & Review Volume:** How do listing scores distribute globally, and how has historical review activity evolved over time?



## Technical Workflow

Because the historical review dataset exceeds the `1,048,576`-row spreadsheet ceiling, the workflow was built end-to-end with scalable database and BI tools:

* **PowerShell:** Pre-import file profiling (`UTF-8` encoding with BOM, comma delimiters, `CRLF` line endings, and exact raw line counts).
* **MySQL:** Text staging (`listings` & `reviews`), primary/foreign key integrity checks, missing-value auditing, date/numeric type casting, February 2021 EUR currency standardization, and SQL-to-BI validation queries.
* **Power Query:** Categorical banding (`bedrooms_group` and `review_score_rating_group`) for clean visual grouping.
* **DAX & Power BI Desktop:** Star-schema modeling (`listings_clean` `1 -> *` `reviews_clean`), organized measure folders, and a 4-page interactive dashboard.



## Data Auditing & Engineering

* **Uncovering the Paris Review Extract Boundary:** Raw line profiling confirmed `Share Reviews.csv` contained `1,048,576` lines (1 header + `1,048,575` records), matching the spreadsheet export ceiling. Joining `reviews` to `listings` confirmed **0 orphan records**, while revealing that **100% of detailed historical review rows belong to Paris**. Historical review-volume visuals are scoped to Paris, while `review_scores_rating` in `listings_clean` measures guest satisfaction across all 10 cities.
* **Resolving Geographic Gaps:** Auditing location fields showed `district` is `86.77%` null and populated exclusively for New York boroughs, so cross-city geographic comparisons were standardized around `neighbourhood`.
* **Preserving `NULL`s Over Zero-Imputation:** The `113` listings (`0.04%`) with zero or blank nightly prices were retained in supply counts while converted to `NULL` so they would not affect average nightly rates. Unrated listings (`32.68%`) were similarly preserved as `NULL`.
* **Multi-Currency Standardization (`price_EUR`):** All 9 local currencies were standardized to Euros using documented **February 2021 Google Finance exchange rates** inside `listings_clean`, while keeping native local currencies intact for single-city analysis.

Dashboard Page 1
<img width="4428" height="2538" alt="PDFReader_Convert_20261212_133906_1" src="https://github.com/user-attachments/assets/023fd440-b00d-4fc0-90a7-515ee0bc8d80" />

Dashboard Page 2
<img width="4428" height="2538" alt="PDFReader_Convert_20261212_133906_2" src="https://github.com/user-attachments/assets/8676aeb6-b88f-4a37-9ec2-7b7f38cf3948" />

Dashboard Page 3
<img width="4428" height="2538" alt="PDFReader_Convert_20261212_133906_3" src="https://github.com/user-attachments/assets/fc8e2f5a-8d68-45b4-b7aa-8ce4e290e3c5" />

Dashboard Page 4
<img width="4428" height="2538" alt="PDFReader_Convert_20261212_133906_3" src="https://github.com/user-attachments/assets/62b07dc8-1879-4db9-95ba-a5c187537929" />



## Key Findings & Recommendations

### Insights
* **Supply Concentration:** Paris leads all 10 markets with **64,690 listings (~23.1% of the 279,712 total)**, whereas **Bangkok (19,361)**, **Cape Town (19,086)**, and **Hong Kong (7,087)** represent the smallest footprints. **Entire homes/apartments account for ~65%** of total inventory (`182,005` listings, led by `138,989` entire apartments).
* **Pricing & Capacity Drivers:** Standardized advertised nightly inventory totals **~€28.98M** across valid listings (led by Paris at **€7.32M**). Upper-tier nightly rates are driven by spacious entire-home properties—averaging **€734/night** for upper-tier entire villas (~9 guests, 4 bedrooms) versus **€218/night** for upper-tier entire apartments (~5 guests, 2 bedrooms).
* **Host Engagement Benchmarks:** **Cape Town (90.8%)** leads in host response rate, **Bangkok (90.5%)** leads in booking acceptance rate, and **Mexico City (~89% on both)** sets the most balanced benchmark, while **Rio de Janeiro** trails across both indicators (**83.0% response**, **75.7% acceptance**).
* **Ratings vs. Review Volume:** Global guest ratings average **93.41 / 100** (led by Mexico City at **94.84**), with **57,458 listings** holding a perfect **100/100** score. In Paris, annual review volume climbed from 2009 to peak at **26,000+ reviews/year in 2018–2019** before reducing sharply in **2020**.

### Strategic Recommendations
1. **Expand Multi-Bedroom Supply in High-Engagement Markets:** Target host acquisition for 2-to-4 bedroom entire homes in **Cape Town, Bangkok, and Mexico City**, pairing proven host responsiveness with under penetrated supply.
2. **Reduce Host Friction in Rio de Janeiro:** Deploy automated inquiry reminders, calendar-sync nudges, and Instant Book coaching for Rio hosts below 80% responsiveness to lift conversion toward fellow-city benchmarks.
3. **Pair Quality Badges with Review Volume:** Combine top rating tiers (`91–100`) with sustained review counts in search ranking to distinguish high-turnover, guest-validated stays from newly listed properties.

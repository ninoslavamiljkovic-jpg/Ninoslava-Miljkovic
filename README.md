# Ninoslava-Miljkovic
My professional profile and data analytics projects
## About

Hi, I'm `Ninoslava Miljkovic`. I have worked on a real estate data project focused on consolidating records from multiple sources, standardizing fields and formats, checking data quality, and structuring datasets for analytical reporting.

I am currently building my skills in Business Intelligence and data analytics—working with Power BI, data modeling, Power Query, and DAX to turn messy, fragmented data into clear metrics, reliable reports, and practical takeaways for decision-making.

## Kratko na srpskom

Zdravo, ja sam `Ninoslava Miljković`. Radila sam na projektu obrade i objedinjavanja podataka o nepokretnostima, sa fokusom na standardizaciju, kontrolu kvaliteta i pripremu podataka za izveštavanje. Trenutno se usavršavam u oblasti poslovne inteligencije i Power BI-ja kako bih neuređene podatke pretvarala u jasne izveštaje i korisne pokazatelje za odlučivanje.

---

# Real Estate & Data Quality Analytics — Power BI Demo Project

> **Data Disclaimer:** This is a demonstration project built on **100% synthetic (mock) data**. The business scenario is inspired by hands-on experience consolidating and validating real estate records, and no real individuals, addresses, parcels, cases, or confidential/internal documents are included in this repository.

## 1. Business Problem
Organizations managing real estate records often deal with fragmented spreadsheets, inconsistent naming and formats, missing values, duplicates, and conflicting statuses or deadlines. Without a unified data model and clear data quality metrics, stakeholders struggle to answer:
* How many parcels and buildings exist by municipality and property type?
* What share of records is complete and reliable for reporting?
* Where do discrepancies or unverified records concentrate?
* How are cases distributed (resolved, in progress, overdue), and what is the average resolution time?

## 2. Data Sources & Data Model
This demo model uses synthetic tables representing core real estate and case-tracking entities:
* **Parcels** — `Parcel ID`, cadastral municipality, area, intended use;
* **Buildings / Structures** — `Building ID`, `Parcel ID`, property type, area, year built;
* **Rights** — `Building ID`, right holder, right type, ownership/right share;
* **Cases** — case number, intake date, status, resolution date;
* **Calendar** — date, year, month, quarter.

### Modeling Focus
* Defining core entities, keys, and relationships across parcels, buildings, rights, and cases;
* Separating current state from time-based trends via a dedicated calendar table;
* Tracking completeness, duplicates, and data discrepancies systematically.

## 3. Data Preparation & Cleaning (Power Query)
Data preparation focuses on:
* Consolidating records from multiple source tables;
* Standardizing labels, codes, dates, and data formats;
* Detecting and resolving duplicate records;
* Checking completeness and flagging inconsistent or missing fields.

## 4. Key DAX Measures & KPIs
* **Parcel & Building Counts** (total and broken down by municipality, type, or use);
* **Total Area** across categories and locations;
* **% Complete Records** — share of records passing key completeness checks;
* **Discrepant / Unverified Records** — highlighting data quality gaps by area;
* **Case Status Breakdown** — resolved, in progress, and overdue cases;
* **Average Case Resolution Time** and monthly trends.

## 5. Key Takeaways for Decision-Makers
* Pinpoints municipalities or record groups with the highest share of incomplete or conflicting data;
* Surfaces case bottlenecks and deadline breaches over time;
* Helps prioritize data remediation and operational follow-up where impact is highest.

## 6. Limitations & Production Considerations
* Because this project uses synthetic data, it demonstrates analytical modeling and data quality thinking rather than a live production system;
* A production deployment would require governed data pipelines, automated validation rules, clear reconciliation workflows, and strict access/data-security controls.

## 7. Repository Structure
* `/data` — synthetic sample datasets or templates;
* `/report` — Power BI report file (`.pbix`) and/or project files;
* `/screenshots` — report page screenshots;
* `README.md` — project documentation.

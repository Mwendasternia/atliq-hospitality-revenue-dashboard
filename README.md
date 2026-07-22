# Hotel Occupancy & Revenue Dashboard (Power BI)

A Power BI dashboard analyzing hotel booking, occupancy, and revenue performance across properties, cities, and room categories.

> **Note:** Built as part of the Codebasics "AtliQ Grands" Hospitality Domain resume-project challenge — a guided, real-world-style case study with a provided dataset and stakeholder brief. The dashboard, data model, and DAX measures are my own build against that brief.

## Overview

- **Star-schema data model**: a central `fact_bookings` table joined to `dim_hotels`, `dim_date`, and `dim_rooms` dimension tables, plus a dedicated `key_measures` table for DAX
- **Core hospitality KPIs**, built as DAX measures:
  - Revenue, RevPAR (Revenue per Available Room), ADR (Average Daily Rate)
  - Occupancy %, Realisation %, Cancellation %
  - DSRN / DBRN / DURN (Daily Sellable / Booked / Utilized Room Nights)
  - Average Rating
- **Interactive elements**: filters/slicers by city, room class, booking platform, and week number, plus hover tooltips with additional context on revenue, cancellations, and more (6 custom tooltip pages)

## Tech stack

Power BI · Power Query · DAX · star-schema data modeling

## How to open

Requires [Power BI Desktop](https://www.microsoft.com/en-us/power-platform/products/power-bi/downloads) (free) — open `Occupancy_Revenue_Dashboard.pbix` directly.

---
Part of [Gakenia Felister Mwenda](https://github.com/Mwendasternia)'s data analytics portfolio.

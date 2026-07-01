

## NYC Restaurant Inspection Analysis ##

## Overview

Every restaurant in New York City gets a letter grade posted in their window — A, B, or C — based on inspections conducted by the NYC Department of Health and Mental Hygiene. Most people walk past those signs every day without thinking twice about what goes into earning them. This project digs into 289,000+ real inspection records to find out which boroughs, cuisines, and restaurants are really performing and which ones should make you think twice before ordering.


## Why This Project

New York City has one of the most diverse and competitive restaurant scenes in the world. With over 27,000 active restaurants across five boroughs, food safety is a massive public health issue. This dataset is publicly available and updated daily by the NYC Department of Health — making it a perfect candidate for real world data analysis. The messiness of the data, the geographic story, and the surprising findings made this one of the most interesting projects I've worked on.


## Tools Used


Microsoft Excel — data cleaning and preprocessing
PostgreSQL — database setup and analytical SQL queries
Power BI — interactive two page dashboard with drill through functionality



## The Dataset

The data comes from the NYC Open Data portal and is maintained by the NYC Department of Health and Mental Hygiene (DOHMH). It covers restaurant inspections across all five boroughs from 2019 through 2025.


Raw dataset: 296,271 rows and 27 columns
After cleaning: 289,380 rows and 17 columns
Unique restaurants: 27,300
> Source:  NYC Open Data — DOHMH New York City Restaurant Inspection Results (data.cityofnewyork.us)




## Data Cleaning

Columns removed: 10 columns were dropped including weight, phone, record date, community board, council district, census tract, BIN, BBL, NTA, and location — none of these added analytical value

Rows removed:

367 rows where borough was coded as 0 — invalid location data
Rows with blank restaurant names, zip codes, cuisine descriptions, and inspection types
Rows with placeholder inspection dates of 01/01/1900 — these represent restaurants not yet inspected
Dataset filtered to 2019 onwards for relevance

Left intentionally blank: Grade, score, violation code, violation description, latitude and longitude — blanks in these columns are meaningful. Not every inspection results in a grade or a violation, and that tells its own story.

## SQL Analysis

Eight analytical queries were written in PostgreSQL covering different angles of the data:


Overall grade distribution — citywide A, B, C breakdown
Grade distribution by borough — which borough has the best restaurants
Grade distribution by cuisine — which food types pass inspections most
Most common violations — what restaurants get cited for most often
Inspection score trends over time — are NYC restaurants getting better or worse
Critical violation rate by borough — which borough has the most dangerous violations
Restaurant closures by borough — which areas see the most forced shutdowns
Top repeat offenders — the worst restaurants in the city by closure history


See nyc_restaurant_inspections.sql for the full code.


## Key Findings

Overall Performance
About 75.59% of NYC restaurants hold a Grade A — which sounds impressive until you look at what's happening beneath the surface. The remaining 24% represent thousands of restaurants with active food safety concerns across the city.

Borough Story — It's More Complicated Than It Looks
Staten Island led all boroughs in Grade A rate at 79.13% while Queens came in last at 71.34%. But when you add critical violation rates into the picture things get interesting — Staten Island also had the highest critical violation rate at 56.54%. This suggests Staten Island restaurants get cited for more serious violations during inspections but are better at fixing them before re-inspection. Manhattan showed the most consistent performance — second highest Grade A rate and the lowest critical violation rate across all five boroughs.

When looking at critical violation rates alone, Queens and Manhattan were nearly identical at 54.52% and 53.37% respectively — a difference of just 1.15 percentage points. This is a good reminder that one metric alone never tells the full story.

## The Pizza Surprise
Pizza ranked 27th out of all cuisine types by Grade A rate — surprising for one of NYC's most iconic foods. Donut shops led the rankings at 95.81%, likely reflecting the standardized operations of chain establishments like Dunkin. Cuisines with more complex cooking methods and higher volume operations tend to struggle more with consistent food safety standards.

## COVID's Unexpected Impact on Food Safety
2022 was actually the best year for NYC restaurant inspection scores — average score of 20.81, the lowest in the dataset (remember lower is better). Restaurants coming out of COVID were under intense scrutiny and fighting to stay open, which drove standards up significantly. Since then scores have worsened every year, reaching 26.47 in 2025 — suggesting post-pandemic vigilance is fading.

## The Most Common Violations
10 out of the top 15 most cited violations were flagged as 100% critical — meaning the majority of common violations in NYC restaurants represent genuine health risks, not just paperwork issues. The top violation — non-food contact surfaces made of unacceptable material — appeared 39,629 times but carried no critical designation. The most dangerous violations included improper food temperature control, evidence of mice, and unsanitized food contact surfaces — all cited thousands of times and all 100% critical every time.

## The Worst Offenders
MEEM SPICY GROCERY AND DELI on East 28th Street in Manhattan was closed 40 times across 89 inspections — nearly every other visit resulted in a forced closure. Its average inspection score was 73.74, nearly three times the citywide average. Most troubling is that it and many other repeat offenders are still operating under pending grades. Manhattan accounted for 8 of the top 10 worst repeat offenders, largely due to the sheer density of restaurants in the borough.


## Dashboard

The Power BI dashboard spans two pages with drill through functionality connecting them.

Page 1 — City Overview
Includes KPI cards for total restaurants, total inspections, Grade A rate, and critical violation rate. Features an interactive NYC map with restaurant locations color coded by grade, a line chart showing score trends from 2019-2025, a donut chart for grade distribution, a bar chart for grades by borough, and a bar chart for the most common violations. A borough slicer allows filtering the entire page by borough.
---![Dashboard Preview](nyc_inspection_dashboard_pg1.png)
Page 2 — Borough Detail (Drill Through)
Activated by right clicking any borough in the Grade A Rate by Borough chart and selecting drill through. Shows borough specific KPI cards, a full table of the worst repeat offenders in that borough sorted by times closed, and detailed violation data for that area.

![Dashboard Preview](nyc_inspection_dashboard_pg2.png)


## Recommendations

Based on the findings, here are a few things the NYC Department of Health or restaurant operators could consider:


Increase re-inspection frequency for repeat offenders — restaurants that have been closed more than 10 times should face more frequent unannounced inspections rather than operating indefinitely under pending grades
Target post-pandemic outreach — scores have worsened every year since 2022, suggesting restaurants may need refreshed training and support on food safety standards as COVID-era vigilance fades
Borough specific focus on Queens — Queens had both the lowest Grade A rate and the second highest critical violation rate, making it a priority area for food safety intervention
Temperature control violations — Cold TCS food held above 41°F and Hot TCS food not held at 140°F were among the most cited critical violations and are directly linked to foodborne illness outbreaks. Targeted education campaigns around temperature control could have significant public health impact



## What I Learned

Working with 289,000 rows of real government data is a completely different experience from working with clean academic datasets. The encoding errors, placeholder dates, invalid borough codes, and inconsistent formatting all required careful investigation before a single query could be written. The most important lesson was to never trust data at face value — the 01/01/1900 dates, the borough coded as 0, and the scores above 200 all would have produced misleading results if left unchecked.

The finding that surprised me most was the Staten Island paradox — leading in Grade A rate while simultaneously having the highest critical violation rate. That's the kind of nuance that only emerges when you look at multiple metrics together rather than relying on a single number. It's a reminder that good analysis asks follow up questions rather than stopping at the first interesting finding.

## Project Files
| File | Description |
|------|-------------|
| `nyc_restaurant_inspections.sql` | All SQL queries used in the analysis |
| `nyc_inspection_dashboard_pg1.png` | Power BI dashboard export Page 1|
| `nyc_inspection_dashboard_pg2.png` | Power BI dashboard export Page 2|
| `restaurant_inspection_clean.rar` | Cleaned dataset used for analysis |


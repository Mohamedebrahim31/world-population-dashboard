# World Population Dashboard (1970-2023)

Population data for 234 countries from 1970 to 2023, cleaned in SQL Server, analysed in Python with pandas, and turned into an interactive Power BI dashboard.

## Dataset
- Kaggle World Population Dataset: 234 countries, one row per country
- Population for every year from 1970 to 2023, plus area, density, growth rate and share of world population
- Growth rate and world share arrived as text with a % sign, and needed conversion before any calculation

## What I did

### 1. SQL Server (SSMS)
- Imported the CSV into SQL Server, then cleaned it into a new table with SELECT INTO, leaving the raw table untouched
- Converted the growth rate and world share columns from text to numbers with TRY_CAST and REPLACE, and checked that all 234 rows converted
- Verified the data: the world share column sums to about 100%, and no country is missing

### 2. Python (pandas, SQLAlchemy, pyodbc)
- Read the clean table straight from SQL Server into pandas
- Compared population by continent and confirmed the SQL totals
- Charted population by continent in 2023 with matplotlib, in billions

### 3. Power BI
- Connected to the SQL Server table and built a dashboard with four KPI cards, a continent slicer, the top 10 countries and the 1970-2023 trend
- Built a second table by unpivoting the year columns in Power Query, so the trend line uses a real continuous year axis

## Key findings
- World population in 2023: 8.04 billion
- Asia: about 4.75 billion, roughly 59% of the world
- India and China are almost level at about 1.43 billion each
- Top five countries: India, China, USA, Indonesia, Pakistan
- China's growth rate is slightly negative (-0.02%), while Pakistan's is the fastest (1.98%)

## Tools
SQL Server (SSMS), Python (pandas, matplotlib, SQLAlchemy, pyodbc), Power BI (Power Query, DAX)
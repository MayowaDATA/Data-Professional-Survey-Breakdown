# Data Professional Survey Breakdown
Tech Workforce Compensation & Sentiment Analysis

**Author:** Mayowa Adeboye  
**Role:** Data Analyst  
**Date:** September 2026  

---

## Project Background

The data analytics and engineering sectors have experienced rapid global expansion, leading to wide variations in compensation benchmarks, tool selection, and workplace sentiment across regions. This project evaluates an exploratory survey dataset of **630 data professionals** across North America, Europe, and Asia[cite: 4]. The objective was to clean survey responses, standardize multi-answer fields in Power Query, and build an executive Power BI dashboard analyzing compensation disparities, demographic trends, and career satisfaction[cite: 4].

---

## Dashboard Preview

![Data Professional Survey Breakdown](Data_Professional_Survey.jpg)

---

## Project Objectives

- **Data Engineering:** Clean, standardize, and restructure unstructured survey responses across 630 respondents[cite: 4].
- **Salary Benchmarking:** Quantify average compensation tiers across job roles (Data Scientist, Data Engineer, Data Architect, Data Analyst, Database Developer)[cite: 4].
- **Tool Adoption Analysis:** Measure programming language dominance across data career tracks[cite: 4].
- **Geographic Mapping:** Profile respondent volume across core international markets (United States, United Kingdom, Canada, India)[cite: 4].
- **Workplace Sentiment:** Track satisfaction ratings for salary and work/life balance on a standardized 10-point scale[cite: 4].

---

## Datasets

- **`data_professional_survey.csv`** – Cleaned tabular records containing respondent demographics, job roles, salary bands, country location, programming language preferences, and sentiment scores.
- **`My PoweBI Project 2.pbix`** – Complete compiled Power BI Desktop model featuring DAX metrics, visual charts, and filter interactions.

---

## Data Engineering & Modeling

1. **Extraction & Standardization**
   - Cleaned free-text survey fields and standardized fragmented job titles into core functional tracks[cite: 4].
   - Harmonized international location values into major geographic segments (United States, United Kingdom, Canada, India, and Other)[cite: 4].
   - Converted categorical survey income ranges into numeric midpoint values to calculate accurate cross-role averages[cite: 4].

2. **Measure Formulations (DAX)**
   - **Respondent Volume:** Tracked total sample size using `COUNTROWS` (**630 survey takers**)[cite: 4].
   - **Average Compensation by Role:** Evaluated mean compensation across titles[cite: 4].
   - **Satisfaction Gauges:** Calculated aggregate mean ratings for **Work/Life Balance (5.74 / 10)** and **Salary (4.27 / 10)**[cite: 4].

---

## Key Findings

- **Top-Earning Roles:** **Data Scientists** led compensation with an average of **$93.78K**, followed by **Data Engineers ($65.09K)**, **Data Architects ($63.67K)**, and **Data Analysts ($55.30K)**[cite: 4]. **Database Developers** ranked lowest at **$33.20K**[cite: 4].
- **Language Preference:** **Python** was the dominant favorite language across all data tracks (overwhelmingly chosen by Data Analysts and Data Engineers), followed by **R**, with minimal representation for Java and C/C++[cite: 4].
- **Workplace Sentiment:** While respondents reported moderate satisfaction with **Work/Life Balance (5.74 / 10)**, overall **Salary Satisfaction** was notably lower at **4.27 / 10**, showing broad sentiment that compensation lags behind market expectations[cite: 4].
- **Geographic Representation:** Participation was led by respondents in the **United States**, **Canada**, **United Kingdom**, and **India**[cite: 4].

---

## Recommendations

1. **Upskilling Trajectory:** Data Analysts looking to maximize earning potential should transition toward Data Science or Data Engineering proficiencies, where average market compensation is 18% to 69% higher[cite: 4].
2. **Standardize on Python:** Learning paths and internal analytics tooling should prioritize Python given its clear market consensus over competing languages[cite: 4].
3. **Address Compensation Gaps:** With salary satisfaction dropping to 4.27 / 10, organizations must audit market benchmarks to retain technical talent, even where work/life balance scores remain reasonable[cite: 4].

---

## Tools & Techniques

- **Business Intelligence:** Microsoft Power BI Desktop, DAX, Power Query
- **Visualization Types:** Horizontal Bar Charts, Donut Charts, Treemaps, Stacked Column Charts, Gauge Meters[cite: 4]
- **Documentation:** Markdown, Technical Portfolio Reporting

---

## Project Files

- **`My PoweBI Project 2.pbix`** – Complete interactive Power BI dashboard report
- **`data_professional_survey.csv`** – Cleaned survey dataset
- **`Data_Professional_Survey.jpg`** – High-resolution dashboard report image

---

## How to View

1. Download **`My PoweBI Project 2.pbix`** directly from this repository.
2. Open the file in **Power BI Desktop** to view and interact with the visuals and filters.

---

## Contact

**Mayowa Adeboye**  
📧 Email: adeboyemayowa86@gmail.com  
🔗 LinkedIn: [linkedin.com/in/mayowaadeboye](https://linkedin.com/in/mayowaadeboye)  

## Repository Link
[View Project on GitHub](https://github.com/MayowaDATA/data-professional-survey-analysis)

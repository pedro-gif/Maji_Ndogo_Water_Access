# Maji Ndogo Water Project: Project Summary
 
Final project, ALX Africa (2025). A full water-services analysis for the fictional country of Maji Ndogo, using SQL, Excel, Power BI and PowerPoint.
 
> **Quick links:** [SQL queries](SQL_Queries_README.md) | [Slides (PDF)](presentation slide/Maji_Ndogo_Water_Project.pdf)
 
![Homepage](images/Homepage.png)
 
---
 
## 1. Why the data was collected
 
Maji Ndogo has about 28 million people. Many of them do not have safe water close to home. The project was a country-wide survey to answer four simple questions:
 
1. Who has clean water, and who does not?
2. How long do people wait to get it?
3. How safe is access to water?
4. Where should the repair money go first?
 
The survey gave stakeholders facts to plan with, instead of guesses.
 
## 2. How the data was collected
 
A team of **engineers, field surveyors, scientists and analysts** collected the data.
 
| Step | What happened |
|------|---------------|
| 1. Locate | Field surveyors visited towns across 5 provinces (Sokoto, Kilimani, Akatsi, Hawassa, Amanzi). |
| 2. Record the source | At each visit they logged the type of water source (tap in home, broken tap, shared tap, well, river) and how many people use it. |
| 3. Time the queue | They wrote down how long people waited in the queue, and how many times the source was visited. |
| 4. Score the quality | Surveyors gave each source a quality score from 1 (terrible) to 10 (clean home tap). |
| 5. Test the water | Scientists tested wells for biological and chemical pollution and recorded the result. |
| 6. Water access safety | Surveyors carried out research using questionnaires to find out what crimes happen at water points, and recorded the responses. |
| 7. Store it | Everything went into one database with **60,000+ records** across linked tables. |
 
**Main tables:** `location`, `visits`, `water_source`, `water_quality`, `well_pollution`, `employee`, `global_water_access`, `data_dictionary`.
 
Home-tap records combine many households into one row. For example, one record can cover about 160 homes and 956 people. That keeps the database small.
 
## 3. Timeline
 
| When | What |
|------|------|
| 1 Jan 2021 | First survey visit in the database (record 0) |
| 4 Jan 2021 | First water quality tests on wells |
| 2021 | Surveyors keep visiting sources across all 5 provinces for the whole year |
| 2025 | I analysed the data as my ALX final project |
| After analysis | Excel checks, SQL cleaning, Power BI dashboard (6 pages), PDF slides and this README |
 
## 4. Why this analysis is needed
 
- **Access is low.** 66% of people are below basic access to water (about 18M people). Only 1 in 3 has clean, basic access.
- **Queues are long.** The longest wait is 8.98 hours.
- **Water is not safe.** About 17K sources are contaminated.
- **People are not safe at water points.** There are 77,226 incidents.
- **The budget is limited.** $146.7M must reach 28M people. Without analysis, money can go to the wrong places.
 
## 5. Data cleaning
 
The data was not clean. I checked it with Excel first, then fixed it with SQL (full code in [SQL_Queries_README.md](SQL_Queries_README.md)).
 
| Problem | Rows | What I did |
|---------|------|------------|
| Queue times over 500 minutes (more than 8 hours) | 105 | Checked them. They match the 8.98-hour maximum on the dashboard. |
| Home taps with a perfect score of 10 but visited twice (should not happen) | 218 | Flagged for an audit |
| Well descriptions wrongly starting with "Clean" (for example "Clean Bacteria: E. coli") | 38 | Removed the word "Clean" (26 E. coli, 12 Giardia) |
| Wells marked "Clean" while biological contamination was above 0.01 | 64 | Changed to "Contaminated: Biological" |
 
The worst mistake is calling a polluted well "clean". People can get sick.
 
## 6. Dashboard
 
Six Power BI pages, each with a **Rural / Urban** filter.
 
| Page | What it shows |
|------|---------------|
| Homepage | Overview of people, budget, incidents and a problem scorecard by province |
| Queues | Average queue time by day and hour, and who waits |
| Water Quality | Contaminated sources and test results |
| Incidents | Incidents by type, day and victim |
| Projections | Budget, cost per citizen and planned improvements |
| Budget | Budget vs people served, and cost per province |
 
*Note: on the Rural view, "Towns" shows 1 because all rural areas are stored as one group called "Rural".*
 
## 7. Key findings
 
**Access and source**
- 66% of people are below basic access (18M people)
- Tap serves 20M people, well 5M, river 2M
 
**Queues**
- Longest wait is 8.98 hours (Sokoto has the highest average at 280 mins)
- Weekdays peak at 6am and 6pm. Weekends are long all day
- 74% of people in queues are women
 
**Water quality**
- 17K contaminated sources: chemical 40.8%, biological 30.9%, clean 28.3%
- Akatsi (4.92K) and Kilimani (4.77K) are worst
 
**Incidents**
- 77,226 incidents of 7 types. Harassment is most common (23.1K), then theft (14.4K) and sexual assault (13.1K)
- Peak hour is 22:00. Friday is the worst day
- About 64% of victims are women
 
**Budget**
- $146.74M total, $5.31 per citizen
 
### Rural areas are hit the hardest
 
| Measure | Rural | All Maji Ndogo |
|---------|-------|----------------|
| People | 18M | 28M |
| Below basic access | 70% | 66% |
| Incidents | 56.7K (73%) | 77.2K |
| Women among victims | 69.2% | 64.4% |
| Chemical contamination | 44.4% | 40.8% |
| Clean test results | 26.2% | 28.3% |
| Avg pollutant, Qtr 1 (ppm) | 2.55 | 2.32 |
| Weekday midday queue (mins) | 42-48 | 36-41 |
| Cost per citizen | $6.37 | $5.31 |
 
- All 2M river users are rural
- Rural has 77% of the budget ($112.43M of $146.74M)
- Worst rural access: Sokoto (24%), Kilimani (27%), Hawassa (28%)
- Rural Akatsi has the most contamination (33%)
- Queues are long everywhere. Rural is only a little worse between peak hours
 
## 8. Recommendations
 
1. **Put rural areas first.** Start with Sokoto (24% access) and Akatsi (33% polluted).
2. **Fix water quality.** Install RO and UV filters, repair pipes, test every quarter.
3. **Cut queue times.** Add taps and wells close to homes, and ease the 6am, 6pm and weekend rush.
4. **Make water points safe.** Add lights, patrols and community watch. Focus on evenings and Fridays. Protect women and children.
5. **Track progress by province** and keep the dashboard updated as work starts.
 
## 9. Tools and process
 
1. **Excel:** open the data and run quick checks
2. **SQL (MySQL):** clean and analyse the data
3. **Power BI:** build the dashboard
4. **PowerPoint and PDF:** report with aim, objectives and recommendations
 
## 10. Folder structure
 
```
maji-ndogo-Water_Access/
|-- README.md
|-- SQL_Queries_README.md
|-- Maji Ndogo Water project.pbix
|-- images/          (dashboard screenshots)
|-- presentation/    (PDF slides)
```
 
## 11. What I learned
 
Being an analyst takes patience. As a beginner I got frustrated with my code many times. I watched tutorials, got stuck, fixed it and kept going.
 
## Author
Ozokolo Ifeanyi Pedro, Data Analyst | Data Scienece Aspirant
 
*The Maji Ndogo scenario and database come from ALX Data Analyst course material.*
 

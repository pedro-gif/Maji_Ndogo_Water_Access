# Maji Ndogo Water Project Dashboard
 
A Power BI dashboard on water access, water quality, queues and safety in Maji Ndogo.
It covers 5 provinces, 25 towns and 28M people, with a $146.7M budget.
 
![Homepage](images/Homepage.png)
 
## Aim
Show where people struggle most to get safe water, and where the money should go first.
 
## Objectives
- See who has clean water and who does not
- Find how long people wait in queues
- Check the quality of water sources
- Study crime and incidents at water sources
- Compare provinces, and rural vs urban
- Give clear steps for the budget
## Tools
- Power BI (dashboard)
- SQL (data cleaning and queries)
- Excel (checks)
## Dashboard Pages
| Page | What it shows |
|------|---------------|
| Homepage | Overview of people, budget, incidents and problem scorecard by province |
| Water Access | Queues by day and hour, and who waits |
| Water Pollution | Contaminated sources and test results |
| Crimes | Incidents by type, day and victim |
| Projections | Budget, cost per citizen and planned improvements |
| Budget | Budget vs people served, and cost per province |
 
## Analysis Breakdown
**1. Access**
- 66% of people are below basic access (18M people)
- Only 1 in 3 people has clean, basic access
- Tap serves 20M, well 5M, river 2M
**2. Queues**
- Longest wait is 8.98 hours (Sokoto is the highest at 280 mins on average)
- Weekdays peak at 6am and 6pm. Weekends are long all day
- 74% of people in queues are women
**3. Water quality**
- 17K contaminated sources
- Chemical 40.8%, Biological 30.9%, Clean 28.3%
- Akatsi (4.92K) and Kilimani (4.77K) are worst
**4. Incidents**
- 77,226 incidents, 7 types
- Harassment is the most common (23.1K), then theft (14.4K) and sexual assault (13.1K)
- Peak hour is 22:00. Friday is the worst day
- Women are the main victims (about 64%)
**5. Budget and projects**
- $146.74M total, $5.31 per citizen
- Most spending: install taps, RO filters, drill wells
**6. Rural vs urban**
Rural areas are hit the hardest.
 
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
## Recommendations
1. Put rural areas first (start with Sokoto and Akatsi)
2. Fix water quality (RO and UV filters, repair pipes, test every quarter)
3. Cut queue times (more taps and wells close to homes)
4. Make water points safe (lights, patrols, community watch)
5. Track progress by province until the project is done
## Folder Structure
```
maji-ndogo-dashboard/
|-- README.md
|-- MajiNdogo.pbix
|-- images/        (dashboard screenshots)
|-- icons/         (dashboard icons)
|-- sql/           (queries)
|-- presentation/  (PDF slides)
```
 
## Author
Ozokolo Ifeanyi Pedro, Data Science Aspirant

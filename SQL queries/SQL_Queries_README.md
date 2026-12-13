SQL Queries README
 · MD
# Maji Ndogo: SQL Queries (MySQL)
 
All queries run on MySQL 8 against the `mdd_water_services` database.
SQL Server (T-SQL) notes are in each section and summarised at the bottom.
 
Tables: `data_dictionary`, `location`, `visits`, `water_source`, `water_quality`, `well_pollution`, `employee`, `global_water_access`.
 
---
 
## 1. Get to know the data
 
```sql
SHOW TABLES;                          -- SQL Server: SELECT name FROM sys.tables;
 
SELECT * FROM data_dictionary;        -- what every column means
 
SELECT * FROM location LIMIT 50;      -- SQL Server: SELECT TOP 50 * FROM location;
SELECT * FROM visits LIMIT 50;        -- SQL Server: SELECT TOP 50 * FROM visits;
SELECT * FROM water_source LIMIT 50;  -- SQL Server: SELECT TOP 50 * FROM water_source;
```
 
## 2. Types of water source
 
```sql
SELECT DISTINCT type_of_water_source
FROM water_source;
-- tap_in_home, tap_in_home_broken, well, shared_tap, river
```
 
## 3. Very long queues (over 500 minutes)
 
```sql
SELECT *
FROM visits
WHERE time_in_queue > 500;
-- 105 rows
```
 
Which sources have the long queues:
 
```sql
SELECT *
FROM water_source
WHERE source_id IN ('AkKi00881224', 'SoRu37635224', 'SoRu36096224',
                    'AkRu05234224', 'HaZa21742224');
```
 
## 4. Quality check: home taps scored 10 but visited twice
 
Surveyors only revisited shared taps, so these rows should not exist.
 
```sql
SELECT *
FROM water_quality
WHERE subjective_quality_score = 10
  AND visit_count = 2;
-- 218 rows -> flagged for an audit
```
 
## 5. Well pollution
 
```sql
SELECT * FROM well_pollution LIMIT 10;   -- SQL Server: SELECT TOP 10 * FROM well_pollution;
```
 
Wells with biological contamination (anything above 0.01 CFU/mL is contaminated):
 
```sql
SELECT *
FROM well_pollution
WHERE biological > 0.01;
```
 
Descriptions that wrongly start with "Clean":
 
```sql
SELECT *
FROM well_pollution
WHERE description LIKE 'Clean_%';
-- 38 rows
```
 
## 6. Fix the errors
 
Make a backup first.
 
```sql
-- MySQL
CREATE TABLE well_pollution_backup AS
SELECT * FROM well_pollution;
 
-- SQL Server
-- SELECT * INTO well_pollution_backup FROM well_pollution;
```
 
Then fix the data:
 
```sql
-- MySQL only. Remove this line in SQL Server.
SET SQL_SAFE_UPDATES = 0;
 
-- 1a. Remove "Clean" from E. coli descriptions (26 rows)
UPDATE well_pollution
SET description = 'Bacteria: E. coli'
WHERE description = 'Clean Bacteria: E. coli';
 
-- 1b. Remove "Clean" from Giardia descriptions (12 rows)
UPDATE well_pollution
SET description = 'Bacteria: Giardia Lamblia'
WHERE description = 'Clean Bacteria: Giardia Lamblia';
 
-- 2. Wells marked Clean but biologically contaminated (64 rows)
UPDATE well_pollution
SET results = 'Contaminated: Biological'
WHERE biological > 0.01
  AND results = 'Clean';
```
 
Test: both queries should return **0 rows**.
 
```sql
SELECT * FROM well_pollution WHERE description LIKE 'Clean_%';
 
SELECT * FROM well_pollution
WHERE biological > 0.01 AND results = 'Clean';
```
 
---
 
## 7. Practice questions
 
**Q1. Address of Bello Azibo**
 
```sql
SELECT *
FROM employee
WHERE employee_name = 'Bello Azibo';
```
 
**Q2. Name and phone number of the microbiologist**
 
```sql
SELECT employee_name, phone_number
FROM employee
WHERE position = 'Micro Biologist';
```
 
**Q3. Water source shared by the most people**
 
```sql
SELECT *
FROM water_source
ORDER BY number_of_people_served DESC
LIMIT 1;                              -- SQL Server: SELECT TOP 1 * ... ORDER BY ... DESC
-- AkRu05603224 (shared tap, 3,998 people)
```
 
**Q4. Population of Maji Ndogo**
 
```sql
SELECT DISTINCT pop_n / 1000 AS pop_n_div_1000
FROM global_water_access
WHERE name = 'Maji Ndogo';
-- about 27.6 million people
```
 
**Q5. Civil Engineers who live in Dahabu or on an avenue**
 
```sql
SELECT *
FROM employee
WHERE position = 'Civil Engineer'
  AND (town_name = 'Dahabu' OR address LIKE '%Avenue%');
```
 
**Q6. Suspicious field workers**
Phone number has 86 or 11, last name starts with A or M, and the person is a Field Surveyor.
 
```sql
SELECT *
FROM employee
WHERE (phone_number LIKE '%86%' OR phone_number LIKE '%11%')
  AND (employee_name LIKE '% A%' OR employee_name LIKE '% M%')
  AND position = 'Field Surveyor';
-- Bello Azibo and Zuriel Matembo
```
 
**Q7. Insignificant biological contamination**
 
```sql
SELECT *
FROM well_pollution
WHERE description LIKE 'Clean_%'
   OR (results = 'Clean' AND biological < 0.01);
-- 4,916 rows (this was the count before the fixes in section 6)
```
 
**Q8. Quality score 10, visited more than once**
 
```sql
SELECT *
FROM water_quality
WHERE visit_count >= 2
  AND subjective_quality_score = 10;
-- 1,526 rows
```
 
**Q9. Correct a phone number**
 
```sql
UPDATE employee
SET phone_number = '+99643864786'
WHERE employee_name = 'Bello Azibo';
```
 
**Q10. Parasite or biological contamination records**
 
```sql
SELECT *
FROM well_pollution
WHERE description IN ('Parasite: Cryptosporidium', 'biologically contaminated')
   OR (results = 'Clean' AND biological > 0.01);
-- 570 rows (this was the count before the fixes in section 6)
```
 
---
 
## MySQL vs SQL Server (T-SQL) cheat sheet
 
| Task | MySQL | SQL Server |
|------|-------|------------|
| First N rows | `LIMIT 50` at the end | `SELECT TOP 50 ...` |
| List tables | `SHOW TABLES;` | `SELECT name FROM sys.tables;` |
| Allow updates without a key | `SET SQL_SAFE_UPDATES = 0;` | Not needed |
| Copy a table | `CREATE TABLE b AS SELECT * FROM a;` | `SELECT * INTO b FROM a;` |
| Comments | `-- text` | `-- text` |
 

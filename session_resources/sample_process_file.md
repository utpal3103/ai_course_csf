# Process File: School Visit Analysis

## What This Is
This document captures the analysis approach as it evolves through conversation with AI. It becomes your reference for executing the analysis and repeating it in the future.

---

## Analysis Goal
Understand which schools are improving vs declining, and identify patterns that explain performance differences.

---

## Analysis Steps

### Step 1: Prepare the Data
- [ ] Merge the two tables using `school_id` as the key
- [ ] Create a combined view with visit data + school characteristics
- [ ] Check for missing values in `observation_score` column

### Step 2: Calculate School-Level Trends
- [ ] For each school, calculate:
  - Average observation score
  - Number of visits
  - Score trend (first visit vs last visit)
- [ ] Flag schools as "Improving" (score increased by 1+), "Stable", or "Declining"

### Step 3: Aggregate by Geography
- [ ] Group by district: average score, % improving schools
- [ ] Group by block: average score, % improving schools
- [ ] Identify top 3 and bottom 3 blocks

### Step 4: Identify Correlating Factors
- [ ] Compare average scores by:
  - School type (Primary vs Upper Primary)
  - Has electricity (Yes vs No)
  - Has library (Yes vs No)
  - School size (buckets: <100, 100-200, >200 students)

### Step 5: Mentor Analysis
- [ ] Calculate average score by mentor
- [ ] Count visits per mentor
- [ ] Flag outliers (mentors with unusually high/low averages)

---

## Key Formulas / Instructions

### Merging Tables (Excel)
```
Use VLOOKUP or XLOOKUP to bring school details into the visits table:
=XLOOKUP(school_id, Schools[school_id], Schools[school_type])
```

### Calculating Trend
```
For each school:
- Filter visits, sort by date
- First score = earliest visit score
- Last score = latest visit score
- Trend = Last score - First score
```

### Pivot Table Structure
```
Rows: district, block
Values:
  - Average of observation_score
  - Count of visit_id
  - Count of school_id (unique)
```

---

## Questions Still Open
- Should we weight scores by recency? (Recent visits matter more?)
- How to handle schools with only 1 visit? (No trend possible)
- What threshold defines "significant" improvement?

---

## Next Steps
1. Execute Step 1 in Excel
2. Come back to AI with any issues or questions
3. Refine approach based on what the data actually shows

---

## Notes
- This process file evolved from a Thinking Partner conversation
- Once finalized, this becomes the template for similar analyses
- Can convert to a delegation prompt for Mode 1 use

# Context File: School Visit Analysis

## What This Is
This document describes the data structure without sharing the actual data. Use this to have a conversation with AI about how to analyze the data.

---

## Data Overview

I have two tables that I need to analyze together.

### Table 1: School Visits
- **Rows:** ~2,500
- **Granularity:** One row per school visit (a school may have multiple visits)
- **Time period:** April 2024 to December 2024

| Column | Description | Example Values |
|--------|-------------|----------------|
| visit_id | Unique identifier for each visit | V001, V002 |
| district | District name | Jaipur, Udaipur, Jodhpur |
| block | Block within district | Sanganer, Girwa, Mandore |
| school_id | Links to Schools table | SCH_001, SCH_002 |
| visit_date | Date of visit | 2024-05-15 |
| mentor_name | Name of visiting mentor | Ramesh Kumar |
| observation_score | Score given during visit (1-5) | 3, 4, 5 |
| classroom_observed | Which class was observed | Class 3, Class 5 |
| teacher_present | Was the teacher present? | Yes, No |
| remarks | Free text observations | "Good engagement, needs TLM support" |

### Table 2: Schools
- **Rows:** ~800
- **Granularity:** One row per school

| Column | Description | Example Values |
|--------|-------------|----------------|
| school_id | Unique identifier | SCH_001, SCH_002 |
| school_name | Name of school | GPS Sanganer, GPS Girwa |
| district | District name | Jaipur, Udaipur |
| block | Block within district | Sanganer, Girwa |
| school_type | Type of school | Primary, Upper Primary, Secondary |
| total_students | Total enrolled students | 150, 230, 85 |
| total_teachers | Number of teachers | 4, 6, 3 |
| has_electricity | Does school have electricity? | Yes, No |
| has_library | Does school have library? | Yes, No |

### Relationship
- `School Visits.school_id` links to `Schools.school_id`
- One school can have multiple visits

---

## Sample Rows (Anonymized)

### School Visits (3 sample rows)
| visit_id | district | block | school_id | visit_date | mentor_name | observation_score | classroom_observed | teacher_present | remarks |
|----------|----------|-------|-----------|------------|-------------|-------------------|-------------------|-----------------|---------|
| V001 | Jaipur | Sanganer | SCH_045 | 2024-05-15 | Mentor A | 4 | Class 3 | Yes | Good classroom management |
| V002 | Jaipur | Sanganer | SCH_045 | 2024-08-22 | Mentor B | 3 | Class 4 | Yes | Needs more TLM usage |
| V003 | Udaipur | Girwa | SCH_112 | 2024-06-10 | Mentor A | 5 | Class 5 | Yes | Excellent student engagement |

### Schools (3 sample rows)
| school_id | school_name | district | block | school_type | total_students | total_teachers | has_electricity | has_library |
|-----------|-------------|----------|-------|-------------|----------------|----------------|-----------------|-------------|
| SCH_045 | GPS Sanganer | Jaipur | Sanganer | Primary | 180 | 5 | Yes | Yes |
| SCH_112 | GPS Girwa | Udaipur | Girwa | Primary | 120 | 4 | Yes | No |
| SCH_203 | GPS Mandore | Jodhpur | Mandore | Upper Primary | 250 | 7 | Yes | Yes |

---

## What I Want to Understand

- Which schools are improving vs declining over time?
- Are there patterns by district or block?
- What factors correlate with higher observation scores?
- Which mentors are most effective?

## My Constraints

- I have access to Excel and Google Sheets
- I'm not proficient in Python or SQL
- I need to present findings to district officials next week

---

## Notes

- This is a fictional example for workshop purposes
- In real use, replace with your actual data structure
- Add/remove columns as relevant to your data

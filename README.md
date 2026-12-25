<p align="center">
  <img src="banner_image.png" alt="GoodThought Analysis banner" width="600">
</p>

# GoodThought NGO: Donation and Impact Analysis

SQL analysis of GoodThought NGO's PostgreSQL database, covering assignments, donations and donors from 2010 to 2023. The aim is to see where the money goes and which projects have the most impact.

## Skills used

| Skill | Where |
| --- | --- |
| **CTEs** (`WITH`) | Question 2, to hold the ranked rows so they can be filtered afterwards |
| **Window functions** | `ROW_NUMBER() OVER(PARTITION BY ... ORDER BY ...)` to rank assignments inside each region |
| **Multi table joins** | Question 1 joins three tables, donations to assignments to donors |
| **Joins as a filter** | Question 2 uses an inner join to drop assignments with no donations |
| **Aggregation** | `SUM`, `COUNT` and `GROUP BY` to total donations and count them per assignment |
| **Sorting and limiting** | `ORDER BY ... DESC` with `LIMIT` for the top five |
| **Formatting output** | `ROUND` to two decimal places, and column aliases to match the required output |
| **Reading a data model** | Working out the joins from the ERD and the foreign keys |

**Tools:** PostgreSQL

## Contents

- [Skills used](#skills-used)
- [Background](#background)
- [Data](#data)
- [Question 1: Top assignments by donation value](#question-1)
- [Question 2: Highest impact assignment per region](#question-2)
- [What else the data shows](#what-else-the-data-shows)
- [Two things to be careful with](#two-things-to-be-careful-with)
- [Credit](#credit)

## Background

GoodThought is an NGO working in education, healthcare and sustainable development. It runs assignments in four regions, funded by individual, corporate and organisational donors. Every assignment has an impact score, so the data can show both how much money a project raised and how much it achieved.

## Data

Three linked tables:

| Table | Rows | What it holds |
| --- | ---: | --- |
| `assignments` | 5,000 | Project name, start and end dates, budget, region, impact score |
| `donations` | 5,000 | Amount, date, which donor gave it, which assignment it funded |
| `donors` | 5,000 | Donor name and type (Individual, Corporate or Organization) |

`donations.assignment_id` links to `assignments`, and `donations.donor_id` links to `donors`.

Donations run from 1 January 2020 to 31 December 2022 and total $2,526,579.29, with an average gift of $505.32.

All the queries are written for PostgreSQL.

---

## Question 1

**List the top five assignments by total donation value, broken down by donor type.**

### Query

```
SELECT
    a.assignment_name,
    a.region,
    ROUND(SUM(d.amount), 2) AS rounded_total_donation_amount,
    dn.donor_type
FROM donations d
JOIN assignments a
    ON d.assignment_id = a.assignment_id
JOIN donors dn
    ON d.donor_id = dn.donor_id
GROUP BY
    a.assignment_name,
    a.region,
    dn.donor_type
ORDER BY
    rounded_total_donation_amount DESC
LIMIT 5;
```

### Steps

- **JOIN** donations to assignments and to donors, so the assignment name, region and donor type are all available in one place.
- Use **SUM** with **ROUND** to total the donations and show two decimal places.
- **GROUP BY** assignment name, region and donor type, so each assignment is split by the kind of donor who funded it.
- **ORDER BY** the total in descending order and **LIMIT 5** to keep the top five.

### Result

| assignment\_name | region | rounded\_total\_donation\_amount | donor\_type |
| --- | --- | ---: | --- |
| Assignment\_3033 | East | 3840.66 | Individual |
| Assignment\_300 | West | 3133.98 | Organization |
| Assignment\_4114 | North | 2778.57 | Organization |
| Assignment\_1765 | West | 2626.98 | Organization |
| Assignment\_268 | East | 2488.69 | Individual |

### Finding

Assignment\_3033 in East leads with $3,840.66, all of it from individual donors. Four of the five come from East and West, and three of the five were funded by organisations.

These are not single large gifts. The top assignment was built from 5 separate donations, the largest being $914.34. No donation in the whole dataset is over $1,000, so the leading projects got there by attracting several mid sized gifts rather than one big one.

---

## Question 2

**Find the assignment with the highest impact score in each region, counting only assignments that received at least one donation.**

### Query

```
WITH counted AS (
SELECT a.assignment_name, a.region, a.impact_score, COUNT(d.donation_id) AS num_total_donations, ROW_NUMBER() OVER(PARTITION BY a.region ORDER BY a.impact_score DESC
) AS rn
FROM assignments a
JOIN donations d
    ON a.assignment_id = d.assignment_id
GROUP BY a.impact_score, a.region, a.assignment_name
)
SELECT assignment_name, region, impact_score, num_total_donations
FROM counted
WHERE rn = 1
ORDER BY region ASC;
```

### Steps

- **JOIN** assignments to donations. An inner join is doing real work here: it removes any assignment with no donations, which is what the question asks for.
- Use **COUNT** on the donation id to get the number of donations per assignment.
- Use **ROW\_NUMBER()** with **PARTITION BY** region, so the numbering restarts for each region, and **ORDER BY** impact score descending, so the best scoring assignment gets number 1.
- Keep only the rows where **rn = 1**, then sort by region.

### Result

| assignment\_name | region | impact\_score | num\_total\_donations |
| --- | --- | ---: | ---: |
| Assignment\_316 | East | 10 | 2 |
| Assignment\_2253 | North | 9.99 | 1 |
| Assignment\_3547 | South | 10 | 1 |
| Assignment\_3764 | West | 9.99 | 1 |

### Finding

Every region has a top assignment scoring 9.99 or 10, so the best work is spread evenly rather than concentrated in one place. None of these four is in the top five for donations, and three of them were funded by a single donation. The highest scoring projects are not the best funded ones.

---

## Credit

The dataset and questions come from DataCamp's "Analyzing Industry Data" GoodThought NGO project.

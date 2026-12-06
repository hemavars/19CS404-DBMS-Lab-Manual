# Experiment 4: Aggregate Functions, Group By and Having Clause

## NAME: HEMAVARSHINI A

## REGNO: 21225040127

## DATE: 6/12/2026

## AIM
To study and implement aggregate functions, GROUP BY, and HAVING clause with suitable examples.

## THEORY

### Aggregate Functions
These perform calculations on a set of values and return a single value.

- **MIN()** – Smallest value  
- **MAX()** – Largest value  
- **COUNT()** – Number of rows  
- **SUM()** – Total of values  
- **AVG()** – Average of values

**Syntax:**
```sql
SELECT AGG_FUNC(column_name) FROM table_name WHERE condition;
```
### GROUP BY
Groups records with the same values in specified columns.
**Syntax:**
```sql
SELECT column_name, AGG_FUNC(column_name)
FROM table_name
GROUP BY column_name;
```
### HAVING
Filters the grouped records based on aggregate conditions.
**Syntax:**
```sql
SELECT column_name, AGG_FUNC(column_name)
FROM table_name
GROUP BY column_name
HAVING condition;
```

**Question 1**
<img width="643" height="226" alt="image" src="https://github.com/user-attachments/assets/06bb7951-a0dd-4ed8-b4fe-bbd0da9a0959" />


**Question 2**
<img width="771" height="213" alt="image" src="https://github.com/user-attachments/assets/0fe3e3fc-2216-4c42-b59c-d7bde34191e9" />


**Question 3**
<img width="726" height="222" alt="image" src="https://github.com/user-attachments/assets/6f320861-a762-4eb8-91ed-bb58c955d66f" />


**Question 4**
<img width="720" height="518" alt="image" src="https://github.com/user-attachments/assets/41025316-770e-4317-921b-93236af189e3" />


**Question 5**
<img width="682" height="222" alt="image" src="https://github.com/user-attachments/assets/a0c81ef6-3416-4a0d-b164-fbcbaa5d031c" />

**Question 6**
<img width="1042" height="337" alt="image" src="https://github.com/user-attachments/assets/04ea9958-f87c-4ba2-b460-30d20a0a15e3" />

**Question 7**
<img width="945" height="368" alt="image" src="https://github.com/user-attachments/assets/fb38d3e3-5fc0-413e-87d2-7ccc2d5a201b" />

**Question 8**
<img width="932" height="661" alt="image" src="https://github.com/user-attachments/assets/a13447f5-138f-45d8-b392-9b57bfd63f44" />

**Question 9**

<img width="971" height="330" alt="image" src="https://github.com/user-attachments/assets/03bb7d22-730d-4ae4-beea-222ac3125d1b" />

**Question 10**
<img width="917" height="310" alt="image" src="https://github.com/user-attachments/assets/66ea8b2d-e408-4f86-8aa6-ec1ac2abaa80" />



## RESULT
Thus, the SQL queries to implement aggregate functions, GROUP BY, and HAVING clause have been executed successfully.

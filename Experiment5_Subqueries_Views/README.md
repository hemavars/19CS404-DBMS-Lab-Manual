# Experiment 5: Subqueries and Views

## NAME: HEMAVARSHINI A

## REG NO: 212225040127

## DATE: 6/12/2026

## AIM
To study and implement subqueries and views.

## THEORY

### Subqueries
A subquery is a query inside another SQL query and is embedded in:
- WHERE clause
- HAVING clause
- FROM clause

**Types:**
- **Single-row subquery**:
  Sub queries can also return more than one value. Such results should be made use along with the operators in and any.
- **Multiple-row subquery**:
  Here more than one subquery is used. These multiple sub queries are combined by means of ‘and’ & ‘or’ keywords.
- **Correlated subquery**:
  A subquery is evaluated once for the entire parent statement whereas a correlated Sub query is evaluated once per row processed by the parent statement.

**Example:**
```sql
SELECT * FROM employees
WHERE salary > (SELECT AVG(salary) FROM employees);
```
### Views
A view is a virtual table based on the result of an SQL SELECT query.
**Create View:**
```sql
CREATE VIEW view_name AS
SELECT column1, column2 FROM table_name WHERE condition;
```
**Drop View:**
```sql
DROP VIEW view_name;
```

**Question 1**
<img width="863" height="412" alt="image" src="https://github.com/user-attachments/assets/378d45b9-a488-4006-89a2-b3bf01892012" />


**Question 2**
<img width="757" height="457" alt="image" src="https://github.com/user-attachments/assets/2122f189-26b5-40f4-8882-5c0745f7ae2c" />


**Question 3**
<img width="766" height="322" alt="image" src="https://github.com/user-attachments/assets/41cfc809-6ba4-4177-ac92-3d4825a4921a" />


**Question 4**
<img width="861" height="470" alt="image" src="https://github.com/user-attachments/assets/c206aa2d-0e43-4b9b-8f21-c22b748d474f" />


**Question 5**
<img width="862" height="397" alt="image" src="https://github.com/user-attachments/assets/c8e71b54-0c90-44ba-aef3-8ce0df67724e" />


**Question 6**
<img width="908" height="445" alt="image" src="https://github.com/user-attachments/assets/6a96f213-40e9-45a7-822a-5abccc8f0ec6" />


**Question 7**
<img width="917" height="431" alt="image" src="https://github.com/user-attachments/assets/56ce6ead-6317-478f-94c2-db8f19440787" />

**Question 8**
<img width="917" height="621" alt="image" src="https://github.com/user-attachments/assets/9fb53ff6-a889-4561-b042-2d91cd608aa4" />


**Question 9**
<img width="857" height="412" alt="image" src="https://github.com/user-attachments/assets/3a02796c-e233-4725-87a8-ad74d5f8b66f" />


**Question 10**
<img width="747" height="237" alt="image" src="https://github.com/user-attachments/assets/ebfd5ae7-1990-4b6b-8d32-078da472cdb7" />



## RESULT
Thus, the SQL queries to implement subqueries and views have been executed successfully.

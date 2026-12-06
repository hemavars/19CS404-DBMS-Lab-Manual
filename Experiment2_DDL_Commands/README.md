# Experiment 2: DDL Commands

## NAME: HEMAVARSHINI A

## REFNO : 212225040127

## DATE: 6/12/2026

## AIM
To study and implement DDL commands and different types of constraints.

## THEORY

### 1. CREATE
Used to create a new relation (table).

**Syntax:**
```sql
CREATE TABLE (
  field_1 data_type(size),
  field_2 data_type(size),
  ...
);
```
### 2. ALTER
Used to add, modify, drop, or rename fields in an existing relation.
(a) ADD
```sql
ALTER TABLE std ADD (Address CHAR(10));
```
(b) MODIFY
```sql
ALTER TABLE relation_name MODIFY (field_1 new_data_type(size));
```
(c) DROP
```sql
ALTER TABLE relation_name DROP COLUMN field_name;
```
(d) RENAME
```sql
ALTER TABLE relation_name RENAME COLUMN old_field_name TO new_field_name;
```
### 3. DROP TABLE
Used to permanently delete the structure and data of a table.
```sql
DROP TABLE relation_name;
```
### 4. RENAME
Used to rename an existing database object.
```sql
RENAME TABLE old_relation_name TO new_relation_name;
```
### CONSTRAINTS
Constraints are used to specify rules for the data in a table. If there is any violation between the constraint and the data action, the action is aborted by the constraint. It can be specified when the table is created (using CREATE TABLE) or after it is created (using ALTER TABLE).
### 1. NOT NULL
When a column is defined as NOT NULL, it becomes mandatory to enter a value in that column.
Syntax:
```sql
CREATE TABLE Table_Name (
  column_name data_type(size) NOT NULL
);
```
### 2. UNIQUE
Ensures that values in a column are unique.
Syntax:
```sql
CREATE TABLE Table_Name (
  column_name data_type(size) UNIQUE
);
```
### 3. CHECK
Specifies a condition that each row must satisfy.
Syntax:
```sql
CREATE TABLE Table_Name (
  column_name data_type(size) CHECK (logical_expression)
);
```
### 4. PRIMARY KEY
Used to uniquely identify each record in a table.
Properties:
Must contain unique values.
Cannot be null.
Should contain minimal fields.
Syntax:
```sql
CREATE TABLE Table_Name (
  column_name data_type(size) PRIMARY KEY
);
```
### 5. FOREIGN KEY
Used to reference the primary key of another table.
Syntax:
```sql
CREATE TABLE Table_Name (
  column_name data_type(size),
  FOREIGN KEY (column_name) REFERENCES other_table(column)
);
```
### 6. DEFAULT
Used to insert a default value into a column if no value is specified.

Syntax:
```sql
CREATE TABLE Table_Name (
  col_name1 data_type,
  col_name2 data_type,
  col_name3 data_type DEFAULT 'default_value'
);
```

**Question 1**
--
<img width="855" height="38" alt="image" src="https://github.com/user-attachments/assets/4c87eef2-ffe3-47e1-9efc-f88babe8dacc" />


```sql
-- Paste your SQL code below for Question 1
```

**Output:**

<img width="402" height="192" alt="image" src="https://github.com/user-attachments/assets/1cdf4241-c8bd-48ad-b96b-3099bd2bbe63" />


**Question 2**
---
<img width="1012" height="12" alt="image" src="https://github.com/user-attachments/assets/b319ef40-70ff-442e-87f4-f56908204bc3" />


```sql
-- Paste your SQL code below for Question 2
```

**Output:**

<img width="395" height="92" alt="image" src="https://github.com/user-attachments/assets/002330bb-719e-4641-8c73-c84704c10426" />


**Question 3**
---
<img width="978" height="37" alt="image" src="https://github.com/user-attachments/assets/bc4e8dea-b595-4e9b-9a02-6cc0039e60cf" />


```sql
-- Paste your SQL code below for Question 3
```

**Output:**

<img width="427" height="92" alt="image" src="https://github.com/user-attachments/assets/f5d697cb-2e0e-4173-b643-fc7e4cb371c1" />


**Question 4**

<img width="822" height="210" alt="image" src="https://github.com/user-attachments/assets/4c942732-8e3c-4584-ba0b-c1807679f20b" />


**Question 5**

<img width="983" height="225" alt="image" src="https://github.com/user-attachments/assets/895a2da1-ed40-4cbe-934f-3035e7f2f076" />


**Question 6**
---

<img width="1082" height="220" alt="image" src="https://github.com/user-attachments/assets/a4a81d34-abce-409f-b842-76e78b5d23bc" />


**Question 7**
---

<img width="1112" height="245" alt="image" src="https://github.com/user-attachments/assets/0c93cddb-0069-4704-9d2a-1f9e2bd30fa8" />



**Question 8**
---

<img width="1098" height="306" alt="image" src="https://github.com/user-attachments/assets/209e9ace-a13b-4bda-9aa4-cd950cb07ed1" />

**Question 9**

<img width="1053" height="251" alt="image" src="https://github.com/user-attachments/assets/160da916-6df3-4627-bf5e-21b51a012d5f" />


**Question 10**

<img width="1060" height="238" alt="image" src="https://github.com/user-attachments/assets/8d98931e-3314-4f61-a8d2-e584d8323693" />



## RESULT
Thus, the SQL queries to implement different types of constraints and DDL commands have been executed successfully.

# Experiment 2: DDL Commands

## NAME: HEMAVARSHINI A

## DATE: 6/12/2026

## REG NO: 212225040127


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
<img width="1060" height="310" alt="image" src="https://github.com/user-attachments/assets/3c2dadb5-64e0-4dce-8f8c-78468af8854c" />


**Question 2**
<img width="1132" height="175" alt="image" src="https://github.com/user-attachments/assets/c9cac1ed-5b00-4a33-92c3-cc2d6375ffa6" />


**Question 3**
<img width="1078" height="182" alt="image" src="https://github.com/user-attachments/assets/2695fe3d-8d8a-4df4-b69f-3913bae617dd" />


**Question 4**
<img width="870" height="180" alt="image" src="https://github.com/user-attachments/assets/fd12bf54-3e17-4ab8-840e-232ba2356eba" />

**Question 5**
<img width="982" height="162" alt="image" src="https://github.com/user-attachments/assets/37e80993-13d6-4e76-a90b-94185c986292" />


**Question 6**
<img width="1177" height="270" alt="image" src="https://github.com/user-attachments/assets/0929dea0-b92d-4d3b-b64b-ccfc632bc370" />


**Question 7**
<img width="1057" height="256" alt="image" src="https://github.com/user-attachments/assets/84559ff7-30ad-4031-9dee-0667d81299e1" />


**Question 8**
<img width="1077" height="321" alt="image" src="https://github.com/user-attachments/assets/8da6920b-a6b0-4a47-8305-bd7369ff5764" />


**Question 9**
<img width="1063" height="257" alt="image" src="https://github.com/user-attachments/assets/18a75b10-e0fe-4fe9-9e72-4cdeb483ed82" />


**Question 10**
<img width="998" height="226" alt="image" src="https://github.com/user-attachments/assets/82d2aa8b-42fb-40aa-ba68-4a60105da364" />



## RESULT
Thus, the SQL queries to implement different types of constraints and DDL commands have been executed successfully.

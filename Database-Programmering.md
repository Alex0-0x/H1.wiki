# Målpind
### Overordnet målepind for faget:
1. Eleven kan udarbejde et avanceret databasedesign, og anvende SQL syntaxen og ORM 
(Object Relational Mapping) til at opbygge databaser, suppleret af en tilhørende dokumentation.
### Målepinde for H1:
2. Eleven kan anvende SELECT til at foretage forespørgsler op imod en tabel, herunder 
sortering, gruppering, filtrering, aggregering, funktioner.
3. Eleven kan anvende INSERT, UPDATE, DELETE til at foretage manipulationer af en tabel.
4. Eleven kan oprette, redigere og slette tabeller samt dokumentere vha. E/R-diagram.
5. Eleven kan anvende relationstyperne 1:mange, mange:mange og 1:1 med tilhørende nøgler.
6. Eleven kan implementere konsistenskrav, referenceintegritet, relationer og forskellige constraints.
7. Eleven kan anvende JOIN og SUBQUERIES til at foretage forespørgsler fra flere tabeller.
8. Eleven kan oprette og slette en database.
9. Eleven kan oprette Views og begrunde sikkerhedsaspektet.

# Create
Creating a database
```sql
CREATE DATABASE database_name
```
Creating a table
```sql
CREATE TABLE table_name (
    column1 datatype,
    column2 datatype,
    column3 datatype,
   ....
)
```

# Drop
deleting a database
```sql
DROP DATABASE database_name
```
deleting a table
```sql
DROP TABLE table_name
```

# Alter
adding a column
```sql
ALTER TABLE table_name
ADD column_name datatype
```
deleting a column
```sql
ALTER TABLE table_name
DROP COLUMN column_name
```
renaming a column
```sql
ALTER TABLE table_name
RENAME COLUMN old_name to new_name
```

# Select
selecting specific colums from a table
```sql
SELECT colum_name FROM table_name
```
selecting all colums from a table
```sql
SELECT * FROM table_name
```
selecting rows that fulfill a condition
```sql
SELECT * FROM table_name WHERE condition
```

# Insert
inserting a row into a table
```sql
INSERT INTO table_name (column1, column2, column3, ...)
VALUES (value1, value2, value3, ...)
```

# Update
changing a row or rows that meet the condition 
```sql
UPDATE table_name
SET column1 = value1, column2 = value2, ...
WHERE condition
```

# Delete
deleting a row or rows that meet the condition
```sql
DELETE FROM table_name WHERE condition
```

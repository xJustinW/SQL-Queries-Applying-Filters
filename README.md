# SQL Queries: Applying Filters

In this project, I use SQL (Structured Query Language) filters to find specific records in a database, such as failed login attempts and the computers that belong to a certain department. The company and its data are fictional. I completed this project as part of the Google Cybersecurity Certificate.

## Summary

- **Goal:** Pull only the records I need for an investigation or a computer update.
- **Tools:** SQL in a MariaDB shell.
- **What I did:** Wrote six queries across two tables, using `WHERE`, `AND`, `OR`, `NOT`, and `LIKE`.
- **Result:** Six working queries, such as failed logins after business hours or every employee outside the IT department. Two are corrected from my first version, as explained at the end.

## The Tables

The `organization` database has two tables. The [table formats document](https://docs.google.com/document/d/1ZHjmIqYyGQ0w4RmvRicHJw1lUnPBBS8kWQD1ThaW4oI/edit?usp=sharing) describes every column.

| Table | What it holds | Columns |
| --- | --- | --- |
| `log_in_attempts` | One row for each login attempt | `event_id`, `username`, `login_date`, `login_time`, `country`, `ip_address`, `success` |
| `employees` | One row for each employee and their device | `employee_id`, `device_id`, `username`, `department`, `office` |

## Investigating Login Attempts

### Failed logins after business hours

A potential security incident happened after 18:00, so I needed every failed login after that time.

```sql
SELECT *
FROM log_in_attempts
WHERE login_time > '18:00' AND success = FALSE;
```

`AND` means both conditions must be true: the login was after 18:00, and it failed.

### Logins on specific dates

A suspicious event occurred on 2022-05-09, so I needed all login activity from that day and the day before.

```sql
SELECT *
FROM log_in_attempts
WHERE login_date = '2022-05-08' OR login_date = '2022-05-09';
```

`OR` means a login on either date is included.

### Logins from outside Mexico

I needed to investigate the login attempts that came from other countries.

```sql
SELECT *
FROM log_in_attempts
WHERE NOT country LIKE 'MEX%';
```

The table lists Mexico as both MEX and MEXICO. `LIKE 'MEX%'` matches both, because `%` stands for any number of characters. `NOT` then leaves those rows out.

## Finding Computers to Update

Some employees' computers needed updates, so I looked up who they were. The `device_id` column shows which computer each person uses.

### Marketing employees in the East building

```sql
SELECT *
FROM employees
WHERE department = 'Marketing' AND office LIKE 'East%';
```

Offices are written as a building and a number, such as East-170. `LIKE 'East%'` matches every office in the East building.

### Employees in Finance or Sales

```sql
SELECT *
FROM employees
WHERE department = 'Finance' OR department = 'Sales';
```

`OR` returns the employees who work in either department.

### Employees outside IT

```sql
SELECT *
FROM employees
WHERE NOT department = 'Information Technology';
```

`NOT` returns everyone except the Information Technology department.

## Corrections to My Original Queries

My [original document](https://docs.google.com/document/d/1BUWCtcr6SoRBOYcJDwAWFckwzEsK0JH5UseIuSLkYBk/edit?usp=sharing&resourcekey=0-2rATEwuTUKzl2eKFT8sw0g) has screenshots of my first queries and their output. Two of them had a mistake, which is corrected above:

- **Specific dates:** I wrote `login_date = '2022-05-08' OR '2022-05-09'`. The second date is not compared to anything. MariaDB converts it to a number, 2022, and any number other than zero counts as true, so the query returned every login.
- **Finance or Sales:** I wrote `department LIKE 'Sales' OR 'Finance'`. Here `'Finance'` converts to 0, which counts as false, so only the Sales employees came back.

The lesson is to repeat the column name on both sides of `OR`, read any warnings, and check that the output matches the question.

I also removed the quotes around `FALSE` in the first query. The quoted version returned the right rows, but with a warning.

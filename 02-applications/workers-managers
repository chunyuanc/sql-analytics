# workers-managers



## Scenario

A company stores employee information in a table called `employees`. Each employee may have a manager, identified by the managerId column. An employee is considered a manager if at least one other employee has their managerId set to that employee's id.



## Sample Data

**Table name:** `employees`
| id | managerId | name  |
|----|-----------|-------|
| 1  | NULL      | John  |
| 2  | 1         | Sarah |
| 3  | 1         | Jack  |
| 4  | 2         | Alice |
| 5  | 2         | Bob   |
| 6  | 3         | Carol |



## Question

The HR team wants to find employees who are not managers, meaning no other employee reports to them. Select only the names of employees who are not managers.



## Solution

```sql
SELECT name FROM employees
WHERE id NOT IN (
  SELECT managerId FROM employees
  WHERE managerId IS NOT NULL
);
```



## Output

| name   |
|--------|
| Alice  | 
| Bob    |
| Carol  |



## Source

- [TestDome SQL Online Test - Sessions](https://www.testdome.com/tests/sql-online-test/12)

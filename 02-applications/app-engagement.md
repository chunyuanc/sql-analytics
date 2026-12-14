# app-engagement



## Scenario

A mobile application records user activity in a session log. Each row in the `sessions` table represents a completed session and stores the duration of that session in minutes. The analytics team wants to identify users who have engaged with the application multiple times and determine their average session duration.



## Sample Data

**Table Name:** `sessions`
| id | userId | duration |
|----|--------|----------|
| 1  | 101    | 15.7     |
| 2  | 101    | 25.2     |
| 3  | 102    | 30.1     |
| 4  | 103    | 10.8     |
| 5  | 103    | 20.2     |
| 6  | 103    | 30.8     |



## Question

For each user who has more than one session:

- Return the `userId`
- Return the average session duration



## Solution

```sql
SELECT userId, AVG(duration) AS average_duration FROM sessions
GROUP BY userId
HAVING COUNT(*) > 1;
```



## Output

| userId | average_duration |
|--------|------------------|
| 101    | 20.45            |
| 103    | 20.6             |



## Source

- [TestDome SQL Online Test - Sessions](https://www.testdome.com/tests/sql-online-test/12)

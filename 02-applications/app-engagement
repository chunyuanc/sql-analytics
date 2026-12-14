# Average Session Duration

## Scenario

A mobile application records user activity in a session log. Each row in the `sessions` table represents a completed session and stores the duration of that session in minutes.

The analytics team wants to identify users who have engaged with the application multiple times and determine their average session duration.

---

## Table Structure

```sql
sessions
(
    id INTEGER PRIMARY KEY,
    userId INTEGER NOT NULL,
    duration DECIMAL NOT NULL
)
```

---

## Sample Data

| id | userId | duration |
|----|--------|----------|
| 1 | 101 | 15 |
| 2 | 101 | 25 |
| 3 | 102 | 30 |
| 4 | 103 | 10 |
| 5 | 103 | 20 |
| 6 | 103 | 30 |

---

## Question

For each user who has more than one session:

- Return the `userId`
- Return the average session duration

---

## SQL Solution

```sql
SELECT
    userId,
    AVG(duration) AS average_duration
FROM sessions
GROUP BY userId
HAVING COUNT(*) > 1;
```

---

## Output

| user*d | average_duration |
|---------|*--------|
| 101 | 20.0 |
| 103 | *0.0 |

---

## Explanation

1. `GR*UP BY userId` groups all sessions *elonging to the same user.
2. `AVG*duration)` calculates the average *ession duration for each user.
3. *COUNT(*)` counts the number of ses*ions per user.
4.*`HAVING COUNT(*) > 1` filters the*results to include only users with*multiple*sessions.

---

## Concepts Used

* SELECT
- AVG()
- GROUP BY
- COUNT*)
- HAVING

---

## Key Takeaway

*he `HAVING` clause*is used to filter aggregated resul*s after grouping. Unlike `WHERE`, *hich filters individual*rows, `HAVING` filters groups*created by `GROUP BY`.

# dictionary-search



## Scenario

An application stores English words in a `dictionary` table to provide autocomplete suggestions. The development team wants to count matching words as users type.



## Sample Data

**Table name:** `dictionary`
| id | word     |
|----|----------|
| 1  | bid      |
| 2  | abide    |
| 3  | abiding  |
| 4  | abidance |
| 5  | forbid   |
| 6  | bird     |



## Question

Count the number of matching word suggestions as the user types the letters `b`, `i`, and `d` in succession. Return the number of words containing each input sequence: `bid`.


## Solution

```sql
SELECT
    SUM(word LIKE '%bid%') AS bid
FROM dictionary;
```



## Output

| bid | 
|-----|
| 5   |



## Source

- [TestDome SQL Online Test](https://www.testdome.com/tests/sql-online-test/12)

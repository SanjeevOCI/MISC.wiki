
---

### 1. Types of Schemas in Data Warehousing

- **Star Schema:** Central fact table connected to dimension tables.
- **Snowflake Schema:** Fact table connected to normalized (multi-level) dimension tables.
- **Galaxy (Fact Constellation) Schema:** Multiple fact tables sharing dimension tables.

---

### 2. Difference Between Star Schema and Snowflake Schema

- **Star Schema:** Dimension tables are denormalized (flat, fewer joins).
- **Snowflake Schema:** Dimension tables are normalized (split into sub-tables, more joins).

---

### 3. Pros and Cons

**Star Schema:**
- **Pros:** Simple, fast queries, easy to understand.
- **Cons:** Data redundancy, more storage.

**Snowflake Schema:**
- **Pros:** Less redundancy, saves storage.
- **Cons:** Complex queries, slower due to more joins.

---

### 4. Preferred Schema

- **Star Schema** is generally preferred for performance and simplicity unless storage optimization is critical.

---

### 5. Types of Views

- **Simple View:** Based on a single table, no functions or groups.
- **Complex View:** Based on multiple tables, can include functions, groups, joins.
- **Materialized View:** Stores the result set physically for faster access.

---

### 6. Scenario-Based SQL Questions

#### Scenario 1: Join Outputs

**Tables:**

| a    |     | b    |
|------|     |------|
| 1    |     | 1    |
| 1    |     | 1    |
| 1    |     | 0    |
| 0    |     | null |
| null |     | null |
             | null |

**Left Outer Join:** All rows from table1, matched with table2.

| a    | b    |
|------|------|
| 1    | 1    |
| 1    | 1    |
| 1    | 0    |
| 0    | null |
| null | null |

**Right Outer Join:** All rows from table2, matched with table1.

| a    | b    |
|------|------|
| 1    | 1    |
| 1    | 1    |
| 1    | 0    |
| null | null |
| null | null |

**Full Outer Join:** All rows from both tables.

| a    | b    |
|------|------|
| 1    | 1    |
| 1    | 1    |
| 1    | 0    |
| 0    | null |
| null | null |
| null | null |

---

#### Scenario 2: Second Highest Salary in Each Department

```sql
SELECT dept_id, MAX(salary) AS second_highest_salary
FROM emp
WHERE salary < (SELECT MAX(salary) FROM emp e2 WHERE e2.dept_id = emp.dept_id)
GROUP BY dept_id;
```

---

#### Scenario 3: Query Optimization with Many Joins

- Use proper indexes on join columns.
- Select only required columns.
- Avoid unnecessary joins.
- Use CTEs or subqueries for clarity.
- Analyze execution plan.

---

### 7. What is CTE?

- **CTE (Common Table Expression):** Temporary result set defined within a query using `WITH` clause, improves readability and modularity.

---

### 8. What are Indexes?

- **Indexes:** Data structures that improve query speed by allowing fast lookup of rows based on column values. In Oracle, you can create indexes on one or more columns to optimize queries, especially for WHERE, JOIN, and ORDER BY clauses.

---

### 9. Difference Between List and Tuple (Python)

- **List:** Mutable, can be changed after creation, defined with `[]`.
- **Tuple:** Immutable, cannot be changed after creation, defined with `()`.

---

### 10. Python Code: Convert `name = 111223` to `output = 123`

```python
name = 111223
output = ''.join(sorted(set(str(name))))
print(output)  # Output: 123
```

---

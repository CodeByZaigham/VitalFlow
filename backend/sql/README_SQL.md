# SQL Pack (DBMS Demo) — Blood Donation System

These `.sql` files are **for showing DBMS concepts in MySQL** (CRUD, filters, joins, subqueries, grouping, HAVING, views, transactions).

✅ **Safe**: you can **add these files** to your project without changing backend code. They do not run automatically.

## How to use in MySQL Workbench
1. Open MySQL Workbench → connect.
2. Open any `.sql` file from `sql/queries` or `sql/advanced`.
3. Run:

```sql
USE blood_donation_db;
```

4. Many queries use variables like:

```sql
SET @city := 'Karachi';
SET @blood_type := 'A+';
```

Change those values and re-run.

## What to show your teacher
- **Tables + constraints**: `database_schema.sql`
- **CRUD + filters**: `sql/queries/*.sql`
- **Joins/subqueries/aggregation**: `sql/advanced/10_reports_and_analytics.sql`
- **Views**: `sql/advanced/20_views.sql`
- **Transactions**: `sql/advanced/30_transactions.sql`

> Note: Passwords in `users.password` are stored as **bcrypt hashes** (one-way hashing), not plain text.

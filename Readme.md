# PostgreSQL

## SQL Shell(psql) :
__list of command__

    \l - show list of database
    \c db_name - Connected database
    \d - List of relations (show all tables)
    \dt - List of relations (show only tables)
    \d table_name - Show column

__Show all data from table__
    
    SELECT * FORM person;

__Delete Database__

\c postgres

    DROP DATABASE IF EXISTS test;
OR

    DROP DATABASE test

From Your OS Shell (dropdb)
Run from PowerShell, Command Prompt, or a Linux/VPS terminal (with PostgreSQL bin in PATH if needed):

    dropdb -h localhost -p 5432 -U postgres --if-exists test

## ASC(default) and DESC

__Ascending__

    SELECT * FROM test ORDER BY test_name;

__Desending__
    
    SELECT * FROM test ORDER BY test_name DESC;

__Logical operator__

    SELECT 1>2;
    >  - 1>2  f (1 is greaterthan to 2)
    SELECT 1<2;
    <  - 1<2  t (1 is lessthan to 2)
    SELECT 1>=2;
    >= - 1>=2 f (1 is greaterthan or equal to 2)
    SELECT 1<=2;
    <= - 1<=2 t (1 is lessthan or equal to 2)
    SELECT 1<>2;
    <> - 1<>2 t (1 is not equal to 2)
    =  - 'ABC' = 'ABC' t
    =  - 'ABC' = 'abc' f
    <>  - 'ABC' <> 'abc' t
    <>  - 'ABC' <> 'ABC' f

__Limit, Offset & Fetch__

Show only 5 data:

    SELECT * FROM test LIMIT 5;

Show me 5 data and start from 6 row:

    SELECT * FROM test OFFSET 5 LIMIT 5;

Show me 5 data and start from 6 row:

    SELECT * FROM test OFFSET 5 FETCH FIRST 5 ROW ONLY;

__IN__

    SELECT * FROM person WHERE country = 'China' OR country = 'Russia';

OR

    SELECT * FROM person WHERE country IN('China', 'Russia');

__BETWEEN__

    SELECT * FROM person WHERE id BETWEEN 10 AND 20;

__LIKE and ILIKE__

First letter is C:

    SELECT * FROM person WHERE country LIKE 'C%';

First 4 any letter then @gmail.com:

    SELECT * FROM person WHERE email LIKE '____%@gmail.com';

Find end is @gmail.com:

    SELECT * FROM person WHERE email LIKE '%@gmail.com';

No case sensitive:

    SELECT * FROM person WHERE country ILIKE 'c%';

__GROUP BY__

Show every country repetition

    SELECT country, COUNT(*) FROM person GROUP BY country;

__ORDER BY__

Asending count duplicate data

    SELECT country, COUNT(*) FROM person GROUP BY country ORDER BY country;

__HAVING COUNT(*)__

Show me count lessthan 6

    SELECT country, COUNT(*) FROM person GROUP BY country HAVING COUNT(*) < 6 ORDER BY country;

__Auto increment number__

    id BIGINT GENERATED ALWAYS AS IDENTITY,

__MAX(COLUMN NAME)__
    
    SELECT MAX(price) FROM test;
.

    SELECT car_model, MAX(price) FROM test GROUP BY car_model;
    
__MIN(COLUMN NAME)__

    SELECT MIN(price) FROM test;
.

    SELECT car_model, MIN(price) FROM test GROUP BY car_model;

__AVG(price)__
    
    SELECT AVG(price) FROM test;
.

    SELECT car_model, AVG(price) FROM test GROUP BY car_model;

__SUM(price)__

    SELECT SUM(price) FROM test;
.

    SELECT car_model, SUM(price) FROM test GROUP BY car_model;

__COALESCE()__

Show all email:

    SELECT COALESCE(email) FROM person;

Show all email if email is missing add default value:

    SELECT COALESCE(email, 'N/A') FROM person;
.

    SELECT COALESCE(NULLIF(TRIM(email), ''), 'N/A') AS email FROM person;
    
Result is 1 

    SELECT COALESCE(1) AS number;
.

    SELECT COALESCE(null, 1) AS number;
.

    SELECT COALESCE(null, null, 1) AS number;
.

    SELECT COALESCE(null, null, 1, 10) AS number;
Result is 10

    SELECT COALESCE(null, null, 10, 1) AS number;

## Timestamps and Dates 

    SELECT NOW();
.

    SELECT NOW()::DATE;
.

    SELECT NOW()::TIME;

Adding and Subtracting with date:

    SELECT NOW() - INTERVAL '10 YEARS';
.

    SELECT NOW() - INTERVAL '10 MONTHS';
.

    SELECT NOW() - INTERVAL '1 DAYS';
.

    SELECT NOW() + INTERVAL '10 YEARS';
.

    SELECT NOW() + INTERVAL '10 MONTHS';
.

    SELECT NOW() + INTERVAL '1 DAYS';

__EXTRACT()__

Show only year:

    SELECT EXTRACT(YEAR FROM NOW());

Show only month:

    SELECT EXTRACT(MONTH FROM NOW());

Show only day:

    SELECT EXTRACT(DAY FROM NOW());

Show day of the week(0 is sunday):

    SELECT EXTRACT(DOW FROM NOW());

Show century:

    SELECT EXTRACT(CENTURY FROM NOW());

__AGE()__
Show age:

    SELECT AGE(NOW(), dob) AS age FROM users;

## Constraint

__PRIMARY KEYS__

BIGINT:

    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEYS,

__ALTER__

Remove primary key constraint:

    ALTER TABLE users DROP CONSTRAINT user_pkey;

Add primary key:

    ALTER TABLE users ADD PRIMARY KEY (id);

Add unique constraint:

    ALTER TABLE users ADD CONSTRAINT user_email UNIQUE (id);


__DISTINCT__

    SELECT DISTINCT gender FROM users;

__CHECK()__

Add check() constraint:

    ALTER TABLE users ADD CONSTRAINT user_gender_check CHECK(gender = 'Male' OR 
    gender = 'Female');
.

    ALTER TABLE users ADD CONSTRAINT user_valid_for_voter_check CHECK(country = 'Bangladesh' AND age = 18);


__Constraint__

 | Constraint | What It Enforces | Typical Example |
| :--- | :--- | :--- |
| **`NOT NULL`** | Column cannot be `NULL` (empty strings `''` still pass) | `email TEXT NOT NULL` |
| **`UNIQUE`** | No duplicate values (multiple `NULL`s allowed unless `NULLS NOT DISTINCT`) | `email TEXT UNIQUE` |
| **`PRIMARY KEY`** | `NOT NULL` + `UNIQUE` identifying each row (1 per table) | `id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY` |
| **`FOREIGN KEY`** | Value must match an existing row in another table | `user_id BIGINT REFERENCES users(id) ON DELETE CASCADE` |
| **`CHECK`** | Boolean expression must evaluate to true (or `NULL`) | `CHECK (gender IN ('male', 'female', 'other'))` |
| **`EXCLUDE`** | Prevents overlapping ranges/tuples using an index operator | `EXCLUDE USING gist (...)` (booking/scheduling) |


## DML(Data Manipulation Language)

__DELETE__

Delete id 1:

    DELETE FROM users WHERE id = 1;

Delete all data:

    DELETE FROM users;

__UPDATE__

Update id 1 by email is sora@gmail.com:

    UPDATE users SET email = 'sora@gmail.com' WHERE id = 1;

# PostgreSQL DML Commands

| Command | What It Does | Typical PostgreSQL Example |
| :--- | :--- | :--- |
| **`SELECT`** | Reads and filters rows (supports joins, CTEs, aggregates) | `SELECT id, email FROM users WHERE country = 'BD';` |
| **`INSERT`** | Adds one or more new rows (supports `ON CONFLICT` upserts) | `INSERT INTO users (email) VALUES ('a@example.com') ON CONFLICT DO NOTHING;` |
| **`UPDATE`** | Modifies existing column values on matching rows | `UPDATE users SET country = 'BD' WHERE id = 1;` |
| **`DELETE`** | Removes matching rows (respects `FOREIGN KEY` rules) | `DELETE FROM users WHERE id = 1;` |
| **`MERGE`** | Conditionally inserts, updates, or deletes rows from a source | `MERGE INTO users AS t USING staging AS s ON t.email = s.email WHEN MATCHED THEN UPDATE SET ...` |

## Common PostgreSQL Extensions
- `RETURNING` to return affected rows in one round-trip
- `INSERT ... ON CONFLICT` for safe upserts
- Data-modifying CTEs (`WITH ... AS (...)`)

__ON CONFLICT__

Don't show error if data overright:

    INSERT INTO users (first_name, last_name, email, gender, country)
    VALUES ('Ablul', 'Hassan', 'ablulhassan@gmail.com', 'Male', 'Gaza')
    ON CONFLICT (email) DO NOTHING;

__EXCLUDED__
    
    INSERT INTO users (first_name, last_name, email, gender, country)
    VALUES ('Ablul', 'Hassan', 'ablulhassan@gmail.com', 'Male', 'Gaza')
    ON CONFLICT (email) DO UPDATE
    SET
    first_name = EXCLUDED.first_name,
    last_name  = EXCLUDED.last_name,
    gender     = EXCLUDED.gender,
    country    = EXCLUDED.country;

__UPDATE, RETURNING__

Update data:

    UPDATE users
    SET country = 'Bangladesh'
    WHERE id = 2;

Update and return data:

    UPDATE users
    SET country = 'Bangladesh'
    WHERE id = 1
    RETURNING id, email, country;

__JOIN__

INNER JOIN:

    SELECT * FROM users JOIN cars ON users.car_id = cars.id;

Show a list of users who don't have a car:

    SELECT * FROM users WHERE car_id IS NULL;

LEFT JOIN:

    SELECT * FROM users LEFT JOIN cars ON users.car_id = cars.id;

Show all null data

    SELECT * FROM users LEFT JOIN cars ON users.car_id = cars.id WHERE cars.* IS NULL;

RIGHT JOIN:

    SELECT * FROM users RIGHT JOIN cars ON users.car_id = cars.id;

Exporting Query Results to CSV:

    \copy (SELECT * FROM users LEFT JOIN cars ON users.car_id = cars.id) TO 'I:/DB/users_cars.csv' DELIMITER ',' CSV HEADER;

__Serial & Sequences:__

Generate next id:

    SELECT nextval('login_id_seq'::regclass);

Show all data:

    SELECT * FROM login;

Show last id:

    SELECT * FROM user_id_seq;

Reset id:

    ALTER SEQUENCE login_id_seq RESTART WITH 10;

__EXTENSIONS__

Show all extension:

    SELECT * FROM pg_available_extensions;

Install extensions:

    CREATE EXTENSIONS IF NOT EXISTS 'uuid_generate_v4()';

__USING():__

    SELECT * FROM users JOIN cars ON users.id = cars.id;

Or(If column name is same):

    SELECT * FROM users JOIN cars USING(id);
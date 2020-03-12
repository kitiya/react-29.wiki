# [PostgreSQL](https://www.postgresql.org/)
`PostgreSQL` is a powerful, open source object-relational database system with over 30 years of active development that has earned it a strong reputation for reliability, feature robustness, and performance.



## Installing PSequel 
[PSequel](http://www.psequel.com/), a PostgreSQL GUI tool,  provides a clean and simple interface for you to perform common PostgreSQL tasks quickly.

# [Installing Postgres via Brew](https://gist.github.com/ibraheem4/ce5ccd3e4d7a65589ce84f2a3b7c23a3)
### Pre-Reqs
```
$ brew doctor
$ brew update
```

### Installing
```
$ brew install postgresql
```


# [PostgreSQL Commands](https://gist.github.com/Kartones/dd3ff5ec5ea238d4c546)
## Database Commands
|command | desc |
|------|---|
| `brew services start postgresql`       | start PostgreSQL Service |
| `brew services stop postgresql`        | stop PostgreSQL Service |
| `createdb <database_name>`             | create database |
| `psql <dtabase_name>`                  | connect to the database / enter into the database |
| `psql -U postgres -l`                  | list databases |
| `psql -U postgres -d <database_name>`  | show tables in database |
| `dropdb <database_name>`               | drop database |
| `dropdb <database_name> && createdb <database_name>`  | restart database |

Note: We can connect to the `<database_name>` using `PSequel`. By default, it runs on localhost port:5432.



## Useful commands

|command | desc |
|------|---|
|`\l`  | list available database |
|`\dt` | list available tables |
|`\dn` | list available schemas of the currently connected database  |
|`\du` | list users and their roles |
|`\g`  | executes the previous command again |
|`\s`  | display command history |
|`\?`  | get help on `psql` commands ex. `\h ALTER TABLE` |
|`\q`  | quit `psql |



## DDL (Data Definition Language) commands

### Create a table
```mysql
CREATE TABLE table_name (
   column_name TYPE column_constraint,
   table_constraint table_constraint
) INHERITS existing_table_name;

-- example

CREATE TABLE account(
   user_id serial PRIMARY KEY,
   username VARCHAR (50) UNIQUE NOT NULL,
   password VARCHAR (50) NOT NULL,
   email VARCHAR (355) UNIQUE NOT NULL,
   created_on TIMESTAMP NOT NULL,
   last_login TIMESTAMP
);
```

### Drop a table
```sql
DROP TABLE users;
```

### [Modifying Tables](https://www.postgresql.org/docs/12/ddl-alter.html)
#### Adding a column

```sql
ALTER TABLE products ADD COLUMN description text;

--- example
ALTER TABLE users ADD COLUMN score smallint;
```

## [DML (Data Manipulation Language) Commands](https://www.postgresql.org/docs/12/dml.html)
### Inserting Data
``` sql
INSERT INTO users (name, age, birthday) VALUES ('Andrei', 31, '1970-01-25');
```

### Viewing data
``` sql
SELECT * FROM users;
```

### Updating data
```sql
UPDATE products SET price = 10 WHERE price = 5;
```

### Deleting data
``` sql
DELETE FROM users WHERE name = 'John';
```

## Queries
### [The `where` clause](https://www.postgresql.org/docs/12/queries-table-expressions.html#QUERIES-WHERE)
```sql
SELECT * FROM users WHERE name LIKE 'R%'; -- name starts with 'R'
```

### Sort
```sql
SELECT * FROM users ORDER BY score DESC;
```

## [Functions](https://www.postgresql.org/docs/12/functions.html)
### [Mathematical Functions and Operators](https://www.postgresql.org/docs/12/functions-math.html)
``` sql
SELECT AVG(score) FROM users;
SELECT SUM(age) FROM users;
SELECT COUNT(age) FROM users;
```



# [Data Types](https://www.postgresql.org/docs/12/datatype.html)
* `smallint`
* `int`
* `bigint`
* `boolean`
* `date`
* `money`
* `numeric`
* `text`


#### Resources
* [PostgreSQL: SQL Commands](https://www.postgresql.org/docs/9.1/sql-commands.html)
* [Github: PostgreSQL commands](https://www.postgresqltutorial.com/psql-commands/)

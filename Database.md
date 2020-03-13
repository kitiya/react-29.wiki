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

### Start & stop PostgreSQL service
```
$ brew services start postgresql
$ brew services stop postgresql
```

# [PostgreSQL Commands](https://gist.github.com/Kartones/dd3ff5ec5ea238d4c546)
## Database Commands
|command | desc |
|------|---|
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

|Desc | Code |
|-----|------|
| Create table | `CREATE TABLE users (name VARCHAR(50), age SMALLINT, birthday DATE)` |
| Drop table | `DROP TABLE users;` |
| [Modify table](https://www.postgresql.org/docs/12/ddl-alter.html) | `ALTER TABLE products ADD COLUMN description text;` |
| Add column | `ALTER TABLE users ADD COLUMN score smallint;` |


## [DML](https://www.postgresql.org/docs/12/dml.html) (Data Manipulation Language) Commands
|Desc | Code |
|-----|------|
| Insert data | `INSERT INTO users (name, age, birthday) VALUES ('Andrei', 31, '1970-01-25');` |
| View data   | `SELECT * FROM users;` |
| Update data | `UPDATE users SET age = 10 WHERE name = 'Andrei';` |
| Delete data | `DELETE FROM users WHERE name = 'John';` |


## Queries
|Desc | Code |
|-----|------|
| [The `where` clause](https://www.postgresql.org/docs/12/queries-table-expressions.html#QUERIES-WHERE) | `SELECT * FROM users WHERE name LIKE 'A%'; -- name starts with 'A'`|
| Sort | `SELECT * FROM users ORDER BY score DESC;`|


## [Functions](https://www.postgresql.org/docs/12/functions.html)
### [Mathematical](https://www.postgresql.org/docs/12/functions-math.html) Functions and Operators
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


# Face Detection App
```
$ createdb 'face-detection';
$ psql 'face-detection';
```

* connect to the 'face-detection' database in the `PSequel` tool.
  * Host: localhost
  * Port: 5432
  * Database: face-detection


### Create users and login tables
``` sql
CREATE TABLE users (
    id SERIAL PRIMARY KEY,
    name VARCHAR(100),
    email TEXT UNIQUE NOT NULL,
    entries BIGINT DEFAULT 0,
    joined TIMESTAMP NOT NULL
);

CREATE TABLE login (
    id SERIAL PRIMARY KEY,
    hash  VARCHAR(100) NOT NULL,
    email TEXT UNIQUE NOT NULL

);
```

## Install `KNEX`
[`Knex.js`](http://knexjs.org/) is a "batteries included" SQL query builder for Postgres, MSSQL, MySQL, MariaDB, SQLite3, Oracle, and Amazon Redshift designed to be flexible, portable, and fun to use.

```
npm install knex
```
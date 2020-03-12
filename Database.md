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
#### Start `PostgreSQL` Service
```
brew services start postgresql
```

#### Stop `PostgreSQL` Service
```
brew services stop postgresql
```

#### Create database
```
createdb <database_name>
```
We can connect to the <database_name> using PSequel. By default it runs on localhost port:5432.


#### Connect to the database / Enter into the database
```
psql <dtabase_name>
```

#### List databases
```
psql -U postgres -l
```

#### Show tables in database
```
psql -U postgres -d <database_name>
```

#### Drop database
```
dropdb <database_name>
```

#### Restart database
```
dropdb <database_name> && createdb <database_name>
```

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
```


## DML (Data Manipulation Language) Commands



# Common Data Types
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

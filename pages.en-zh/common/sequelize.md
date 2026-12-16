# sequelize

## English introduction

> Promise-based Node.js ORM for Postgres, MySQL, MariaDB, SQLite and Microsoft SQL Server.
> More information: <https://sequelize.org/>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Create a model with 3 fields and a migration file:

`sequelize model:generate --name {{table_name}} --attributes {{field1:integer,field2:string,field3:boolean}}`

- EN (no matching Chinese example): Run the migration file:

`sequelize db:migrate`

- EN (no matching Chinese example): Revert all migrations:

`sequelize db:migrate:undo:all`

- EN (no matching Chinese example): Create a seed file with the specified name to populate the database:

`sequelize seed:generate --name {{seed_filename}}`

- EN (no matching Chinese example): Populate database using all seed files:

`sequelize db:seed:all`

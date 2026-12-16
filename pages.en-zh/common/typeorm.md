# typeorm

## English introduction

> A JavaScript ORM that can run on Node.js, browser, Cordova, Ionic, React Native, NativeScript, and Electron platforms.
> More information: <https://typeorm.io/>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Generate a new initial TypeORM project structure:

`typeorm init`

- EN (no matching Chinese example): Create an empty migration file:

`typeorm migration:create --name {{migration_name}}`

- EN (no matching Chinese example): Create a migration file with the SQL statements to update the schema:

`typeorm migration:generate --name {{migration_name}}`

- EN (no matching Chinese example): Run all pending migrations:

`typeorm migration:run`

- EN (no matching Chinese example): Create a new entity file in a specific directory:

`typeorm entity:create --name {{entity}} --dir {{path/to/directory}}`

- EN (no matching Chinese example): Display the SQL statements to be executed by `typeorm schema:sync` on the default connection:

`typeorm schema:log`

- EN (no matching Chinese example): Execute a specific SQL statement on the default connection:

`typeorm query {{sql_sentence}}`

- EN (no matching Chinese example): Display help for a subcommand:

`typeorm {{subcommand}} --help`

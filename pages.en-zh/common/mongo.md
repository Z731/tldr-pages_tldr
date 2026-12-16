# mongo

## English introduction

> MongoDB interactive shell client.
> More information: <https://docs.mongodb.com/manual/reference/program/mongo>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Connect to a database:

`mongo {{database}}`

- EN (no matching Chinese example): Connect to a database running on a given host on a given port:

`mongo --host {{host}} --port {{port}} {{database}}`

- EN (no matching Chinese example): Connect to a database with a given username; user will be prompted for password:

`mongo --username {{username}} {{database}} --password`

- EN (no matching Chinese example): Evaluate a JavaScript expression on the database:

`mongo --eval '{{JSON.stringify(db.foo.findOne())}}' {{database}}`

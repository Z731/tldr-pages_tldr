# pgbench

## English introduction

> Run a benchmark test on PostgreSQL.
> More information: <https://www.postgresql.org/docs/10/pgbench.html>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Initialize a database with a scale factor of 50 times the default size:

`pgbench --initialize --scale={{50}} {{database_name}}`

- EN (no matching Chinese example): Benchmark a database with 10 clients, 2 worker threads, and 10,000 transactions per client:

`pgbench --client={{10}} --jobs={{2}} --transactions={{10000}} {{database_name}}`

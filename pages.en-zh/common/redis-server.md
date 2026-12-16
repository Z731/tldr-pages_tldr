# redis-server

## English introduction

> Persistent key-value database.
> More information: <https://redis.io>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Start Redis server, using the default port (6379), and write logs to `stdout`:

`redis-server`

- EN (no matching Chinese example): Start Redis server, using the default port, as a background process:

`redis-server --daemonize yes`

- EN (no matching Chinese example): Start Redis server, using the specified port, as a background process:

`redis-server --port {{port}} --daemonize yes`

- EN (no matching Chinese example): Start Redis server with a custom configuration file:

`redis-server {{path/to/redis.conf}}`

- EN (no matching Chinese example): Start Redis server with verbose logging:

`redis-server --loglevel {{warning|notice|verbose|debug}}`

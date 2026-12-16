# beanstalkd

## English introduction

> A simple and generic work-queue server.
> More information: <https://beanstalkd.github.io/>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Start beanstalkd, listening on port 11300:

`beanstalkd`

- EN (no matching Chinese example): Start beanstalkd listening on a custom port and address:

`beanstalkd -l {{ip_address}} -p {{port_number}}`

- EN (no matching Chinese example): Persist work queues by saving them to disk:

`beanstalkd -b {{path/to/persistence_directory}}`

- EN (no matching Chinese example): Sync to the persistence directory every 500 milliseconds:

`beanstalkd -b {{path/to/persistence_directory}} -f {{500}}`

# sqsc

## English introduction

> A command-line AWS Simple Queue Service client.
> More information: <https://github.com/yongfei25/sqsc>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): List all queues:

`sqsc lq {{queue_prefix}}`

- EN (no matching Chinese example): List all messages in a queue:

`sqsc ls {{queue_name}}`

- EN (no matching Chinese example): Copy all messages from one queue to another:

`sqsc cp {{source_queue}} {{destination_queue}}`

- EN (no matching Chinese example): Move all messages from one queue to another:

`sqsc mv {{source_queue}} {{destination_queue}}`

- EN (no matching Chinese example): Describe a queue:

`sqsc describe {{queue_name}}`

- EN (no matching Chinese example): Query a queue with SQL syntax:

`sqsc query "SELECT body FROM {{queue_name}} WHERE body LIKE '%user%'"`

- EN (no matching Chinese example): Pull all messages from a queue into a local SQLite database in your present working directory:

`sqsc pull {{queue_name}}`

# genid

## English introduction

> Generate IDs, such as snowflakes, UUIDs, and a new GAID.
> More information: <https://github.com/bleonard252/genid>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Generate a UUIDv4:

`genid uuid`

- EN (no matching Chinese example): Generate a UUIDv5 using a namespace UUID and a specific name:

`genid uuidv5 {{{ce598faa-8dd0-49ee-8525-9e24fff71dca}}} {{name}}`

- EN (no matching Chinese example): Generate a Discord Snowflake, without a trailing newline (useful in shell scripts):

`genid --script snowflake`

- EN (no matching Chinese example): Generate a Generic Anonymous ID with a specific "real ID":

`genid gaid {{real_id}}`

- EN (no matching Chinese example): Generate a Snowflake with the epoch set to a specific date:

`genid snowflake --epoch={{unix_epoch_time}}`

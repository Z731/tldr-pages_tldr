# hive

## English introduction

> CLI tool for Apache Hive.
> More information: <https://cwiki.apache.org/confluence/display/Hive/LanguageManual+Cli>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Start a Hive interactive shell:

`hive`

- EN (no matching Chinese example): Run HiveQL:

`hive -e "{{hiveql_query}}"`

- EN (no matching Chinese example): Run a HiveQL file with a variable substitution:

`hive --define {{key}}={{value}} -f {{path/to/file.sql}}`

- EN (no matching Chinese example): Run a HiveQL with HiveConfig (e.g. `mapred.reduce.tasks=32`):

`hive --hiveconf {{conf_name}}={{conf_value}}`

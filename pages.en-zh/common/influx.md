# influx

## English introduction

> InfluxDB command-line client.
> More information: <https://docs.influxdata.com/influxdb/v1.7/tools/shell/>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Connect to an InfluxDB running on localhost with no credentials:

`influx`

- EN (no matching Chinese example): Connect with a specific username (will prompt for a password):

`influx -username {{username}} -password ""`

- EN (no matching Chinese example): Connect to a specific host:

`influx -host {{hostname}}`

- EN (no matching Chinese example): Use a specific database:

`influx -database {{database_name}}`

- EN (no matching Chinese example): Execute a given command:

`influx -execute "{{influxql_command}}"`

- EN (no matching Chinese example): Return output in a specific format:

`influx -execute "{{influxql_command}}" -format {{json|csv|column}}`

# csvstat

## English introduction

> Print descriptive statistics for all columns in a CSV file.
> Included in csvkit.
> More information: <https://csvkit.readthedocs.io/en/latest/scripts/csvstat.html>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Show all stats for all columns:

`csvstat {{data.csv}}`

- EN (no matching Chinese example): Show all stats for columns 2 and 4:

`csvstat -c {{2,4}} {{data.csv}}`

- EN (no matching Chinese example): Show sums for all columns:

`csvstat --sum {{data.csv}}`

- EN (no matching Chinese example): Show the max value length for column 3:

`csvstat -c {{3}} --len {{data.csv}}`

- EN (no matching Chinese example): Show the number of unique values in the "name" column:

`csvstat -c {{name}} --unique {{data.csv}}`

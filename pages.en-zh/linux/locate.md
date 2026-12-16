# locate

## English introduction

> Find filenames quickly.
> More information: <https://manned.org/locate>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Look for pattern in the database. Note: the database is recomputed periodically (usually weekly or daily):

`locate {{pattern}}`

- EN (no matching Chinese example): Look for a file by its exact filename (a pattern containing no globbing characters is interpreted as `*pattern*`):

`locate */{{filename}}`

- EN (no matching Chinese example): Recompute the database. You need to do it if you want to find recently added files:

`sudo updatedb`

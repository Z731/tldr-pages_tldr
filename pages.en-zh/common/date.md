# date

## English introduction

> Set or display the system date.
> More information: <https://www.gnu.org/software/coreutils/date>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Display the current date using the default locale's format:

`date +%c`

- EN (no matching Chinese example): Display the current date in UTC, using the ISO 8601 format:

`date -u +%Y-%m-%dT%H:%M:%S%Z`

- EN (no matching Chinese example): Display the current date as a Unix timestamp (seconds since the Unix epoch):

`date +%s`

- EN (no matching Chinese example): Convert a date specified as a Unix timestamp to the default format:

`date -d @{{1473305798}}`

- EN (no matching Chinese example): Convert a given date to the Unix timestamp format:

`date -d "{{2018-09-01 00:00}}" +%s --utc`

- EN (no matching Chinese example): Display the current date using the RFC-3339 format (`YYYY-MM-DD hh:mm:ss TZ`):

`date --rfc-3339=s`

- EN (no matching Chinese example): Set the current date using the format `MMDDhhmmYYYY.ss` (`YYYY` and `.ss` are optional):

`date {{093023592021.59}}`

- EN (no matching Chinese example): Display the current ISO week number:

`date +%V`

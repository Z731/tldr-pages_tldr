# crontab

## English introduction

> Schedule cron jobs to run on a time interval for the current user.
> More information: <https://crontab.guru/>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Edit the crontab file for the current user:

`crontab -e`

- EN (no matching Chinese example): Edit the crontab file for a specific user:

`sudo crontab -e -u {{user}}`

- EN (no matching Chinese example): Replace the current crontab with the contents of the given file:

`crontab {{path/to/file}}`

- EN (no matching Chinese example): View a list of existing cron jobs for current user:

`crontab -l`

- EN (no matching Chinese example): Remove all cron jobs for the current user:

`crontab -r`

- EN (no matching Chinese example): Sample job which runs at 10:00 every day (* means any value):

`0 10 * * * {{command_to_execute}}`

- EN (no matching Chinese example): Sample crontab entry, which runs a command every 10 minutes:

`*/10 * * * * {{command_to_execute}}`

- EN (no matching Chinese example): Sample crontab entry, which runs a certain script at 02:30 every Friday:

`30 2 * * Fri {{/absolute/path/to/script.sh}}`

# logwatch

## English introduction

> Summarizes many different logs for common services (e.g. apache, pam_unix, sshd, etc.) in a single report.
> More information: <https://manned.org/logwatch>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Analyze logs for a range of dates at a certain level of detail:

`logwatch --range {{yesterday|today|all|help}} --detail {{low|medium|others}}'`

- EN (no matching Chinese example): Restrict report to only include information for a selected service:

`logwatch --range {{all}} --service {{apache|pam_unix|etc}}`

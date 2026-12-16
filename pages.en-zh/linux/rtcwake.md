# rtcwake

## English introduction

> Enter a system sleep state until specified wakeup time relative to your BIOS clock.
> More information: <https://manned.org/rtcwake>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Show whether an alarm is set or not:

`sudo rtcwake -m show -v`

- EN (no matching Chinese example): Suspend to RAM and wakeup after 10 seconds:

`sudo rtcwake -m mem -s {{10}}`

- EN (no matching Chinese example): Suspend to disk (higher power saving) and wakeup 15 minutes later:

`sudo rtcwake -m disk --date +{{15}}min`

- EN (no matching Chinese example): Freeze the system (more efficient than suspend-to-RAM but version 3.9 or newer of the Linux kernel is required) and wakeup at a given date and time:

`sudo rtcwake -m freeze --date {{YYYYMMDDhhmm}}`

- EN (no matching Chinese example): Disable a previously set alarm:

`sudo rtcwake -m disable`

- EN (no matching Chinese example): Perform a dry run to wakeup the computer at a given time. (Press Ctrl + C to abort):

`sudo rtcwake -m on --date {{hh:ss}}`

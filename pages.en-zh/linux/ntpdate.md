# ntpdate

## English introduction

> Synchronize and set the date and time via NTP.
> More information: <https://support.ntp.org/documentation>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Synchronize and set date and time:

`sudo ntpdate {{host}}`

- EN (no matching Chinese example): Query the host without setting the time:

`ntpdate -q {{host}}`

- EN (no matching Chinese example): Use an unprivileged port in case a firewall is blocking privileged ports:

`sudo ntpdate -u {{host}}`

- EN (no matching Chinese example): Force time to be stepped using `settimeofday` instead of `slewed`:

`sudo ntpdate -b {{host}}`

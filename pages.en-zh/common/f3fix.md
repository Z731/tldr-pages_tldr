# f3fix

## English introduction

> Edit the partition table of a fake flash drive.
> See also `f3probe`, `f3write`, `f3read`.
> More information: <https://oss.digirati.com.br/f3/>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Fill a fake flash drive with a single partition that matches its real capacity:

`sudo f3fix {{/dev/device_name}}`

- EN (no matching Chinese example): Mark the partition as bootable:

`sudo f3fix --boot {{/dev/device_name}}`

- EN (no matching Chinese example): Specify the filesystem:

`sudo f3fix --fs-type={{filesystem_type}} {{/dev/device_name}}`

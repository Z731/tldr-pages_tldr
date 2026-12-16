# ledctl

## English introduction

> Intel(R) Enclosure LED Control Application.
> More information: <https://manned.org/ledctl>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Turn on the "Locate" LED for specified device(s):

`sudo ledctl locate={{/dev/sda,/dev/sdb,...}}`

- EN (no matching Chinese example): Turn off the "Locate" LED for specified device(s):

`sudo ledctl locate_off={{/dev/sda,/dev/sdb,...}}`

- EN (no matching Chinese example): Turn off the "Status" LED and "Failure" LED for specified device(s):

`sudo ledctl off={{/dev/sda,/dev/sdb,...}}`

- EN (no matching Chinese example): Turn off the "Status" LED, "Failure" LED and "Locate" LED for specified device(s):

`sudo ledctl normal={{/dev/sda,/dev/sdb,...}}`

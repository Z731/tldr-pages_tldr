# hdparm

## English introduction

> Get and set SATA and IDE hard drive parameters.
> More information: <https://manned.org/hdparm>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Request the identification info of a given device:

`sudo hdparm -I /dev/{{device}}`

- EN (no matching Chinese example): Get the Advanced Power Management level:

`sudo hdparm -B /dev/{{device}}`

- EN (no matching Chinese example): Set the Advanced Power Management value (values 1-127 permit spin-down, and values 128-254 do not):

`sudo hdparm -B {{1}} /dev/{{device}}`

- EN (no matching Chinese example): Display the device's current power mode status:

`sudo hdparm -C /dev/{{device}}`

- EN (no matching Chinese example): Force a drive to immediately enter standby mode (usually causes a drive to spin down):

`sudo hdparm -y /dev/{{device}}`

- EN (no matching Chinese example): Put the drive into idle (low-power) mode, also setting its standby timeout:

`sudo hdparm -S {{standby_timeout}} {{device}}`

- EN (no matching Chinese example): Test the read speed of a specific device:

`sudo hdparm -tT {{device}}`

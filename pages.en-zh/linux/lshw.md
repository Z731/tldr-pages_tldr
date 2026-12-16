# lshw

## English introduction

> List detailed information about hardware configurations as root user.
> More information: <https://manned.org/lshw>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Launch the GUI:

`sudo lshw -X`

- EN (no matching Chinese example): List all hardware in tabular format:

`sudo lshw -short`

- EN (no matching Chinese example): List all disks and storage controllers in tabular format:

`sudo lshw -class disk -class storage -short`

- EN (no matching Chinese example): Save all network interfaces to an HTML file:

`sudo lshw -class network -html > {{interfaces.html}}`

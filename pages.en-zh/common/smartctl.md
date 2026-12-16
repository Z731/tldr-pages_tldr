# smartctl

## English introduction

> Monitor disk health including SMART data.
> More information: <https://www.smartmontools.org>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Display SMART health summary:

`sudo smartctl --health {{/dev/sdX}}`

- EN (no matching Chinese example): Display device information:

`sudo smartctl --info {{/dev/sdX}}`

- EN (no matching Chinese example): Start a short self-test in the background:

`sudo smartctl --test short {{/dev/sdX}}`

- EN (no matching Chinese example): Display current/last self-test status and other SMART capabilities:

`sudo smartctl --capabilities {{/dev/sdX}}`

- EN (no matching Chinese example): Display exhaustive SMART data:

`sudo smartctl --all {{/dev/sdX}}`

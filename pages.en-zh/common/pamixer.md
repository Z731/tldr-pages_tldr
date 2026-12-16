# pamixer

## English introduction

> A simple command-line mixer for PulseAudio.
> More information: <https://github.com/cdemoulins/pamixer>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): List all sinks and sources with their corresponding IDs:

`pamixer --list-sinks --list-sources`

- EN (no matching Chinese example): Set the volume to 75% on the default sink:

`pamixer --set-volume {{75}}`

- EN (no matching Chinese example): Toggle mute on a sink other than the default:

`pamixer --toggle-mute --sink {{ID}}`

- EN (no matching Chinese example): Increase the volume on default sink by 5%:

`pamixer --increase {{5}}`

- EN (no matching Chinese example): Decrease the volume on a source by 5%:

`pamixer --decrease {{5}} --source {{ID}}`

- EN (no matching Chinese example): Use the allow boost option to increase, decrease, or set the volume above 100%:

`pamixer --set-volume {{105}} --allow-boost`

- EN (no matching Chinese example): Mute the default sink (use `--unmute` instead to unmute):

`pamixer --mute`

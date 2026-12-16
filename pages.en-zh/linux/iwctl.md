# iwctl

## English introduction

> A command-line tool for controlling the iwd network supplicant.
> More information: <https://iwd.wiki.kernel.org/gettingstarted>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Start the interactive mode, in this mode you can enter the commands directly, with autocompletion:

`iwctl`

- EN (no matching Chinese example): Call general help:

`iwctl --help`

- EN (no matching Chinese example): Display your Wi-Fi stations:

`iwctl station list`

- EN (no matching Chinese example): Start looking for networks with a station:

`iwctl station {{station}} scan`

- EN (no matching Chinese example): Display the networks found by a station:

`iwctl station {{station}} get-networks`

- EN (no matching Chinese example): Connect to a network with a station, if credentials are needed they will be asked:

`iwctl station {{station}} connect {{network_name}}`

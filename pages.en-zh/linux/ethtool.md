# ethtool

## English introduction

> Display and modify Network Interface Controller (NIC) parameters.
> More information: <https://man7.org/linux/man-pages/man8/ethtool.8.html>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Display the current settings for an interface:

`ethtool {{eth0}}`

- EN (no matching Chinese example): Display the driver information for an interface:

`ethtool --driver {{eth0}}`

- EN (no matching Chinese example): Display all supported features for an interface:

`ethtool --show-features {{eth0}}`

- EN (no matching Chinese example): Display the network usage statistics for an interface:

`ethtool --statistics {{eth0}}`

- EN (no matching Chinese example): Blink one or more LEDs on an interface for 10 seconds:

`ethtool --identify {{eth0}} {{10}}`

- EN (no matching Chinese example): Set the link speed, duplex mode, and parameter auto-negotiation for a given interface:

`ethtool -s {{eth0}} speed {{10|100|1000}} duplex {{half|full}} autoneg {{on|off}}`

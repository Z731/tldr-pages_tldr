# ip rule

## English introduction

> IP routing policy database management.
> More information: <https://man7.org/linux/man-pages/man8/ip-rule.8.html>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Display the routing policy:

`ip rule {{show|list}}`

- EN (no matching Chinese example): Add a new rule based on packet source addresses:

`sudo ip rule add from {{192.168.178.2/32}}`

- EN (no matching Chinese example): Add a new rule based on packet destination addresses:

`sudo ip rule add to {{192.168.178.2/32}}`

- EN (no matching Chinese example): Delete a rule based on packet source addresses:

`sudo ip rule delete from {{192.168.178.2/32}}`

- EN (no matching Chinese example): Delete a rule based on packet destination addresses:

`sudo ip rule delete to {{192.168.178.2/32}}`

- EN (no matching Chinese example): Flush all deleted rules:

`ip rule flush`

- EN (no matching Chinese example): Save all rules to a file:

`ip rule save > {{path/to/ip_rules.dat}}`

- EN (no matching Chinese example): Restore all rules from a file:

`ip rule restore < {{path/to/ip_rules.dat}}`

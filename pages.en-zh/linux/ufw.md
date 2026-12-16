# ufw

## English introduction

> Uncomplicated Firewall.
> Frontend for iptables aiming to make configuration of a firewall easier.
> More information: <https://wiki.ubuntu.com/UncomplicatedFirewall>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Enable ufw:

`ufw enable`

- EN (no matching Chinese example): Disable ufw:

`ufw disable`

- EN (no matching Chinese example): Show ufw rules, along with their numbers:

`ufw status numbered`

- EN (no matching Chinese example): Allow incoming traffic on port 5432 on this host with a comment identifying the service:

`ufw allow {{5432}} comment "{{Service}}"`

- EN (no matching Chinese example): Allow only TCP traffic from 192.168.0.4 to any address on this host, on port 22:

`ufw allow proto {{tcp}} from {{192.168.0.4}} to {{any}} port {{22}}`

- EN (no matching Chinese example): Deny traffic on port 80 on this host:

`ufw deny {{80}}`

- EN (no matching Chinese example): Deny all UDP traffic to ports in range 8412:8500:

`ufw deny proto {{udp}} from {{any}} to {{any}} port {{8412:8500}}`

- EN (no matching Chinese example): Delete a particular rule. The rule number can be retrieved from the `ufw status numbered` command:

`ufw delete {{rule_number}}`

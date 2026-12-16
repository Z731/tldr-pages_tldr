# firewall-cmd

## English introduction

> The firewalld command-line client.
> More information: <https://firewalld.org/documentation/man-pages/firewall-cmd>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): View the available firewall zones:

`firewall-cmd --get-active-zones`

- EN (no matching Chinese example): View the rules which are currently applied:

`firewall-cmd --list-all`

- EN (no matching Chinese example): Permanently move the interface into the block zone, effectively blocking all communication:

`firewall-cmd --permanent --zone={{block}} --change-interface={{enp1s0}}`

- EN (no matching Chinese example): Permanently open the port for a service in the specified zone (like port 443 when in the `public` zone):

`firewall-cmd --permanent --zone={{public}} --add-service={{https}}`

- EN (no matching Chinese example): Permanently close the port for a service in the specified zone (like port 80 when in the `public` zone):

`firewall-cmd --permanent --zone={{public}} --remove-service={{http}}`

- EN (no matching Chinese example): Permanently open two arbitrary ports in the specified zone:

`firewall-cmd --permanent --zone={{public}} --add-port={{25565/tcp}} --add-port={{19132/udp}}`

- EN (no matching Chinese example): Reload firewalld to force rule changes to take effect:

`firewall-cmd --reload`

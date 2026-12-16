# conntrack

## English introduction

> Interact with the Netfilter connection tracking system.
> Search, list, inspect, modify, and delete connection flows.
> More information: <https://manned.org/conntrack>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): List all currently tracked connections:

`conntrack --dump`

- EN (no matching Chinese example): Display a real-time event log of connection changes:

`conntrack --event`

- EN (no matching Chinese example): Display a real-time event log of connection changes and associated timestamps:

`conntrack --event -o timestamp`

- EN (no matching Chinese example): Display a real-time event log of connection changes for a specific IP address:

`conntrack --event --orig-src {{ip_address}}`

- EN (no matching Chinese example): Delete all flows for a specific source IP address:

`conntrack --delete --orig-src {{ip_address}}`

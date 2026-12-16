# wol

## English introduction

> Client for sending Wake-on-LAN magic packets.
> More information: <https://sourceforge.net/projects/wake-on-lan/>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Send a WoL packet to a device:

`wol {{mac_address}}`

- EN (no matching Chinese example): Send a WoL packet to a device in another subnet based on its IP:

`wol --ipaddr={{ip_address}} {{mac_address}}`

- EN (no matching Chinese example): Send a WoL packet to a device in another subnet based on its hostname:

`wol --host={{hostname}} {{mac_address}}`

- EN (no matching Chinese example): Send a WoL packet to a specific port on a host:

`wol --port={{port_number}} {{mac_address}}`

- EN (no matching Chinese example): Read hardware addresses, IP addresses/hostnames, optional ports and SecureON passwords from a file:

`wol --file={{path/to/file}}`

- EN (no matching Chinese example): Turn on verbose output:

`wol --verbose {{mac_address}}`

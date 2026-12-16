# protonvpn-cli connect

## English introduction

> Official client to connect to ProtonVPN from the command-line.
> More information: <https://protonvpn.com/support/linux-vpn-setup/>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Connect to ProtonVPN interactively:

`protonvpn-cli connect`

- EN (no matching Chinese example): Connect to ProtonVPN using the fastest server available:

`protonvpn-cli connect --fastest`

- EN (no matching Chinese example): Connect to ProtonVPN using a specific server with a specific protocol:

`protonvpn-cli connect {{server_name}} --protocol {{udp|tcp}}`

- EN (no matching Chinese example): Connect to ProtonVPN using a random server with a specific protocol:

`protonvpn-cli connect --random --protocol {{udp|tcp}}`

- EN (no matching Chinese example): Connect to ProtonVPN using the fastest Tor-supporting server:

`protonvpn-cli connect --tor`

- EN (no matching Chinese example): Display help:

`protonvpn-cli connect --help`

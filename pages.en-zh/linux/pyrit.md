# pyrit

## English introduction

> WPA/WPA2 cracking tool using computational power.
> More information: <https://github.com/JPaulMora/Pyrit>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Display system cracking speed:

`pyrit benchmark`

- EN (no matching Chinese example): List available cores:

`pyrit list_cores`

- EN (no matching Chinese example): Set [e]SSID:

`pyrit -e "{{ESSID}}" create_essid`

- EN (no matching Chinese example): [r]ead and analyze a specific packet capture file:

`pyrit -r {{path/to/file.cap|path/to/file.pcap}} analyze`

- EN (no matching Chinese example): Read and [i]mport passwords to the current database:

`pyrit -i {{path/to/file}} {{import_unique_passwords|unique_passwords|import_passwords}}`

- EN (no matching Chinese example): Exp[o]rt passwords from database to a specific file:

`pyrit -o {{path/to/file}} export_passwords`

- EN (no matching Chinese example): Translate passwords with Pired Master Keys:

`pyrit batch`

- EN (no matching Chinese example): [r]ead the capture file and crack the password:

`pyrit -r {{path/to/file}} attack_db`

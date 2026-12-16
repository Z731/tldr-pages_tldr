# cryptcat

## English introduction

> Cryptcat is netcat with encryption capabilities.
> More information: <https://cryptcat.sourceforge.net>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): [l]isten on a specified [p]ort and print any data received:

`cryptcat -k {{password}} -l -p {{port}}`

- EN (no matching Chinese example): Connect to a certain port:

`cryptcat -k {{password}} {{ip_address}} {{port}}`

- EN (no matching Chinese example): Set a timeout [w]:

`cryptcat -k {{password}} -w {{timeout_in_seconds}} {{ip_address}} {{port}}`

- EN (no matching Chinese example): Scan [z] the open ports of a specified host:

`cryptcat -v -z {{ip_address}} {{port}}`

- EN (no matching Chinese example): Act as proxy and forward data from a local TCP port to the given remote host:

`cryptcat -k {{password}} -l -p {{local_port}} | cryptcat -k {{password}} {{hostname}} {{remote_port}}`

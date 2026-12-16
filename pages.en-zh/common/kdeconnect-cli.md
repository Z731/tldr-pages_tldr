# kdeconnect-cli

## English introduction

> KDE's Connect CLI.
> More information: <https://kdeconnect.kde.org>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): List all devices:

`kdeconnect-cli --list-devices`

- EN (no matching Chinese example): List available (paired and reachable) devices:

`kdeconnect-cli --list-available`

- EN (no matching Chinese example): Request pairing with a specific device, specifying its ID:

`kdeconnect-cli --pair --device {{device_id}}`

- EN (no matching Chinese example): Ring a device, specifying its name:

`kdeconnect-cli --ring --name "{{device_name}}"`

- EN (no matching Chinese example): Share an URL or file with a paired device, specifying its ID:

`kdeconnect-cli --share {{url|path/to/file}} --device {{device_id}}`

- EN (no matching Chinese example): Send an SMS with an optional attachment to a specific number:

`kdeconnect-cli --name "{{device_name}}" --send-sms "{{message}}" --destination {{phone_number}} --attachment {{path/to/file}}`

- EN (no matching Chinese example): Unlock a specific device:

`kdeconnect-cli --name "{{device_name}}" --unlock`

- EN (no matching Chinese example): Simulate a key press on a specific device:

`kdeconnect-cli --name "{{device_name}}" --send-keys {{key}}`

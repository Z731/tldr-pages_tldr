# mosquitto_passwd

## English introduction

> Manage password files for mosquitto.
> See also `mosquitto`, the MQTT server that this manages.
> More information: <https://mosquitto.org/man/mosquitto_passwd-1.html>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Add a new user to a password file (will prompt to enter the password):

`mosquitto_passwd {{path/to/password_file}} {{username}}`

- EN (no matching Chinese example): Create the password file if it doesn't already exist:

`mosquitto_passwd -c {{path/to/password_file}} {{username}}`

- EN (no matching Chinese example): Delete the specified username instead:

`mosquitto_passwd -D {{path/to/password_file}} {{username}}`

- EN (no matching Chinese example): Upgrade an old plain-text password file to a hashed password file:

`mosquitto_passwd -U {{path/to/password_file}}`

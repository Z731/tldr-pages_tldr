# loginctl

## English introduction

> Manage the systemd login manager.
> More information: <https://www.freedesktop.org/software/systemd/man/loginctl.html>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Print all current sessions:

`loginctl list-sessions`

- EN (no matching Chinese example): Print all properties of a specific session:

`loginctl show-session {{session_id}} --all`

- EN (no matching Chinese example): Print all properties of a specific user:

`loginctl show-user {{username}}`

- EN (no matching Chinese example): Print a specific property of a user:

`loginctl show-user {{username}} --property={{property_name}}`

- EN (no matching Chinese example): Execute a `loginctl` operation on a remote host:

`loginctl list-users -H {{hostname}}`

# pio team

## English introduction

> Manage PlatformIO teams.
> More information: <https://docs.platformio.org/en/latest/core/userguide/team/>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Create a new team with the specified description:

`pio team create --description {{description}} {{organization_name}}:{{team_name}}`

- EN (no matching Chinese example): Delete a team:

`pio team destroy {{organization_name}}:{{team_name}}`

- EN (no matching Chinese example): Add a new user to a team:

`pio team add {{organization_name}}:{{team_name}} {{username}}`

- EN (no matching Chinese example): Remove a user from a team:

`pio team remove {{organization_name}}:{{team_name}} {{username}}`

- EN (no matching Chinese example): List all teams that the user is part of and their members:

`pio team list`

- EN (no matching Chinese example): List all teams in an organization:

`pio team list {{organization_name}}`

- EN (no matching Chinese example): Rename a team:

`pio team update --name {{new_team_name}} {{organization_name}}:{{team_name}}`

- EN (no matching Chinese example): Change the description of a team:

`pio team update --description {{new_description}} {{organization_name}}:{{team_name}}`

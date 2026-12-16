# pio access

## English introduction

> Set the access level on published resources (packages) in the registry.
> More information: <https://docs.platformio.org/en/latest/core/userguide/access/>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Grant a user access to a resource:

`pio access grant {{guest|maintainer|admin}} {{username}} {{resource_urn}}`

- EN (no matching Chinese example): Remove a user's access to a resource:

`pio access revoke {{username}} {{resource_urn}}`

- EN (no matching Chinese example): Show all resources that a user or team has access to and the access level:

`pio access list {{username}}`

- EN (no matching Chinese example): Restrict access to a resource to specific users or team members:

`pio access private {{resource_urn}}`

- EN (no matching Chinese example): Allow all users access to a resource:

`pio access public {{resource_urn}}`

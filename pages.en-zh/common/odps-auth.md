# odps auth

## English introduction

> User authorities in ODPS (Open Data Processing Service).
> See also `odps`.
> More information: <https://www.alibabacloud.com/help/doc-detail/27971.htm>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Add a user to the current project:

`add user {{username}};`

- EN (no matching Chinese example): Grant a set of authorities to a user:

`grant {{action_list}} on {{object_type}} {{object_name}} to user {{username}};`

- EN (no matching Chinese example): Show authorities of a user:

`show grants for {{username}};`

- EN (no matching Chinese example): Create a user role:

`create role {{role_name}};`

- EN (no matching Chinese example): Grant a set of authorities to a role:

`grant {{action_list}} on {{object_type}} {{object_name}} to role {{role_name}};`

- EN (no matching Chinese example): Describe authorities of a role:

`desc role {{role_name}};`

- EN (no matching Chinese example): Grant a role to a user:

`grant {{role_name}} to {{username}};`

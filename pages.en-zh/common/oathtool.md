# oathtool

## English introduction

> OATH one-time password tool.
> More information: <https://www.nongnu.org/oath-toolkit/oathtool.1.html>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Generate TOTP token (behaves like Google Authenticator):

`oathtool --totp --base32 "{{secret}}"`

- EN (no matching Chinese example): Generate a TOTP token for a specific time:

`oathtool --totp --now "{{2004-02-29 16:21:42}}" --base32 "{{secret}}"`

- EN (no matching Chinese example): Validate a TOTP token:

`oathtool --totp --base32 "{{secret}}" "{{token}}"`

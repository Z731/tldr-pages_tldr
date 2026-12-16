# keychain

## English introduction

> Re-use ssh-agent and/or gpg-agent between logins.
> More information: <https://funtoo.org/Keychain>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Check for a running ssh-agent, and start one if needed:

`keychain`

- EN (no matching Chinese example): Also check for gpg-agent:

`keychain --agents "{{gpg,ssh}}"`

- EN (no matching Chinese example): List signatures of all active keys:

`keychain --list`

- EN (no matching Chinese example): List fingerprints of all active keys:

`keychain --list-fp`

- EN (no matching Chinese example): Add a timeout for identities added to the agent, in minutes:

`keychain --timeout {{minutes}}`

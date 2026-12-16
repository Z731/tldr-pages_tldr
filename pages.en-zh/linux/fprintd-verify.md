# fprintd-verify

## English introduction

> Verify fingerprints against the database.
> More information: <https://manned.org/fprintd-verify>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Verify all stored fingerprints for the current user:

`fprintd-verify`

- EN (no matching Chinese example): Verify a specific fingerprint for the current user:

`fprintd-verify --finger {{left-thumb|left-index-finger|left-middle-finger|left-ring-finger|left-little-finger|right-thumb|right-index-finger|right-middle-finger|right-ring-finger|right-little-finger}}`

- EN (no matching Chinese example): Verify fingerprints for a specific user:

`fprint-verify {{username}}`

- EN (no matching Chinese example): Verify a specific fingerprint for a specific user:

`fprintd-verify --finger {{finger_name}} {{username}}`

- EN (no matching Chinese example): Fail the process if a fingerprint doesn't match with ones stored in the database for the current user:

`fprint-verify --g-fatal-warnings`

- EN (no matching Chinese example): Display help:

`fprintd-verify --help`

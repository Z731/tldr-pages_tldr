# fprintd-enroll

## English introduction

> Enroll fingerprints into the database.
> More information: <https://manned.org/fprintd-enroll>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Enroll the right index finger for the current user:

`fprintd-enroll`

- EN (no matching Chinese example): Enroll a specific finger for the current user:

`fprintd-enroll --finger {{left-thumb|left-index-finger|left-middle-finger|left-ring-finger|left-little-finger|right-thumb|right-index-finger|right-middle-finger|right-ring-finger|right-little-finger}}`

- EN (no matching Chinese example): Enroll the right index finger for a specific user:

`fprintd-enroll {{username}}`

- EN (no matching Chinese example): Enroll a specific finger for a specific user:

`fprintd-enroll --finger {{finger_name}} {{username}}`

- EN (no matching Chinese example): Display help:

`fprintd-enroll --help`

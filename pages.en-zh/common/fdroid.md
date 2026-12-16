# fdroid

## English introduction

> F-Droid build tool.
> F-Droid is an installable catalog of FOSS (Free and Open Source Software) applications for the Android platform.
> More information: <https://f-droid.org/>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Build a specific app:

`fdroid build {{app_id}}`

- EN (no matching Chinese example): Build a specific app in a build server VM:

`fdroid build {{app_id}} --server`

- EN (no matching Chinese example): Publish the app to the local repository:

`fdroid publish {{app_id}}`

- EN (no matching Chinese example): Install the app on every connected device:

`fdroid install {{app_id}}`

- EN (no matching Chinese example): Check if the metadata is formatted correctly:

`fdroid lint --format {{app_id}}`

- EN (no matching Chinese example): Fix the formatting automatically (if possible):

`fdroid rewritemeta {{app_id}}`

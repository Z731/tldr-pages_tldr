# ern

## English introduction

> Electrode Native platform command line client.
> More information: <https://native.electrode.io/reference/index-6>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Create a new `ern` application (`MiniApp`):

`ern create-miniapp {{application_name}}`

- EN (no matching Chinese example): Run one or more `MiniApps` in the iOS / Android Runner application:

`ern run-{{ios|android}}`

- EN (no matching Chinese example): Create an Electrode Native container:

`ern create-container --miniapps {{/path/to/miniapp_directory}} --platform {{ios|android}}`

- EN (no matching Chinese example): Publish an Electrode Native container to a local Maven repository:

`ern publish-container --publisher {{maven}} --platform {{android}} --extra {{'{"groupId":"com.walmart.ern","artifactId":"quickstart"}'}}`

- EN (no matching Chinese example): Transform an iOS container into a pre-compiled binary framework:

`ern transform-container --platform {{ios}} --transformer {{xcframework}}`

- EN (no matching Chinese example): List all installed versions of Electrode Native:

`ern platform versions`

- EN (no matching Chinese example): Set a logging level:

`ern platform config set logLevel {{trace|debug}}`

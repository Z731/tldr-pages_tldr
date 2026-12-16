# steamcmd

## English introduction

> A command-line version of the Steam client.
> More information: <https://manned.org/steamcmd>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Install or update an application anonymously:

`steamcmd +login {{anonymous}} +app_update {{appid}} +quit`

- EN (no matching Chinese example): Install or update an application using the specified credentials:

`steamcmd +login {{username}} +app_update {{appid}} +quit`

- EN (no matching Chinese example): Install an application for a specific platform:

`steamcmd +@sSteamCmdForcePlatformType {{windows}} +login {{anonymous}} +app_update {{appid}} validate +quit`

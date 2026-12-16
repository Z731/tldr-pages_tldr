# electron-packager

## English introduction

> A tool used to build Electron app executables for Windows, Linux and macOS.
> Requires a valid package.json in the application directory.
> More information: <https://github.com/electron/electron-packager>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Package an application for the current architecture and platform:

`electron-packager "{{path/to/app}}" "{{app_name}}"`

- EN (no matching Chinese example): Package an application for all architectures and platforms:

`electron-packager "{{path/to/app}}" "{{app_name}}" --all`

- EN (no matching Chinese example): Package an application for 64-bit Linux:

`electron-packager "{{path/to/app}}" "{{app_name}}" --platform="{{linux}}" --arch="{{x64}}"`

- EN (no matching Chinese example): Package an application for ARM macOS:

`electron-packager "{{path/to/app}}" "{{app_name}}" --platform="{{darwin}}" --arch="{{arm64}}"`

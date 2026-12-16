# codesign

## English introduction

> Create and manipulate code signatures for macOS.
> More information: <https://www.unix.com/man-page/osx/1/codesign/>.

## 中文介绍

> 为 macOS 的应用程序签名。
> 更多信息：<https://www.unix.com/man-page/osx/1/codesign/>.

## Command examples

- EN: Sign an application with a certificate:

`codesign --sign "{{My Company Name}}" {{path/to/App.app}}`

- 中文：用证书签名：

`codesign -s "{{公司名称}}" {{路径 / 应用名.app}}`

- EN: Verify the certificate of an application:

`codesign --verify {{path/to/App.app}}`

- 中文：验证应用程序的签名：

`codesign -v {{路径 / 应用名.app}}`

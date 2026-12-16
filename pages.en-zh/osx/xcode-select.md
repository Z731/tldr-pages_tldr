# xcode-select

## English introduction

> Switch between different versions of Xcode and the included developer tools.
> Also used to update the path to Xcode if it is moved after installation.
> More information: <https://developer.apple.com/library/archive/technotes/tn2339/_index.html>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Install Xcode's command-line tools:

`xcode-select --install`

- EN (no matching Chinese example): Select a given path as the active developer directory:

`xcode-select --switch {{path/to/Xcode.app/Contents/Developer}}`

- EN (no matching Chinese example): Select a given Xcode instance and use its developer directory as the active one:

`xcode-select --switch {{path/to/Xcode.app}}`

- EN (no matching Chinese example): Print the currently selected developer directory:

`xcode-select --print-path`

- EN (no matching Chinese example): Discard any user-specified developer directory so that it will be found via the default search mechanism:

`sudo xcode-select --reset`

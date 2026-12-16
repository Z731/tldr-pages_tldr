# if

## English introduction

> Performs conditional processing in batch scripts.
> More information: <https://learn.microsoft.com/windows-server/administration/windows-commands/if>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Execute the specified commands if the condition is true:

`if {{condition}} ({{echo Condition is true}})`

- EN (no matching Chinese example): Execute the specified commands if the condition is false:

`if not {{condition}} ({{echo Condition is true}})`

- EN (no matching Chinese example): Execute the first specified commands if the condition is true otherwise execute the second specified commands:

`if {{condition}} ({{echo Condition is true}}) else ({{echo Condition is false}})`

- EN (no matching Chinese example): Check whether `%errorlevel%` is greater than or equal to the specified exit code:

`if errorlevel {{exit_code}} ({{echo Condition is true}})`

- EN (no matching Chinese example): Check whether two strings are equal:

`if %{{variable}}% == {{string}} ({{echo Condition is true}})`

- EN (no matching Chinese example): Check whether two strings are equal without respecting letter case:

`if /i %{{variable}}% == {{string}} ({{echo Condition is true}})`

- EN (no matching Chinese example): Check whether a file exist:

`if exist {{path/to/file}} ({{echo Condition is true}})`

# pageres

## English introduction

> Capture screenshots of websites in various resolutions.
> More information: <https://github.com/sindresorhus/pageres-cli>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Take multiple screenshots of multiple URLs at different resolutions:

`pageres {{https://example.com/}} {{https://example2.com/}} {{1366x768}} {{1600x900}}`

- EN (no matching Chinese example): Provide specific options for a URL, overriding global options:

`pageres [{{https://example.com/}} {{1366x768}} --no-crop] [{{https://example2.com/}} {{1024x768}}] --crop`

- EN (no matching Chinese example): Provide a custom filename template:

`pageres {{https://example.com/}} {{1024x768}} --filename={{'<%= date %> - <%= url %>'}}`

- EN (no matching Chinese example): Capture a specific element on a page:

`pageres {{https://example.com/}} {{1366x768}} --selector='{{.page-header}}'`

- EN (no matching Chinese example): Hide a specific element:

`pageres {{https://example.com/}} {{1366x768}} --hide='{{.page-header}}'`

- EN (no matching Chinese example): Capture a screenshot of a local file:

`pageres {{local_file_path.html}} {{1366x768}}`

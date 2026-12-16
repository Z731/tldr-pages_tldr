# chromium

## English introduction

> Open-source web browser principally developed and maintained by Google.
> More information: <https://www.chromium.org/developers/how-tos/run-chromium-with-flags/>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Open a specific URL or file:

`chromium {{https://example.com|path/to/file.html}}`

- EN (no matching Chinese example): Open in incognito mode:

`chromium --incognito {{example.com}}`

- EN (no matching Chinese example): Open in a new window:

`chromium --new-window {{example.com}}`

- EN (no matching Chinese example): Open in application mode (without toolbars, URL bar, buttons, etc.):

`chromium --app={{https://example.com}}`

- EN (no matching Chinese example): Use a proxy server:

`chromium --proxy-server="{{socks5://hostname:66}}" {{example.com}}`

- EN (no matching Chinese example): Open with a custom profile directory:

`chromium --user-data-dir={{path/to/directory}}`

- EN (no matching Chinese example): Open without CORS validation (useful to test an API):

`chromium --user-data-dir={{path/to/directory}} --disable-web-security`

- EN (no matching Chinese example): Open with a DevTools window for each tab opened:

`chromium --auto-open-devtools-for-tabs`

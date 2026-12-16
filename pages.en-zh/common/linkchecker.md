# linkchecker

## English introduction

> Command-line client to check HTML documents and websites for broken links.
> More information: <https://linkchecker.github.io/linkchecker/>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Find broken links on https://example.com/:

`linkchecker {{https://example.com/}}`

- EN (no matching Chinese example): Also check URLs that point to external domains:

`linkchecker --check-extern {{https://example.com/}}`

- EN (no matching Chinese example): Ignore URLs that match a specific regular expression:

`linkchecker --ignore-url {{regular_expression}} {{https://example.com/}}`

- EN (no matching Chinese example): Output results to a CSV file:

`linkchecker --file-output {{csv}}/{{path/to/file}} {{https://example.com/}}`

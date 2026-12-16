# http

## English introduction

> HTTPie: HTTP client, aims to be easier to use than cURL.
> More information: <https://httpie.org>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Download a URL to a file:

`http --download {{example.org}}`

- EN (no matching Chinese example): Send form-encoded data:

`http --form {{example.org}} {{name='bob'}} {{profile_picture@'bob.png'}}`

- EN (no matching Chinese example): Send JSON object:

`http {{example.org}} {{name='bob'}}`

- EN (no matching Chinese example): Specify an HTTP method:

`http {{HEAD}} {{example.org}}`

- EN (no matching Chinese example): Include an extra header:

`http {{example.org}} {{X-MyHeader:123}}`

- EN (no matching Chinese example): Pass a username and password for server authentication:

`http --auth {{username:password}} {{example.org}}`

- EN (no matching Chinese example): Specify raw request body via `stdin`:

`cat {{data.txt}} | http PUT {{example.org}}`

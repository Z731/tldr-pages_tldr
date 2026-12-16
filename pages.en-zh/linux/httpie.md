# httpie

## English introduction

> A user friendly command-line HTTP tool.
> More information: <https://github.com/httpie/httpie>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Send a GET request (default method with no request data):

`http {{https://example.com}}`

- EN (no matching Chinese example): Send a POST request (default method with request data):

`http {{https://example.com}} {{hello=World}}`

- EN (no matching Chinese example): Send a POST request with redirected input:

`http {{https://example.com}} < {{file.json}}`

- EN (no matching Chinese example): Send a PUT request with a given JSON body:

`http PUT {{https://example.com/todos/7}} {{hello=world}}`

- EN (no matching Chinese example): Send a DELETE request with a given request header:

`http DELETE {{https://example.com/todos/7}} {{API-Key:foo}}`

- EN (no matching Chinese example): Show the whole HTTP exchange (both request and response):

`http -v {{https://example.com}}`

- EN (no matching Chinese example): Download a file:

`http --download {{https://example.com}}`

- EN (no matching Chinese example): Follow redirects and show intermediary requests and responses:

`http --follow --all {{https://example.com}}`

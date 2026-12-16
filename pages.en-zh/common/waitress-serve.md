# waitress-serve

## English introduction

> Pure Python WSGI HTTP Server.
> More information: <https://docs.pylonsproject.org/projects/waitress/en/latest/runner.html>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Run a Python web app:

`waitress-serve {{import.path:wsgi_func}}`

- EN (no matching Chinese example): Listen on port 8080 on localhost:

`waitress-serve --listen={{localhost}}:{{8080}} {{import.path:wsgi_func}}`

- EN (no matching Chinese example): Start waitress on a Unix socket:

`waitress-serve --unix-socket={{path/to/socket}} {{import.path:wsgi_func}}`

- EN (no matching Chinese example): Use 4 threads to process requests:

`waitress-serve --threads={{4}} {{import.path:wsgifunc}}`

- EN (no matching Chinese example): Call a factory method that returns a WSGI object:

`waitress-serve --call {{import.path.wsgi_factory}}`

- EN (no matching Chinese example): Set the URL scheme to HTTPS:

`waitress-serve --url-scheme={{https}} {{import.path:wsgi_func}}`

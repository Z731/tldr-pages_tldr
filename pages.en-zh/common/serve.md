# serve

## English introduction

> Static file serving and directory listing.
> More information: <https://github.com/vercel/serve>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Start an HTTP server listening on the default port to serve the current directory:

`serve`

- EN (no matching Chinese example): Start an HTTP server on a specific [p]ort to serve a specific directory:

`serve -p {{port}} {{path/to/directory}}`

- EN (no matching Chinese example): Start an HTTP server with CORS enabled by including the `Access-Control-Allow-Origin: *` header in all responses:

`serve --cors`

- EN (no matching Chinese example): Start an HTTP server on the default port rewriting all not-found requests to the `index.html` file:

`serve --single`

- EN (no matching Chinese example): Start an HTTPS server on the default port using the specified certificate:

`serve --ssl-cert {{path/to/cert.pem}} --ssl-key {{path/to/key.pem}}`

- EN (no matching Chinese example): Start an HTTP server on the default port using a specific configuration file:

`serve --config {{path/to/serve.json}}`

- EN (no matching Chinese example): Display help:

`serve --help`

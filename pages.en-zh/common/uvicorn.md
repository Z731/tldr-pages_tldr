# uvicorn

## English introduction

> Python ASGI HTTP Server, for asynchronous projects.
> More information: <https://www.uvicorn.org/>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Run Python web app:

`uvicorn {{import.path:app_object}}`

- EN (no matching Chinese example): Listen on port 8080 on localhost:

`uvicorn --host {{localhost}} --port {{8080}} {{import.path:app_object}}`

- EN (no matching Chinese example): Turn on live reload:

`uvicorn --reload {{import.path:app_object}}`

- EN (no matching Chinese example): Use 4 worker processes for handling requests:

`uvicorn --workers {{4}} {{import.path:app_object}}`

- EN (no matching Chinese example): Run app over HTTPS:

`uvicorn --ssl-certfile {{cert.pem}} --ssl-keyfile {{key.pem}} {{import.path:app_object}}`

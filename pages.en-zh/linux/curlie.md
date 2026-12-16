# curlie

## English introduction

> Curlie is a frontend to curl that adds the ease of use of httpie.
> More information: <https://github.com/rs/curlie>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Send a GET request:

`curlie {{httpbin.org/get}}`

- EN (no matching Chinese example): Send a POST request:

`curlie post {{httpbin.org/post}} {{name=john}} {{age:=25}}`

- EN (no matching Chinese example): Send a GET request with query parameters (e.g. `first_param=5&second_param=true`):

`curlie get {{httpbin.org/get}} {{first_param==5}} {{second_param==true}}`

- EN (no matching Chinese example): Send a GET request with a custom header:

`curlie get {{httpbin.org/get}} {{header-name:header-value}}`

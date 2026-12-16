# swagger-codegen

## English introduction

> Generate code and documentation for your REST api from a OpenAPI/swagger definition.
> More information: <https://github.com/swagger-api/swagger-codegen>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Generate documentation and code from an OpenAPI/swagger file:

`swagger-codegen generate -i {{swagger_file}} -l {{language}}`

- EN (no matching Chinese example): Generate Java code using the library retrofit2 and the option useRxJava2:

`swagger-codegen generate -i {{https://petstore.swagger.io/v2/swagger.json}} -l {{java}} --library {{retrofit2}} -D{{useRxJava2}}={{true}}`

- EN (no matching Chinese example): List available languages:

`swagger-codegen langs`

- EN (no matching Chinese example): Display help options for the generate command:

`swagger-codegen help {{generate}}`

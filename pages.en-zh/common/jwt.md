# jwt

## English introduction

> A command-line tool to work with JSON Web Tokens (JWTs).
> Encryption algorithms available are HS256, HS384, HS512, RS256, RS384, RS512, ES256, ES384.
> More information: <https://github.com/mike-engel/jwt-cli>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Decode a JWT:

`jwt decode {{jwt_string}}`

- EN (no matching Chinese example): Decode a JWT as a JSON string:

`jwt decode -j {{jwt_string}}`

- EN (no matching Chinese example): Encode a JSON string to a JWT:

`jwt encode --alg {{HS256}} --secret {{1234567890}} '{{json_string}}'`

- EN (no matching Chinese example): Encode key pair payload to JWT:

`jwt encode --alg {{HS256}} --secret {{1234567890}} -P key=value`

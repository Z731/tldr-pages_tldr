# Invoke-WebRequest

## English introduction

> Performs a HTTP/HTTPS request to the Web.
> This command can only be used through PowerShell.
> More information: <https://learn.microsoft.com/powershell/module/microsoft.powershell.utility/invoke-webrequest>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Download the contents of a URL to a file:

`Invoke-WebRequest {{https://example.com}} -OutFile {{filename}}`

- EN (no matching Chinese example): Send form-encoded data (POST request of type `application/x-www-form-urlencoded`):

`Invoke-WebRequest -Method Post -Body @{ name='bob' } {{https://example.com/form}}`

- EN (no matching Chinese example): Send a request with an extra header, using a custom HTTP method:

`Invoke-WebRequest -Headers {{@{ X-My-Header = '123' }}} -Method {{PUT}} {{https://example.com}}`

- EN (no matching Chinese example): Send data in JSON format, specifying the appropriate content-type header:

`Invoke-WebRequest -Body {{'{"name":"bob"}'}}  -ContentType 'application/json' {{https://example.com/users/1234}}`

- EN (no matching Chinese example): Pass a username and password for server authentication:

`Invoke-WebRequest -Headers @{ Authorization = "Basic "+ [System.Convert]::ToBase64String([System.Text.Encoding]::ASCII.GetBytes("myusername:mypassword")) } {{https://example.com}}`

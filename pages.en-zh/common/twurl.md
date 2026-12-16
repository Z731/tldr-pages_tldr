# twurl

## English introduction

> Curl-like command but tailored specifically for the Twitter API.
> More information: <https://github.com/twitter/twurl>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Authorize `twurl` to access a Twitter account:

`twurl authorize --consumer-key {{twitter_api_key}} --consumer-secret {{twitter_api_secret}}`

- EN (no matching Chinese example): Make a GET request to an API endpoint:

`twurl -X GET {{twitter_api_endpoint}}`

- EN (no matching Chinese example): Make a POST request to an API endpoint:

`twurl -X POST -d '{{endpoint_params}}' {{twitter_api_endpoint}}`

- EN (no matching Chinese example): Upload media to Twitter:

`twurl -H "{{twitter_upload_url}}" -X POST "{{twitter_upload_endpoint}}" --file "{{path/to/media.jpg}}" --file-field "media"`

- EN (no matching Chinese example): Access a different Twitter API host:

`twurl -H {{twitter_api_url}} -X GET {{twitter_api_endpoint}}`

- EN (no matching Chinese example): Create an alias for a requested resource:

`twurl alias {{alias_name}} {{resource}}`

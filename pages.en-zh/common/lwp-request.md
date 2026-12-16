# lwp-request

## English introduction

> Simple command-line HTTP client.
> Built with libwww-perl.
> More information: <https://metacpan.org/pod/lwp-request>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Make a simple GET request:

`lwp-request -m GET {{https://example.com/some/path}}`

- EN (no matching Chinese example): Upload a file with a POST request:

`lwp-request -m POST {{https://example.com/some/path}} < {{path/to/file}}`

- EN (no matching Chinese example): Make a request with a custom user agent:

`lwp-request -H 'User-Agent: {{user_agent}} -m {{METHOD}} {{https://example.com/some/path}}`

- EN (no matching Chinese example): Make a request with HTTP authentication:

`lwp-request -C {{username}}:{{password}} -m {{METHOD}} {{https://example.com/some/path}}`

- EN (no matching Chinese example): Make a request and print request headers:

`lwp-request -U -m {{METHOD}} {{https://example.com/some/path}}`

- EN (no matching Chinese example): Make a request and print response headers and status chain:

`lwp-request -E -m {{METHOD}} {{https://example.com/some/path}}`

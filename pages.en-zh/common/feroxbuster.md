# feroxbuster

## English introduction

> Simple, fast, recursive content discovery tool written in Rust.
> Used to brute-force hidden paths on web servers and more.
> More information: <https://epi052.github.io/feroxbuster-docs/docs/>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Discover specific directories and files that match in the wordlist with extensions and 100 threads and a random user-agent:

`feroxbuster --url "{{https://example.com}}" --wordlist {{path/to/file}} --threads {{100}} --extensions "{{php,txt}}" --random-agent`

- EN (no matching Chinese example): Enumerate directories without recursion through a specific proxy:

`feroxbuster --url "{{https://example.com}}" --wordlist {{path/to/file}} --no-recursion --proxy "{{https://127.0.0.1:8080}}"`

- EN (no matching Chinese example): Find links in webpages:

`feroxbuster --url "{{https://example.com}}" --extract-links`

- EN (no matching Chinese example): Filter by a specific status code and a number of chars:

`feroxbuster --url "{{https://example.com}}" --filter-status {{301}} --filter-size {{4092}}`

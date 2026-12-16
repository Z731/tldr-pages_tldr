# wpscan

## English introduction

> WordPress vulnerability scanner.
> More information: <https://github.com/wpscanteam/wpscan>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Update the vulnerability database:

`wpscan --update`

- EN (no matching Chinese example): Scan a WordPress website:

`wpscan --url {{url}}`

- EN (no matching Chinese example): Scan a WordPress website, using random user agents and passive detection:

`wpscan --url {{url}} --stealthy`

- EN (no matching Chinese example): Scan a WordPress website, checking for vulnerable plugins and specifying the path to the `wp-content` directory:

`wpscan --url {{url}} --enumerate {{vp}} --wp-content-dir {{remote/path/to/wp-content}}`

- EN (no matching Chinese example): Scan a WordPress website through a proxy:

`wpscan --url {{url}} --proxy {{protocol://ip:port}} --proxy-auth {{username:password}}`

- EN (no matching Chinese example): Perform user identifiers enumeration on a WordPress website:

`wpscan --url {{url}} --enumerate {{u}}`

- EN (no matching Chinese example): Execute a password guessing attack on a WordPress website:

`wpscan --url {{url}} --usernames {{username|path/to/usernames.txt}} --passwords {{path/to/passwords.txt}} threads {{20}}`

- EN (no matching Chinese example): Scan a WordPress website, collecting vulnerability data from the WPVulnDB (https://wpvulndb.com/):

`wpscan --url {{url}} --api-token {{token}}`

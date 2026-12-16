# sqlmap

## English introduction

> Detect and exploit SQL injection flaws.
> More information: <https://sqlmap.org>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Run sqlmap against a single target URL:

`python sqlmap.py -u "{{https://www.target.com/vuln.php?id=1}}"`

- EN (no matching Chinese example): Send data in a POST request (`--data` implies POST request):

`python sqlmap.py -u "{{https://www.target.com/vuln.php}}" --data="{{id=1}}"`

- EN (no matching Chinese example): Change the parameter delimiter (& is the default):

`python sqlmap.py -u "{{https://www.target.com/vuln.php}}" --data="{{query=foobar;id=1}}" --param-del="{{;}}"`

- EN (no matching Chinese example): Select a random `User-Agent` from `./txt/user-agents.txt` and use it:

`python sqlmap.py -u "{{https://www.target.com/vuln.php}}" --random-agent`

- EN (no matching Chinese example): Provide user credentials for HTTP protocol authentication:

`python sqlmap.py -u "{{https://www.target.com/vuln.php}}" --auth-type {{Basic}} --auth-cred "{{testuser:testpass}}"`

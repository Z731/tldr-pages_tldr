# pup

## English introduction

> Command-line HTML parsing tool.
> More information: <https://github.com/ericchiang/pup>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Transform a raw HTML file into a cleaned, indented, and colored format:

`cat {{index.html}} | pup --color`

- EN (no matching Chinese example): Filter HTML by element tag name:

`cat {{index.html}} | pup '{{tag}}'`

- EN (no matching Chinese example): Filter HTML by id:

`cat {{index.html}} | pup '{{div#id}}'`

- EN (no matching Chinese example): Filter HTML by attribute value:

`cat {{index.html}} | pup '{{input[type="text"]}}'`

- EN (no matching Chinese example): Print all text from the filtered HTML elements and their children:

`cat {{index.html}} | pup '{{div}} text{}'`

- EN (no matching Chinese example): Print HTML as JSON:

`cat {{index.html}} | pup '{{div}} json{}'`

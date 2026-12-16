# surfraw

## English introduction

> CLI to query a variety of web search engines.
> Consists of a collection of elvi, each of which knows how to search a specific website.
> More information: <https://surfraw.org>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Display the list of supported website search scripts (elvi):

`surfraw -elvi`

- EN (no matching Chinese example): Open the elvi's results page for a specific search in the browser:

`surfraw {{elvi}} "{{search_terms}}"`

- EN (no matching Chinese example): Display an elvi description and its specific options:

`surfraw {{elvi}} -local-help`

- EN (no matching Chinese example): Search using an elvi with specific options and open the results page in the browser:

`surfraw {{elvi}} {{elvi_options}} "{{search_terms}}"`

- EN (no matching Chinese example): Display the URL to the elvi's results page for a specific search:

`surfraw -print {{elvi}} "{{search_terms}}"`

- EN (no matching Chinese example): Search using the alias:

`sr {{elvi}} "{{search_terms}}"`

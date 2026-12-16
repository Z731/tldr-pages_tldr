# gh api

## English introduction

> Makes authenticated HTTP requests to the GitHub API and prints the response.
> More information: <https://cli.github.com/manual/gh_api>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Display the subcommand help:

`gh api --help`

- EN (no matching Chinese example): Display the releases for the current repository in JSON format:

`gh api repos/:owner/:repo/releases`

- EN (no matching Chinese example): Create a reaction for a specific issue:

`gh api --header {{Accept:application/vnd.github.squirrel-girl-preview+json}} --raw-field '{{content=+1}}' {{repos/:owner/:repo/issues/123/reactions}}`

- EN (no matching Chinese example): Display the result of a GraphQL query in JSON format:

`gh api graphql --field {{name=':repo'}} --raw-field '{{query}}'`

- EN (no matching Chinese example): Send a request using a custom HTTP method:

`gh api --method {{POST}} {{endpoint}}`

- EN (no matching Chinese example): Include the HTTP response headers in the output:

`gh api --include {{endpoint}}`

- EN (no matching Chinese example): Do not print the response body:

`gh api --silent {{endpoint}}`

- EN (no matching Chinese example): Send a request to a specific GitHub Enterprise Server:

`gh api --hostname {{github.example.com}} {{endpoint}}`

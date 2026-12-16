# dokku

## English introduction

> Docker powered mini-Heroku (PaaS).
> Easily deploy multiple apps to your server in different languages using a single `git-push` command.
> More information: <https://github.com/dokku/dokku>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): List running apps:

`dokku apps`

- EN (no matching Chinese example): Create an app:

`dokku apps:create {{app_name}}`

- EN (no matching Chinese example): Remove an app:

`dokku apps:destroy {{app_name}}`

- EN (no matching Chinese example): Install plugin:

`dokku plugin:install {{full_repo_url}}`

- EN (no matching Chinese example): Link database to an app:

`dokku {{db}}:link {{db_name}} {{app_name}}`

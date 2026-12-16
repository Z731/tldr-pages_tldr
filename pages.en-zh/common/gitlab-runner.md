# gitlab-runner

## English introduction

> CLI tool for managing GitLab runners.
> More information: <https://docs.gitlab.com/runner/>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Register a runner:

`sudo gitlab-runner register --url {{https://gitlab.example.com}} --registration-token {{token}} --name {{name}}`

- EN (no matching Chinese example): Register a runner with a Docker executor:

`sudo gitlab-runner register --url {{https://gitlab.example.com}} --registration-token {{token}} --name {{name}} --executor {{docker}}`

- EN (no matching Chinese example): Unregister a runner:

`sudo gitlab-runner unregister --name {{name}}`

- EN (no matching Chinese example): Display the status of the runner service:

`sudo gitlab-runner status`

- EN (no matching Chinese example): Restart the runner service:

`sudo gitlab-runner restart`

- EN (no matching Chinese example): Check if the registered runners can connect to GitLab:

`sudo gitlab-runner verify`

# pipx

## English introduction

> Install and run python applications in isolated environments.
> More information: <https://github.com/pypa/pipx>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Run an app in a temporary virtual environment:

`pipx run {{pycowsay}} {{moo}}`

- EN (no matching Chinese example): Install a package in a virtual environment and add entry points to path:

`pipx install {{package}}`

- EN (no matching Chinese example): List installed packages:

`pipx list`

- EN (no matching Chinese example): Run an app in a temporary virtual environment with a package name different from the executable:

`pipx run --spec {{httpx-cli}} {{httpx}} {{https://www.github.com}}`

- EN (no matching Chinese example): Inject dependencies into an existing virtual environment:

`pipx inject {{package}} {{dependency1 dependency2 ...}}`

- EN (no matching Chinese example): Install a package in a virtual environment with pip arguments:

`pipx install --pip-args='{{pip-args}}' {{package}}`

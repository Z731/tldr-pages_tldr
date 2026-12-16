# poetry

## English introduction

> Manage Python packages and dependencies.
> More information: <https://python-poetry.org/docs/cli/>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Create a new Poetry project in the directory with a specific name:

`poetry new {{project_name}}`

- EN (no matching Chinese example): Install a dependency and its subdependencies:

`poetry add {{dependency}}`

- EN (no matching Chinese example): Install a development dependency and its subdependencies:

`poetry add --group dev {{dependency}}`

- EN (no matching Chinese example): Interactively initialize the current directory as a new Poetry project:

`poetry init`

- EN (no matching Chinese example): Get the latest version of all dependencies and update `poetry.lock`:

`poetry update`

- EN (no matching Chinese example): Execute a command inside the project's virtual environment:

`poetry run {{command}}`

- EN (no matching Chinese example): Bump the minor version of the project in `pyproject.toml`:

`poetry version minor`

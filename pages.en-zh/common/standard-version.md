# standard-version

## English introduction

> Automate versioning and changelog generation, with SemVer and Conventional Commits.
> More information: <https://github.com/conventional-changelog/standard-version>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Update the changelog file and tag a release:

`standard-version`

- EN (no matching Chinese example): Tag a release without bumping the version:

`standard-version --first-release`

- EN (no matching Chinese example): Update the changelog and tag an alpha release:

`standard-version --prerelease alpha`

- EN (no matching Chinese example): Update the changelog and tag a specific release type:

`standard-version --release-as {{major|minor|patch}}`

- EN (no matching Chinese example): Tag a release, preventing hooks from being verified during the commit step:

`standard-version --no-verify`

- EN (no matching Chinese example): Tag a release committing all staged changes, not just files affected by `standard-version`:

`standard-version --commit-all`

- EN (no matching Chinese example): Update a specific changelog file and tag a release:

`standard-version --infile {{path/to/file.md}}`

- EN (no matching Chinese example): Display the release that would be performed without performing them:

`standard-version --dry-run`

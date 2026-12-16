# satis

## English introduction

> The command-line utility for the Satis static Composer repository.
> More information: <https://github.com/composer/satis>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Initialize a Satis configuration:

`satis init {{satis.json}}`

- EN (no matching Chinese example): Add a VCS repository to the Satis configuration:

`satis add {{repository_url}}`

- EN (no matching Chinese example): Build the static output from the configuration:

`satis build {{satis.json}} {{path/to/output_directory}}`

- EN (no matching Chinese example): Build the static output by updating only the specified repository:

`satis build --repository-url {{repository_url}} {{satis.json}} {{path/to/output_directory}}`

- EN (no matching Chinese example): Remove useless archive files:

`satis purge {{satis.json}} {{path/to/output_directory}}`

# infection

## English introduction

> A mutation testing framework for PHP.
> More information: <https://infection.github.io>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Analyze code using the configuration file (or create one if it does not exist):

`infection`

- EN (no matching Chinese example): Use a specific number of threads:

`infection --threads {{number_of_threads}}`

- EN (no matching Chinese example): Specify a minimum Mutation Score Indicator (MSI):

`infection --min-msi {{percentage}}`

- EN (no matching Chinese example): Specify a minimum covered code MSI:

`infection --min-covered-msi {{percentage}}`

- EN (no matching Chinese example): Use a specific test framework (defaults to PHPUnit):

`infection --test-framework {{phpunit|phpspec}}`

- EN (no matching Chinese example): Only mutate lines of code that are covered by tests:

`infection --only-covered`

- EN (no matching Chinese example): Display the mutation code that has been applied:

`infection --show-mutations`

- EN (no matching Chinese example): Specify the log verbosity:

`infection --log-verbosity {{default|all|none}}`

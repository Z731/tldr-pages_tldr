# licensor

## English introduction

> Write licenses to `stdout`.
> More information: <https://github.com/raftario/licensor>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Write the MIT license to a file named `LICENSE`:

`licensor {{MIT}} > {{LICENSE}}`

- EN (no matching Chinese example): Write the MIT license with a [p]laceholder copyright notice to a file named `LICENSE`:

`licensor -p {{MIT}} > {{LICENSE}}`

- EN (no matching Chinese example): Specify a copyright holder named Bobby Tables:

`licensor {{MIT}} {{"Bobby Tables"}} > {{LICENSE}}`

- EN (no matching Chinese example): Specify licence exceptions with a WITH expression:

`licensor "{{Apache-2.0 WITH LLVM-exception}}" > {{LICENSE}}`

- EN (no matching Chinese example): List all available licenses:

`licensor --licenses`

- EN (no matching Chinese example): List all available exceptions:

`licensor --exceptions`

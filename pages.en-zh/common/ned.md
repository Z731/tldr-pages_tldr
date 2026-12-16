# ned

## English introduction

> Is like `grep` but with powerful replace capabilities.
> Unlike `sed`, as it isn't restricted to line oriented editing.
> More information: <https://github.com/nevdelap/ned>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Recursively search starting in the current directory, ignoring case:

`ned --ignore-case --recursive '{{^[dl]og}}' {{.}}`

- EN (no matching Chinese example): Search always showing colored output:

`ned --colors '{{^[dl]og}}' {{.}}`

- EN (no matching Chinese example): Search never showing colored output:

`ned --colors=never '{{^[dl]og}}' {{.}}`

- EN (no matching Chinese example): Search ignoring certain files:

`ned --recursive --exclude '{{*.htm}}' '{{^[dl]og}}' {{.}}`

- EN (no matching Chinese example): Simple replace:

`ned '{{dog}}' --replace '{{cat}}' {{.}}`

- EN (no matching Chinese example): Replace using numbered group references:

`ned '{{the ([a-z]+) dog and the ([a-z]+) dog}}' --replace '{{the $2 dog and the $1 dog}}' {{.}}`

- EN (no matching Chinese example): Replace changing case:

`ned '{{([a-z]+) dog}}' --case-replacements --replace '{{\U$1\E! dog}}' --stdout {{.}}`

- EN (no matching Chinese example): Preview results of a find and replace without updating the target files:

`ned '{{^[sb]ad}}' --replace '{{happy}}' --stdout {{.}}`

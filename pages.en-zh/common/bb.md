# bb

## English introduction

> Native Clojure interpreter for scripting.
> More information: <https://book.babashka.org/#usage>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): [e]valuate an expression:

`bb -e "(+ 1 2 3)"`

- EN (no matching Chinese example): Evaluate a script [f]ile:

`bb -f {{path/to/script.clj}}`

- EN (no matching Chinese example): Bind input to a sequence of lines from stdin:

`printf "first\nsecond" | bb -i "(map clojure.string/capitalize *input*)"`

- EN (no matching Chinese example): Bind input to a sequence of EDN(Extensible Data Notation) values from stdin:

`echo "{:key 'val}" | bb -I "(:key (first *input*))"`

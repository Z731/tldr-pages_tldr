# mk

## English introduction

> Task runner for targets described in Mkfile.
> Mostly used to control the compilation of an executable from source code.
> More information: <https://doc.cat-v.org/plan_9/4th_edition/papers/mk>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Call the first target specified in the Mkfile (usually named "all"):

`mk`

- EN (no matching Chinese example): Call a specific target:

`mk {{target}}`

- EN (no matching Chinese example): Call a specific target, executing 4 jobs at a time in parallel:

`NPROC=4 mk {{target}}`

- EN (no matching Chinese example): Force mking of a target, even if source files are unchanged:

`mk -w{{target}} {{target}}`

- EN (no matching Chinese example): Assume all targets to be out of date. Thus, update `target` and all of its dependencies:

`mk -a {{target}}`

- EN (no matching Chinese example): Keep going as far as possible on error:

`mk -k`

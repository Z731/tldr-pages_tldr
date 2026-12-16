# jdeps

## English introduction

> Java class dependency analyzer.
> More information: <https://docs.oracle.com/en/java/javase/18/docs/specs/man/jdeps.html>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Analyze the dependencies of a `.jar` or `.class` file:

`jdeps {{path/to/filename.class}}`

- EN (no matching Chinese example): Print a summary of all dependencies of a specific `.jar` file:

`jdeps {{path/to/filename.jar}} -summary`

- EN (no matching Chinese example): Print all class-level dependencies of a `.jar` file:

`jdeps {{path/to/filename.jar}} -verbose`

- EN (no matching Chinese example): Output the results of the analysis in a DOT file into a specific directory:

`jdeps {{path/to/filename.jar}} -dotoutput {{path/to/directory}}`

- EN (no matching Chinese example): Display help:

`jdeps --help`

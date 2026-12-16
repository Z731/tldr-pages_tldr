# phing

## English introduction

> A PHP build tool based on Apache Ant.
> More information: <https://www.phing.info>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Perform the default task in the `build.xml` file:

`phing`

- EN (no matching Chinese example): Initialize a new build file:

`phing -i {{path/to/build.xml}}`

- EN (no matching Chinese example): Perform a specific task:

`phing {{task_name}}`

- EN (no matching Chinese example): Specify a custom build file path:

`phing -f {{path/to/build.xml}} {{task_name}}`

- EN (no matching Chinese example): Specify a log file to output to:

`phing -b {{path/to/log_file}} {{task_name}}`

- EN (no matching Chinese example): Specify custom properties to use in the build:

`phing -D{{property}}={{value}} {{task_name}}`

- EN (no matching Chinese example): Specify a custom listener class:

`phing -listener {{class_name}} {{task_name}}`

- EN (no matching Chinese example): Build using verbose output:

`phing -verbose {{task_name}}`

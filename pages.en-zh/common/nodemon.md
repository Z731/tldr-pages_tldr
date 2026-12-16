# nodemon

## English introduction

> Watch files and automatically restart a node application when changes are detected.
> More information: <https://nodemon.io>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Execute the specified file and watch a specific file for changes:

`nodemon {{path/to/file.js}}`

- EN (no matching Chinese example): Manually restart nodemon (note nodemon must already be active for this to work):

`rs`

- EN (no matching Chinese example): Ignore specific files:

`nodemon --ignore {{path/to/file_or_directory}}`

- EN (no matching Chinese example): Pass arguments to the node application:

`nodemon {{path/to/file.js}} {{arguments}}`

- EN (no matching Chinese example): Pass arguments to node itself if they're not nodemon arguments already (e.g. `--inspect`):

`nodemon {{arguments}} {{path/to/file.js}}`

- EN (no matching Chinese example): Run an arbitrary non-node script:

`nodemon --exec "{{command_to_run_script}} {{options}}" {{path/to/script}}`

- EN (no matching Chinese example): Run a Python script:

`nodemon --exec "python {{options}}" {{path/to/file.py}}`

# blackfire

## English introduction

> A command-line profiling tool for PHP.
> More information: <https://blackfire.io>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Initialize and configure the Blackfire client:

`blackfire config`

- EN (no matching Chinese example): Launch the Blackfire agent:

`blackfire agent`

- EN (no matching Chinese example): Launch the Blackfire agent on a specific socket:

`blackfire agent --socket="{{tcp://127.0.0.1:8307}}"`

- EN (no matching Chinese example): Run the profiler on a specific program:

`blackfire run {{php path/to/file.php}}`

- EN (no matching Chinese example): Run the profiler and collect 10 samples:

`blackfire --samples={{10}} run {{php path/to/file.php}}`

- EN (no matching Chinese example): Run the profiler and output results as JSON:

`blackfire --json run {{php path/to/file.php}}`

- EN (no matching Chinese example): Upload a profiler file to the Blackfire web service:

`blackfire upload {{path/to/file}}`

- EN (no matching Chinese example): View the status of profiles on the Blackfire web service:

`blackfire status`

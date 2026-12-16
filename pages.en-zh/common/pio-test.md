# pio test

## English introduction

> Run local tests on a PlatformIO project.
> More information: <https://docs.platformio.org/en/latest/core/userguide/cmd_test.html>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Run all tests in all environments of the current PlatformIO project:

`pio test`

- EN (no matching Chinese example): Test only specific environments:

`pio test --environment {{environment1}} --environment {{environment2}}`

- EN (no matching Chinese example): Run only tests whose name matches a specific glob pattern:

`pio test --filter "{{pattern}}"`

- EN (no matching Chinese example): Ignore tests whose name matches a specific glob pattern:

`pio test --ignore "{{pattern}}"`

- EN (no matching Chinese example): Specify a port for firmware uploading:

`pio test --upload-port {{upload_port}}`

- EN (no matching Chinese example): Specify a custom configuration file for running the tests:

`pio test --project-conf {{path/to/platformio.ini}}`

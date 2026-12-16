# mt

## English introduction

> Control magnetic tape drive operation (commonly LTO tape).
> More information: <https://manned.org/mt>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Check the status of a tape drive:

`mt -f {{/dev/nstX}} status`

- EN (no matching Chinese example): Rewind the tape to beginning:

`mt -f {{/dev/nstX}} rewind`

- EN (no matching Chinese example): Move forward a given files, then position the tape on first block of next file:

`mt -f {{/dev/nstX}} fsf {{count}}`

- EN (no matching Chinese example): Rewind the tape, then position the tape at beginning of the given file:

`mt -f {{/dev/nstX}} asf {{count}}`

- EN (no matching Chinese example): Position the tape at the end of valid data:

`mt -f {{/dev/nstX}} eod`

- EN (no matching Chinese example): Rewind the tape and unload/eject it:

`mt -f {{/dev/nstX}} eject`

- EN (no matching Chinese example): Write EOF (End-of-file) mark at the current position:

`mt -f {{/dev/nstX} eof`

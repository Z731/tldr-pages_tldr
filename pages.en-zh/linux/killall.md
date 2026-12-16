# killall

## English introduction

> Send kill signal to all instances of a process by name (must be exact name).
> All signals except SIGKILL and SIGSTOP can be intercepted by the process, allowing a clean exit.
> More information: <https://manned.org/killall>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Terminate a process using the default SIGTERM (terminate) signal:

`killall {{process_name}}`

- EN (no matching Chinese example): List available signal names (to be used without the 'SIG' prefix):

`killall --list`

- EN (no matching Chinese example): Interactively ask for confirmation before termination:

`killall -i {{process_name}}`

- EN (no matching Chinese example): Terminate a process using the SIGINT (interrupt) signal, which is the same signal sent by pressing `Ctrl + C`:

`killall -INT {{process_name}}`

- EN (no matching Chinese example): Force kill a process:

`killall -KILL {{process_name}}`

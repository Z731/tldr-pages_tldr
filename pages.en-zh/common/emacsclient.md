# emacsclient

## English introduction

> Open files in an existing Emacs server.
> See also `emacs`.
> More information: <https://www.emacswiki.org/emacs/EmacsClient>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Open a file in an existing Emacs server (using GUI if available):

`emacsclient {{path/to/file}}`

- EN (no matching Chinese example): Open a file in console mode (without an X window):

`emacsclient --no-window-system {{path/to/file}}`

- EN (no matching Chinese example): Open a file in a new Emacs window:

`emacsclient --create-frame {{path/to/file}}`

- EN (no matching Chinese example): Evaluate a command, printing the output to `stdout`, and then quit:

`emacsclient --eval '({{command}})'`

- EN (no matching Chinese example): Specify an alternative editor in case no Emacs server is running:

`emacsclient --alternate-editor {{editor}} {{path/to/file}}`

- EN (no matching Chinese example): Stop a running Emacs server and all its instances, asking for confirmation on unsaved files:

`emacsclient --eval '(save-buffers-kill-emacs)'`

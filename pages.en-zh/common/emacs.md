# emacs

## English introduction

> The extensible, customizable, self-documenting, real-time display editor.
> See also `emacsclient`.
> More information: <https://www.gnu.org/software/emacs>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Start Emacs and open a file:

`emacs {{path/to/file}}`

- EN (no matching Chinese example): Open a file at a specified line number:

`emacs +{{line_number}} {{path/to/file}}`

- EN (no matching Chinese example): Run an Emacs Lisp file as a script:

`emacs --script {{path/to/file.el}}`

- EN (no matching Chinese example): Start Emacs in console mode (without an X window):

`emacs --no-window-system`

- EN (no matching Chinese example): Start an Emacs server in the background (accessible via `emacsclient`):

`emacs --daemon`

- EN (no matching Chinese example): Stop a running Emacs server and all its instances, asking for confirmation on unsaved files:

`emacsclient --eval '(save-buffers-kill-emacs)'`

- EN (no matching Chinese example): Save a file in Emacs:

`Ctrl + X, Ctrl + S`

- EN (no matching Chinese example): Quit Emacs:

`Ctrl + X, Ctrl + C`

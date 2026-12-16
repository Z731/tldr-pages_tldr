# zenity

## English introduction

> Display dialogs from the command-line/shell scripts.
> Return user-inserted values or 1 if error.
> More information: <https://manned.org/zenity>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Display the default question dialog:

`zenity --question`

- EN (no matching Chinese example): Display an info dialog displaying the text "Hello!":

`zenity --info --text="{{Hello!}}"`

- EN (no matching Chinese example): Display a name/password form and output the data separated by ";":

`zenity --forms --add-entry="{{Name}}" --add-password="{{Password}}" --separator="{{;}}"`

- EN (no matching Chinese example): Display a file selection form in which the user can only select directories:

`zenity --file-selection --directory`

- EN (no matching Chinese example): Display a progress bar which updates its message every second and show a progress percent:

`{{(echo "#1"; sleep 1; echo "50"; echo "#2"; sleep 1; echo "100")}} | zenity --progress`

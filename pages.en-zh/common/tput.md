# tput

## English introduction

> View and modify terminal settings and capabilities.
> More information: <https://manned.org/tput>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Move the cursor to a screen location:

`tput cup {{row}} {{column}}`

- EN (no matching Chinese example): Set foreground (af) or background (ab) color:

`tput {{setaf|setab}} {{ansi_color_code}}`

- EN (no matching Chinese example): Show number of columns, lines, or colors:

`tput {{cols|lines|colors}}`

- EN (no matching Chinese example): Ring the terminal bell:

`tput bel`

- EN (no matching Chinese example): Reset all terminal attributes:

`tput sgr0`

- EN (no matching Chinese example): Enable or disable word wrap:

`tput {{smam|rmam}}`

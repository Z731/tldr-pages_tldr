# clear

## English

> Clears the screen of the terminal.
> More information: <https://manned.org/clear>.

- Clear the screen (equivalent to pressing Control-L in Bash shell):

`clear`

- Clear the screen but keep the terminal's scrollback buffer:

`clear -x`

- Indicate the type of terminal to clean (defaults to the value of the environment variable `TERM`):

`clear -T {{type_of_terminal}}`

- Show the version of `ncurses` used by `clear`:

`clear -V`

## 中文

> 清空终端的屏幕。
> 更多信息：<https://manned.org/clear>.

- 清空屏幕（相当于在 Bash shell 中按 Control-L 键）：

`clear`

- 清空屏幕但保留终端的回滚缓冲区：

`clear -x`

- 指明要清空的终端类型（默认为环境变量 `TERM` 的值）：

`clear -T {{type_of_terminal}}`

- 显示 `clear` 使用的 `ncurses` 版本：

`clear -V`

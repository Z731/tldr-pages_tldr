# dmenu

## English

> Dynamic menu.
> Creates a menu from a text input with each item on a new line.
> More information: <https://manned.org/dmenu>.

- Display a menu of the output of the `ls` command:

`{{ls}} | dmenu`

- Display a menu with custom items separated by a new line (`\n`):

`echo -e "{{red}}\n{{green}}\n{{blue}}" | dmenu`

- Let the user choose between multiple items and save the selected one to a file:

`echo -e "{{red}}\n{{green}}\n{{blue}}" | dmenu > {{color.txt}}`

- Launch dmenu on a specific monitor:

`ls | dmenu -m {{1}}`

- Display dmenu at the bottom of the screen:

`ls | dmenu -b`

## 中文

> 动态菜单。
> 根据文本输入创建菜单，其中每一项都在新行中。
> 更多信息：<https://manned.org/dmenu>.

- 显示 `ls` 命令输出的菜单：

`{{ls}} | dmenu`

- 显示包含自定义项目的菜单，并用新行（`\n`）分隔：

`echo -e "{{red}}\n{{green}}\n{{blue}}" | dmenu`

- 让用户在多个项目之间进行选择，然后将所选项目保存到文件中：

`echo -e "{{red}}\n{{green}}\n{{blue}}" | dmenu > {{color.txt}}`

- 在特定的监视器上启动 `dmenu`：

`ls | dmenu -m {{1}}`

- 在屏幕底部显示 `dmenu`：

`ls | dmenu -b`

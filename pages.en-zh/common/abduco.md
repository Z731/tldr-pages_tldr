# abduco

## English introduction

> Terminal session manager.
> More information: <https://www.brain-dump.org/projects/abduco/>.

## 中文介绍

> 终端会话管理器。
> 更多信息：<https://www.brain-dump.org/projects/abduco/>.

## Command examples

- EN: List sessions:

`abduco`

- 中文：列出会话：

`abduco`

- EN: Attach to a session, creating it if it doesn't exist:

`abduco -A {{name}} {{bash}}`

- 中文：附加到一个会话，如果不存在则新建它：

`abduco -A {{会话名}} {{终端}}`

- EN: Attach to a session with `dvtm`, creating it if it doesn't exist:

`abduco -A {{name}}`

- 中文：使用`dvtm`附加到一个会话，如果不存在则新建它：

`abduco -A {{会话名}}`

- EN: Detach from a session:

`Ctrl + \`

- 中文：从一个会话中分离：

`Ctrl + \`

- EN: Attach to a session in read-only mode:

`abduco -Ar {{name}}`

- 中文：以只读模式附加到一个会话：

`abduco -Ar {{会话名}}`

# act

## English introduction

> Execute GitHub Actions locally using Docker.
> More information: <https://github.com/nektos/act>.

## 中文介绍

> 使用 Docker 本地运行 GitHub Actions.
> 更多信息：<https://github.com/nektos/act>.

## Command examples

- EN: List the available actions:

`act -l`

- 中文：列出可用的 actions 清单：

`act -l`

- EN: Run the default event:

`act`

- 中文：运行默认 event：

`act`

- EN: Run a specific event:

`act {{event_type}}`

- 中文：运行指定 event：

`act {{事件类型}}`

- EN: Run a specific action:

`act -a {{action_id}}`

- 中文：运行指定 action：

`act -a {{action_id}}`

- EN: Do not actually run the actions (i.e. a dry run):

`act -n`

- 中文：非实际运行 actions（也就是 dry-run 模式）：

`act -n`

- EN: Show verbose logs:

`act -v`

- 中文：展示详细记录：

`act -v`

# buku

## English introduction

> Command-line browser-independent bookmark manager.
> More information: <https://github.com/jarun/Buku>.

## 中文介绍

> 命令行版本的书签管理器。
> 更多信息：<https://github.com/jarun/Buku>.

## Command examples

- EN: Display all bookmarks matching "keyword" and with "privacy" tag:

`buku {{keyword}} --stag {{privacy}}`

- 中文：根据关键词和标签查找书签：

`buku {{关键字}} --stag {{标签}}`

- EN: Add bookmark with tags "search engine" and "privacy":

`buku --add {{https://example.com}} {{search engine}}, {{privacy}}`

- 中文：添加书签，并且打上标签：

`buku --add {{https://example.com}} {{搜索引擎}}, {{标签}}`

- EN: Delete a bookmark:

`buku --delete {{bookmark_id}}`

- 中文：删除一个书签：

`buku --delete "{{书签 id}}"`

- EN: Open editor to edit a bookmark:

`buku --write {{bookmark_id}}`

- 中文：打开编辑器，修改书签：

`buku --write "{{书签 id}}"`

- EN: Remove "search engine" tag from a bookmark:

`buku --update {{bookmark_id}} --tag {{-}} {{search engine}}`

- 中文：将指定标签移除：

`buku --update "{{书签 id}}" --tag {{-}} {{搜索引擎}}`

# duc

## English introduction

> Duc is a collection of tools for indexing, inspecting and visualizing disk usage. Duc maintains a database of accumulated sizes of directories of the file system, allowing queries this database, or create fancy graphs to show where data is.
> More information: <https://duc.zevv.nl/>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Index the /usr directory, writing to the default database location ~/.duc.db:

`duc index {{/usr}}`

- EN (no matching Chinese example): List all files and directories under /usr/local, showing relative file sizes in a [g]raph:

`duc ls --classify --graph {{/usr/local}}`

- EN (no matching Chinese example): List all files and directories under /usr/local using treeview recursively:

`duc ls --classify --graph --recursive {{/usr/local}}`

- EN (no matching Chinese example): Start the graphical interface to explore the file system using sunburst graphs:

`duc gui {{/usr}}`

- EN (no matching Chinese example): Run the ncurses console interface to explore the file system:

`duc ui {{/usr}}`

- EN (no matching Chinese example): Dump database info:

`duc info`

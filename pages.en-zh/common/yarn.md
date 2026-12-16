# yarn

## English introduction

> JavaScript and Node.js package manager alternative.
> More information: <https://yarnpkg.com>.

## 中文介绍

> JavaScript 和 Node.js package manager 的一个替代。
> 更多信息：<https://yarnpkg.com>.

## Command examples

- EN: Install a module globally:

`yarn global add {{module_name}}`

- 中文：全局安装一个模块：

`yarn global add {{module_name}}`

- EN: Install all dependencies referenced in the `package.json` file (the `install` is optional):

`yarn install`

- 中文：安装 `package.json` 中指定的依赖（`install` 命令是可选的 -- 你可以直接输入`yarn`）：

`yarn install`

- EN: Install a module and save it as a dependency to the `package.json` file (add `--dev` to save as a dev dependency):

`yarn add {{module_name}}@{{version}}`

- 中文：安装一个模块并将其写入 `package.json` 中的依赖项（增加 `--dev` 来作为开发依赖写入）：

`yarn add {{module_name}}@{{version}}`

- EN: Uninstall a module and remove it from the `package.json` file:

`yarn remove {{module_name}}`

- 中文：卸载一个模块并将其从 `package.json` 的依赖项中移除：

`yarn remove {{module_name}}`

- EN: Interactively create a `package.json` file:

`yarn init`

- 中文：交互式地创建一个 `package.json` 文件：

`yarn init`

- EN: Identify whether a module is a dependency and list other modules that depend upon it:

`yarn why {{module_name}}`

- 中文：确认一个模块是否是一个依赖项并且列出依赖其的模块：

`yarn why {{module_name}}`

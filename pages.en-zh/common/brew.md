# brew

## English introduction

> Package manager for macOS and Linux.
> More information: <https://brew.sh>.

## 中文介绍

> Linux 和 macOS 的包管理器。
> 更多信息：<https://brew.sh>.

## Command examples

- EN: Install the latest stable version of a formula or cask (use `--devel` for development versions):

`brew install {{formula}}`

- 中文：安装最新稳定版的配方（formula）或木桶（cask），使用 `--devel` 安装开发版：

`brew install {{配方}}`

- EN: List all installed formulae and casks:

`brew list`

- 中文：列出所有已安装的配方和木桶：

`brew list`

- EN: Upgrade an installed formula or cask (if none is given, all installed formulae/casks are upgraded):

`brew upgrade {{formula}}`

- 中文：升级已安装的配方或木桶（如果没有指定，则升级所有已安装的配方/木桶）：

`brew upgrade {{配方}}`

- EN: Fetch the newest version of Homebrew and of all formulae and casks from the Homebrew source repository:

`brew update`

- 中文：从 Homebrew 源存储库中获取最新版本的 Homebrew 以及所有配方和木桶：

`brew update`

- EN: Show formulae and casks that have a more recent version available:

`brew outdated`

- 中文：显示有新版本的配方和木桶：

`brew outdated`

- EN: Search for available formulae (i.e. packages) and casks (i.e. native packages):

`brew search {{text}}`

- 中文：搜索可用的配方（即包）和木桶（即原生包）：

`brew search {{包名}}`

- EN: Display information about a formula or a cask (version, installation path, dependencies, etc.):

`brew info {{formula}}`

- 中文：显示有关配方或木桶的信息（版本、安装路径、依赖等）：

`brew info {{配方}}`

- EN: Check the local Homebrew installation for potential problems:

`brew doctor`

- 中文：检查本地 Homebrew 安装包是否有潜在问题：

`brew doctor`

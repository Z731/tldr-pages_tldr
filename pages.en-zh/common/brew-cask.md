# brew --cask

## English

> CLI workflow for the administration of macOS applications distributed as binaries.
> This command was previously called `brew cask`, it has been deprecated in favor of the `brew --cask` flag.
> More information: <https://github.com/Homebrew/homebrew-cask>.

- Search for formulas and casks:

`brew search {{text}}`

- Install a cask:

`brew install --cask {{cask_name}}`

- List all installed casks:

`brew list --cask`

- List installed casks that have newer versions available:

`brew outdated --cask`

- Upgrade an installed cask (if no cask name is given, all installed casks are upgraded):

`brew upgrade --cask {{cask_name}}`

- Uninstall a cask:

`brew uninstall --cask {{cask_name}}`

- Uninstall a cask and remove related settings and files:

`brew zap --cask {{cask_name}}`

- Display information about a given cask:

`brew info --cask {{cask_name}}`

## 中文

> macOS 上的应用程序包管理工具。
> 更多信息：<https://github.com/Homebrew/homebrew-cask>.

- 模糊搜索可用命令行工具和软件包：

`brew search {{软件名}}`

- 安装一个软件：

`brew cask install {{软件名}}`

- 列出全部已安装软件：

`brew cask list`

- 列出全部已安装的软件中，可以升级的：

`brew cask outdated`

- 将一个已安装的软件升级到最新的版本：

`brew cask upgrade {{软件名}}`

- 删除一个软件（仅通过 brew cask install 方式安装的）：

`brew cask uninstall {{软件名}}`

- 卸载一个软件并删除相关的设置和文件：

`brew cask zap {{软件名}}`

- 显示指定软件的相关信息：

`brew cask info {{软件名}}`

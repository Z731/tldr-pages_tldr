# pyenv

## English introduction

> Switch between multiple versions of Python easily.
> More information: <https://github.com/pyenv/pyenv>.

## 中文介绍

> 在多个 Python 版本之间轻松切换。
> 更多信息：<https://github.com/pyenv/pyenv>.

## Command examples

- EN: List all available commands:

`pyenv commands`

- 中文：列出所有可用的命令：

`pyenv commands`

- EN: List all Python versions under the `${PYENV_ROOT}/versions` directory:

`pyenv versions`

- 中文：列出 `${PYENV_ROOT}/versions` 目录下的所有 Python 版本：

`pyenv versions`

- EN: List all Python versions that can be installed from upstream:

`pyenv install --list`

- 中文：列出所有可以从上游安装的 Python 版本：

`pyenv install --list`

- EN: Install a Python version under the `${PYENV_ROOT}/versions` directory:

`pyenv install {{2.7.10}}`

- 中文：在 `${PYENV_ROOT}/versions` 目录下安装一个 Python 版本：

`pyenv install {{2.7.10}}`

- EN: Uninstall a Python version under the `${PYENV_ROOT}/versions` directory:

`pyenv uninstall {{2.7.10}}`

- 中文：在 `${PYENV_ROOT}/versions` 目录下卸载一个 Python 版本：

`pyenv uninstall {{2.7.10}}`

- EN: Set Python version to be used globally in the current machine:

`pyenv global {{2.7.10}}`

- 中文：设置在当前机器中全局使用的 Python 版本：

`pyenv global {{2.7.10}}`

- EN: Set Python version to be used in the current directory and all directories below it:

`pyenv local {{2.7.10}}`

- 中文：设置在当前目录及其下所有目录中使用的 Python 版本：

`pyenv local {{2.7.10}}`

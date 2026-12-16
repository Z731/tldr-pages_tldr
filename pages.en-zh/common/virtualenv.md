# virtualenv

## English introduction

> Create virtual isolated Python environments.
> More information: <https://virtualenv.pypa.io/>.

## 中文介绍

> 创建被隔离的的 Python 虚拟环境。
> 更多信息：<https://virtualenv.pypa.io/>.

## Command examples

- EN: Create a new environment:

`virtualenv {{path/to/venv}}`

- 中文：创建新环境：

`virtualenv {{path/to/venv}}`

- EN: Customize the prompt prefix:

`virtualenv --prompt={{prompt_prefix}} {{path/to/venv}}`

- 中文：自定义提示符：

`virtualenv --prompt={{prompt_prefix}} {{path/to/venv}}`

- EN: Use a different version of Python with virtualenv:

`virtualenv --python={{path/to/pythonbin}} {{path/to/venv}}`

- 中文：为虚拟环境使用不同的 Python 版本：

`virtualenv --python={{path/to/pythonbin}} {{path/to/venv}}`

- EN: Start (select) the environment:

`source {{path/to/venv}}/bin/activate`

- 中文：启动（选择）环境：

`source {{path/to/venv}}/bin/activate`

- EN: Stop the environment:

`deactivate`

- 中文：停止环境：

`deactivate`

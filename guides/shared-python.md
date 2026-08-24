# 用 uv 配置共享默认 Python

## 目标

在当前用户账户下创建一个长期存在的 `uv` 环境，并让用户终端和本地 agent 默认执行其中的 Python 及常用包。

这个共享环境只用于临时脚本、交互式分析和没有独立项目环境的任务。进入正式 Python 项目后，仍应使用项目自己的 `uv` 环境。

## 1. 先识别当前环境

执行前确认：

- 当前操作系统以及是否运行在容器、WSL 或远程主机中；
- 当前用户的主目录；
- 用户实际使用的 shell；
- `uv`、`python` 和 `python3` 当前分别指向哪里；
- shell 配置中是否已经存在 Python 或 `PATH` 定制。

不要因为机器上已有系统 Python、Homebrew Python 或其他虚拟环境就直接覆盖它们。

## 2. 安装 uv

如果 `uv --version` 已成功，不需要重复安装。

macOS、Linux、WSL 可使用官方安装器：

```sh
curl -LsSf https://astral.sh/uv/install.sh | sh
```

Windows PowerShell 可使用：

```powershell
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
```

重新打开终端后验证：

```sh
uv --version
```

如官方安装器不适合当前环境，使用当前系统的包管理器安装 `uv`，然后继续相同步骤。参考：[uv 官方安装文档](https://docs.astral.sh/uv/getting-started/installation/)。

## 3. 创建共享环境

默认使用 Python 3.12，以兼顾常见依赖的兼容性。已有明确版本要求时，可以选择其他版本，但应保持环境路径不变。

### POSIX 系统

共享环境路径：

```text
$HOME/.local/share/default-python
```

创建环境：

```sh
uv python install 3.12
uv venv --python 3.12 "$HOME/.local/share/default-python"
```

安装一组适合临时使用的常见依赖：

```sh
uv pip install \
  --python "$HOME/.local/share/default-python/bin/python" \
  ipython requests httpx numpy pandas openpyxl pillow matplotlib \
  beautifulsoup4 lxml pyyaml rich
```

### Windows

共享环境路径：

```text
$env:LOCALAPPDATA\default-python
```

创建环境：

```powershell
uv python install 3.12
uv venv --python 3.12 "$env:LOCALAPPDATA\default-python"
```

安装常见依赖：

```powershell
uv pip install `
  --python "$env:LOCALAPPDATA\default-python\Scripts\python.exe" `
  ipython requests httpx numpy pandas openpyxl pillow matplotlib `
  beautifulsoup4 lxml pyyaml rich
```

## 4. 让 python 默认指向共享环境

目标是把共享环境的可执行文件目录放到用户 `PATH` 前部。修改前先检查是否已有等价配置，避免重复添加。

### Zsh

在 `~/.zshenv` 中加入：

```sh
_default_python_bin="$HOME/.local/share/default-python/bin"
case ":$PATH:" in
  *":$_default_python_bin:"*) ;;
  *) export PATH="$_default_python_bin:$PATH" ;;
esac
unset _default_python_bin
```

`.zshenv` 同时适用于交互和非交互 Zsh，因此本地 agent 通过 Zsh 执行命令时也能看到该环境。

### Bash

确认当前系统实际读取的是 `~/.profile`、`~/.bash_profile` 还是 `~/.bashrc`，在对应入口中加入：

```sh
_default_python_bin="$HOME/.local/share/default-python/bin"
case ":$PATH:" in
  *":$_default_python_bin:"*) ;;
  *) export PATH="$_default_python_bin:$PATH" ;;
esac
unset _default_python_bin
```

如果多个 Bash 启动文件互相引用，只在共同入口维护一次，不要在每个文件中重复添加。

### Fish

执行：

```fish
fish_add_path --prepend "$HOME/.local/share/default-python/bin"
```

### Windows PowerShell

将共享环境的 `Scripts` 目录放到用户级 `PATH` 前部，同时避免重复条目：

```powershell
$defaultPythonBin = "$env:LOCALAPPDATA\default-python\Scripts"
$userPath = [Environment]::GetEnvironmentVariable("Path", "User")

if (($userPath -split ";") -notcontains $defaultPythonBin) {
    [Environment]::SetEnvironmentVariable(
        "Path",
        "$defaultPythonBin;$userPath",
        "User"
    )
}

$env:Path = "$defaultPythonBin;$env:Path"
```

其他 shell 使用其对应的持久化 `PATH` 配置方式。不要仅创建交互式 alias，因为非交互 agent 通常不会展开 alias。

## 5. 验证

重新打开一个用户终端，然后检查。

POSIX：

```sh
python -c "import sys; print(sys.executable); print(sys.version)"
python3 -c "import sys; print(sys.executable)"
python -c "import requests, numpy, pandas, openpyxl, PIL, yaml, rich; print('shared python ok')"
```

Windows PowerShell：

```powershell
python -c "import sys; print(sys.executable); print(sys.version)"
python -c "import requests, numpy, pandas, openpyxl, PIL, yaml, rich; print('shared python ok')"
```

结果中的解释器应位于共享环境：

- POSIX：`$HOME/.local/share/default-python/bin/python`
- Windows：`%LOCALAPPDATA%\default-python\Scripts\python.exe`

随后从本地 agent 自己的命令环境运行同样的检查。如果 agent 已经在配置前启动，应先完全重启该 agent。若结果仍不同，应检查 agent 实际使用的 shell、继承的 `PATH` 和运行账户，而不是另外创建一套 Python 环境。

## 6. 后续使用

向共享环境增加临时常用包。

POSIX：

```sh
uv pip install --python "$HOME/.local/share/default-python/bin/python" PACKAGE
```

Windows PowerShell：

```powershell
uv pip install --python "$env:LOCALAPPDATA\default-python\Scripts\python.exe" PACKAGE
```

检查环境。

POSIX：

```sh
uv pip list --python "$HOME/.local/share/default-python/bin/python"
uv pip check --python "$HOME/.local/share/default-python/bin/python"
```

Windows PowerShell：

```powershell
uv pip list --python "$env:LOCALAPPDATA\default-python\Scripts\python.exe"
uv pip check --python "$env:LOCALAPPDATA\default-python\Scripts\python.exe"
```

正式项目使用：

```sh
uv sync
uv add PACKAGE
uv run python main.py
uv run pytest
```

项目环境覆盖共享默认环境是预期行为；共享环境只是没有项目环境时的默认值。

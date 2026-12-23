---
sidebar_position: 3
---

<!--
 * Copyright 2022-2023 SPACEMIT. All rights reserved.
 * Use of this source code is governed by a BSD-style license
 * that can be found in the LICENSE file.
 *
 * @Author: David(qiang.fu@spacemit.com)
 * @Date: 2026-05-12 20:12:39
 * @LastEditTime: 2026-05-16 00:00:00
 * @FilePath: \doc\docs-ai\zh\solutions\aicomputer_solution\demos\ai_agent\hermes.md
 * @Description:
-->

# Hermes Agent（云端算力）

**Hermes Agent** 是一个开源的 AI 智能体框架，支持多种 LLM provider，具备工具调用、定时任务、MCP 协议、Web 访问等能力，可在终端 CLI 或即时通讯平台（Telegram、Discord 等）中使用。

## 平台支持情况

| 平台 & 系统           | 是否支持  |
| --------------------- | --------- |
| K1 Buildroot          | ❌ 不支持 |
| K1 OpenHarmony        | ❌ 不支持 |
| K1 Bianbu LXQt/GNOME  | ✅ 支持   |
| K3 Buildroot          | ❌ 不支持 |
| K3 OpenHarmony        | ❌ 不支持 |
| K3 Bianbu LXQt/GNOME  | ✅ 支持   |

## 安装

### 方式一：apt 安装（推荐）

在 Bianbu OS 上直接通过 apt 安装：

```bash
sudo apt update
sudo apt install hermes-agent
```

安装完成后即可直接运行 `hermes` 命令，无需额外配置环境。
![Hermes Agent 安装后的终端界面](../../../static/hermes/hermes-agent.png)

### 方式二：源码安装（开发者）

适用于需要修改代码或参与开发的场景。

#### 前置条件

- Python 3.11+（uv 会自动下载）
- `libffi8`（运行库，系统自带）
- `libffi-dev` 头文件（见第 3 步）

#### 1. 下载源码

```bash
git clone https://github.com/NousResearch/hermes-agent.git "$HOME/hermes-agent"
cd "$HOME/hermes-agent"
```

#### 2. 安装 uv

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
source ~/.bashrc
```

#### 3. 准备 libffi 开发文件

先检查 `dpkg-query -W libffi-dev`。若尚未安装且有管理员权限，执行以下命令。

```bash
sudo apt install libffi-dev
```

如果没有管理员权限，可在用户目录中解包。以下命令在子 Shell 中执行目录切换，完成后仍位于项目目录。请确认已安装系统运行库 `libffi8`。

```bash
ffi_dir=$(mktemp -d) && (
  cd "$ffi_dir" && apt-get download libffi-dev &&
  dpkg-deb -x libffi-dev_*.deb .
)
export CPATH="$ffi_dir/usr/include/riscv64-linux-gnu${CPATH:+:$CPATH}"
export LIBRARY_PATH="$ffi_dir/usr/lib/riscv64-linux-gnu${LIBRARY_PATH:+:$LIBRARY_PATH}"
export PKG_CONFIG_PATH="$ffi_dir/usr/lib/riscv64-linux-gnu/pkgconfig${PKG_CONFIG_PATH:+:$PKG_CONFIG_PATH}"
```

检查解包命令是否成功。临时目录或环境变量失效后，重新编译依赖前需再次执行上述步骤。

#### 4. 创建虚拟环境并安装依赖

继续在第 1 步的源码根目录执行。如果重新打开了终端，先执行 `cd "$HOME/hermes-agent"`。

```bash
uv venv venv --python 3.11
source venv/bin/activate

uv pip install -e ".[cron,cli,dev,mcp,web]"
```

> `voice` 和 `messaging` extra 在 riscv64 上有限制，详见[不可用功能](#不可用功能)。

## 配置

### 1. 配置 API Key

编辑 `~/.hermes/.env`（首次运行后自动生成，或手动创建），以 MiniMax 国内端点为例：

```env
MINIMAX_CN_API_KEY=your_key_here
MINIMAX_CN_BASE_URL=https://api.minimaxi.com/v1
```

源码安装方式也可直接编辑项目目录下的 `.env`：

```bash
test -e .env || cp .env.example .env
```

### 2. 配置模型

编辑 `~/.hermes/config.yaml`（首次运行后自动生成，或手动创建）：

```yaml
model:
  default: MiniMax-M2.7-highspeed
  provider: custom
  base_url: https://api.minimaxi.com/v1
  api_mode: chat_completions

custom_providers:
- name: minimax-cn
  base_url: https://api.minimaxi.com/v1
  api_key: your_key_here
  api_mode: chat_completions
  model: MiniMax-M2.7-highspeed
```

> MiniMax API 只接受纯模型名（如 `MiniMax-M2.7-highspeed`），不接受带 provider 前缀的格式（如 `minimax-cn/MiniMax-M2.7-highspeed`）。

## 启动

**apt 安装方式**，直接运行：

```bash
hermes
```

**源码安装方式**，每次新开终端需先激活虚拟环境：

```bash
cd "$HOME/hermes-agent"
source venv/bin/activate
hermes
```

## 支持的 LLM Provider

在 `.env` 中填入对应 key 即可切换 provider：

| Provider          | 环境变量               |
| ----------------- | ---------------------- |
| OpenRouter        | `OPENROUTER_API_KEY`   |
| Google Gemini     | `GOOGLE_API_KEY`       |
| Kimi / Moonshot   | `KIMI_API_KEY`         |
| MiniMax（国际）   | `MINIMAX_API_KEY`      |
| MiniMax（国内）   | `MINIMAX_CN_API_KEY`   |
| GLM / z.ai        | `GLM_API_KEY`          |
| Hugging Face      | `HF_TOKEN`             |

## 不可用功能

受 riscv64 平台限制，以下功能暂不可用：

| 功能                        | 原因                                                             |
| --------------------------- | ---------------------------------------------------------------- |
| `voice`（语音识别）         | `ctranslate2` 无 riscv64 wheel，`faster-whisper` 依赖它无法安装 |
| 本地 STT（语音转文字）      | 同上                                                             |
| `messaging` Discord 加密    | `pynacl` 依赖 `cffi` 编译，安装时因 libffi 头文件问题跳过       |

## Messaging 功能（可选）

`messaging` 功能可将 Hermes Agent 接入即时通讯平台（Telegram、Discord、Slack、WhatsApp、Signal、Matrix），配置好对应平台的 bot token 后，即可在这些 app 里直接与 agent 对话。

在源码安装环境中启用时，先按第 3 步准备 libffi 开发文件，再执行以下命令。

```bash
cd "$HOME/hermes-agent"
source venv/bin/activate

uv pip install -e ".[messaging]"
```

启动 messaging gateway：

```bash
hermes gateway
```

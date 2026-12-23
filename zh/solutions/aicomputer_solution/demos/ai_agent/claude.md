---
sidebar_position: 1
---

<!--
 * Copyright 2022-2023 SPACEMIT. All rights reserved.
 * Use of this source code is governed by a BSD-style license
 * that can be found in the LICENSE file.
 *
 * @Author: David(qiang.fu@spacemit.com)
 * @Date: 2026-03-09 14:26:58
 * @LastEditTime: 2026-05-27 20:31:39
 * @FilePath: \doc\docs-ai\zh\solutions\aicomputer_solution\demos\ai_agent\claude.md
 * @Description:
-->

# Claude Code（云端算力）

**Claude Code** 是 Anthropic 开发的命令行编程助手，可用于生成代码、调试程序和重构项目。

## 平台支持情况

|      平台 & 系统       |       是否支持     |
|-----------------------|-----------------------|
| K1 Buildroot          | ❌ 不支持              |
| K1 OpenHarmony     | ❌ 不支持              |
| K1 Bianbu LXQt/GNOME    | ✅ 支持            |
| K3 Buildroot          | ❌ 不支持              |
| K3 OpenHarmony     | ❌ 不支持              |
| K3 Bianbu LXQt/GNOME  | ✅ 支持                |

## 1. 安装

### 1.1. 准备 Node.js 和 npm

按开发板型号选择一种方式。在同一个 Bash 终端中完成环境准备和安装。

**K3**：使用 Bianbu 软件源安装 Node.js 和 npm。

```bash
sudo apt update
sudo apt install nodejs npm
```

**K1**：先安装并加载 nvm，再切换到适配 K1 的 Node.js 22。已安装 nvm 时，跳过第一条命令。

```bash
wget -qO- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.3/install.sh | bash
. "$HOME/.nvm/nvm.sh"
NVM_NODEJS_ORG_MIRROR=https://archive.spacemit.com/nodejs/k1 nvm install 22
nvm use 22
```

安装前检查版本和路径。使用 nvm 时，确认 `node` 和 `npm` 均来自当前选定的版本。

```bash
node --version
npm --version
command -v node npm
```

### 1.2. 安装 Claude Code

本例固定使用 `2.1.112`。在用户目录安装，避免修改系统级 npm 目录。

```bash
npm install --global --prefix "$HOME/.local" @anthropic-ai/claude-code@2.1.112
export PATH="$HOME/.local/bin:$PATH"
claude --version
```

如果默认源不可访问，可在安装命令末尾追加 `--registry=https://registry.npmmirror.com` 后重试。新终端中若找不到 `claude`，请先确认 Node.js 环境，再执行上面的 `export PATH`。版本输出应包含 `2.1.112`。

![Claude Code 版本信息](../../../static/claude-version.png)

## 2. 配置云端服务

使用支持 Anthropic Messages API 的服务时，按服务商说明填写地址并选择认证方式。以下命令仅在当前 Bash 会话中生效，不会改写启动文件或 Claude Code 的授权记录。仅使用端侧模型时，跳到第 5 节。

```bash
read -r -p '服务地址（含 https://）：' ANTHROPIC_BASE_URL
export ANTHROPIC_BASE_URL
```

**使用 API Key 的服务**：

```bash
unset ANTHROPIC_AUTH_TOKEN
read -r -s -p 'API Key：' ANTHROPIC_API_KEY
echo
export ANTHROPIC_API_KEY
```

**使用 Bearer 令牌的服务**：仅在服务商要求此方式时执行下列命令，跳过上面的 API Key 步骤。

```bash
unset ANTHROPIC_API_KEY
read -r -s -p '访问令牌：' ANTHROPIC_AUTH_TOKEN
echo
export ANTHROPIC_AUTH_TOKEN
```

确认服务地址和认证方式匹配后，在当前终端启动 Claude Code。首次运行时按界面提示确认授权。使用结束后，可执行 `unset ANTHROPIC_BASE_URL ANTHROPIC_API_KEY ANTHROPIC_AUTH_TOKEN` 清除当前会话的配置。

## 3. 使用

启动 Claude Code 交互式会话:

```shell
claude
```

启动界面如下:
![Claude Code 交互式会话](../../../static/claude-use.png)

输入 `Hello`，确认 Claude Code 能够回复。
![Claude Code 回复测试消息](../../../static/claude-hello.png)

输入 `/model` 切换模型。
![使用 /model 选择模型](../../../static/claude-model.png)


在交互式会话中，可以执行以下操作。

- 询问编程问题
- 请求代码生成和优化
- 进行代码调试和重构
- 获取技术建议和最佳实践

输入 `/exit` 退出会话。

## 4. 示例：生成并运行图像分类程序

1. 输入提示词“请编写一个图像分类程序，下载 ResNet-50 模型，使用 ONNX Runtime 推理并显示分类结果。”

   ![提交图像分类任务](../../../static/claude-demo1.png)

2. 查看 Claude Code 生成的程序和操作步骤。

   ![查看生成的程序和运行步骤](../../../static/claude-demo2.png)

3. 输入 `run it` 运行程序。本例中首次运行出现错误，Claude Code 根据报错信息修改了代码。

   ![查看运行错误及修复过程](../../../static/claude-demo3.png)

4. 检查修复后的运行结果。

   ![修复后重新运行分类程序](../../../static/claude-demo4.png)

5. 在终端中手动执行程序，确认能输出分类结果。

   ![在终端中验证分类结果](../../../static/claude-demo5.png)

## 5. 可选：连接端侧模型服务

### 5.1. 启动本地服务

在开发板的终端 A 中确认已安装 `llama.cpp-tools-spacemit`，并准备好支持当前上下文长度的 GGUF 模型。进入模型目录，按实际文件名调整 `MODEL`。先用 `ss` 确认 8080 端口没有监听进程，如有占用，请更换两个终端中使用的端口。

```bash
command -v llama-server
ss -ltn 'sport = :8080'
```

```bash
MODEL=Qwen2.5-0.5B-Instruct-Q4_0.gguf
test -r "$MODEL" && llama-server -m "$MODEL" --alias qwen2.5:0.5b \
  -t 8 --host 127.0.0.1 --port 8080 --ctx-size 32768 \
  --n-gpu-layers 0 --batch-size 512 --metrics
```

`--ctx-size` 是本例的配置值，请按模型支持范围和设备可用内存调整。若服务无法启动，先检查模型文件和终端日志。

### 5.2. 检查服务并连接 Claude Code

保持终端 A 运行。在开发板的终端 B 中加载第 1 节的 Node.js 环境，检查服务状态和模型名称。

```bash
curl -fsS http://127.0.0.1:8080/health
curl -fsS http://127.0.0.1:8080/v1/models
```

确认服务就绪且列表中存在 `qwen2.5:0.5b` 后，运行以下命令并输入 `Hello`。本例的本机服务未启用密钥校验，`llama` 仅为客户端占位值。请确认服务版本支持 `/v1/messages`；健康检查成功并不代表所有工具调用均兼容。

```bash
env -u ANTHROPIC_API_KEY ANTHROPIC_BASE_URL=http://127.0.0.1:8080 \
  ANTHROPIC_AUTH_TOKEN=llama claude --model qwen2.5:0.5b
```

以上变量仅对本次进程生效。退出 Claude Code 后，在终端 A 按 Ctrl+C 停止服务。

![使用端侧模型启动 Claude Code](../../../static/claude-llama1.png)

首次请求需要预处理超过 17,000 个 token，因此等待时间较长。

![首次请求的输入处理统计](../../../static/claude-llama2.png)

本例中，后续代码生成请求的耗时有所缩短。请运行测试以确认生成的代码符合预期。
![端侧模型生成代码的示例](../../../static/claude-llama3.png)

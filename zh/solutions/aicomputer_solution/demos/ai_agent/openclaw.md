---
sidebar_position: 2
---

# OpenClaw（云端算力）

## 环境要求

- 平台: Linux RISC-V 64
- Node.js: >= 22.12.0
- 包管理器：随 Node.js 安装的 npm。以下两种安装方式均不需要 pnpm。
- 硬件：进迭时空 K1 或 K3 开发板

## 平台支持情况

|      平台 & 系统       |       是否支持     |
|-----------------------|-----------------------|
| K1 Buildroot          | ❌ 不支持              |
| K1 OpenHarmony     | ❌ 不支持              |
| K1 Bianbu LXQt/GNOME    | ✅ 支持            |
| K3 Buildroot          | ❌ 不支持              |
| K3 OpenHarmony    | ❌ 不支持              |
| K3 Bianbu LXQt/GNOME  | ✅ 支持                |

## 安装与配置 OpenClaw

### 1. 安装 Node.js 版本管理工具 nvm

```
wget -qO- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.3/install.sh | bash
```

![在终端中安装 nvm](../../../static/image-1.png)

如果终端提示找不到 `nvm`，请在当前终端加载 nvm。

```
export NVM_DIR="$HOME/.nvm"
[ -s "$NVM_DIR/nvm.sh" ] && \. "$NVM_DIR/nvm.sh"  # This loads nvm
[ -s "$NVM_DIR/bash_completion" ] && \. "$NVM_DIR/bash_completion"
source ~/.bashrc
```

### 2. 选择安装方式

本指南使用 RISC-V 适配包 `@dengxifeng/openclaw`，版本为 `2026.3.8-riscv64.1`。两种安装方式使用同一版本。

- **通过 npm 安装**：无需手动下载，直接进入第 3 步。可在 [npm 注册表查看包信息](https://registry.npmjs.org/@dengxifeng%2fopenclaw)。
- **通过本地文件安装**：先[下载 RISC-V 安装包（.tgz）](https://registry.npmjs.org/@dengxifeng/openclaw/-/openclaw-2026.3.8-riscv64.1.tgz)，将文件放到开发板上，安装时进入文件所在目录。

### 3. 安装 Node.js 22

对于 K3 开发板：

```
NVM_NODEJS_ORG_MIRROR=https://archive.spacemit.com/nodejs/k3 nvm install 22
```

对于 K1 开发板：

```
NVM_NODEJS_ORG_MIRROR=https://archive.spacemit.com/nodejs/k1 nvm install 22
```

输入：
```
nvm use 22
node --version
npm --version
```

### 4. 安装 OpenClaw

根据第 2 步选择的安装方式，执行以下两条命令中的一条。

**通过 npm 安装**

```bash
npm install -g --legacy-peer-deps @dengxifeng/openclaw@2026.3.8-riscv64.1 --registry=https://registry.npmjs.org/
```

**通过本地文件安装**

```bash
npm install -g --legacy-peer-deps ./openclaw-2026.3.8-riscv64.1.tgz
```

执行 `openclaw --version` 检查安装结果。使用本地安装包时，npm 仍可能联网获取依赖。

### 5. 配置 OpenClaw

执行以下命令启动配置向导。

```bash
openclaw onboard
```

按配置向导选择模型并填写服务商信息。下图以 Kimi 为例。
![在 OpenClaw 配置向导中选择 Kimi 模型](../../../static/image-2.png)

配置完成后，终端将输出一个带 Token 的本地访问地址，例如：

```
http://127.0.0.1:18789/#token=<本次生成的令牌>
```

在开发板的浏览器中打开终端输出的完整地址，进入 OpenClaw Web 界面。地址中包含访问令牌，请勿转发。

## 开发者指南：构建与二次开发

### 代码仓库

[https://github.com/SpaceX-mit/openclaw-riscv64](https://github.com/SpaceX-mit/openclaw-riscv64)

### 指南

[https://github.com/SpaceX-mit/openclaw-riscv64/blob/main/BUILD_RUN_GUIDE.md](https://github.com/SpaceX-mit/openclaw-riscv64/blob/main/BUILD_RUN_GUIDE.md)

[https://github.com/SpaceX-mit/openclaw-riscv64/blob/main/PACKAGE_BUILD_COMPLETE.md](https://github.com/SpaceX-mit/openclaw-riscv64/blob/main/PACKAGE_BUILD_COMPLETE.md)

## 官方参考

- [OpenClaw 源码仓库](https://github.com/openclaw/openclaw)
- [OpenClaw 官方中文文档](https://docs.openclaw.ai/zh-CN)

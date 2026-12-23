---
sidebar_position: 2
---

<!--
 * Copyright 2022-2023 SPACEMIT. All rights reserved.
 * Use of this source code is governed by a BSD-style license
 * that can be found in the LICENSE file.
 *
 * @Author: frank(shihuan.he@spacemit.com)
 * @Date: 2026-05-12 20:12:39
 * @LastEditTime: 2026-05-13 14:10:52
 * @FilePath: \doc\docs-ai\zh\solutions\aicomputer_solution\solutions\edge_vision\seewise.md
 * @Description:
-->

# 见智（Seewise）

**见智（Seewise）** 支持分析本地视频和 RTSP 摄像头录制的内容。用户可以输入自然语言描述，查找匹配的视频片段。

## 产品特点

- **智能视频理解**：分析从视频中抽取的关键帧，生成自然语言描述。
- **多种搜索方式**：支持语义搜索、关键词搜索、混合搜索
- **灵活的视频源**：本地视频上传或 RTSP 实时流接入
- **实时处理反馈**：处理进度实时显示在界面上
- **中英文支持**：支持中英文界面和多语言搜索提示词

## 平台支持情况


| 平台 & 系统          | 是否支持  |
| -------------------- | --------- |
| K1 Buildroot         | ❌ 不支持 |
| K1 OpenHarmony       | ❌ 不支持 |
| K1 Bianbu LXQt/GNOME | ❌ 不支持 |
| K3 Buildroot         | ❌ 不支持 |
| K3 OpenHarmony       | ❌ 不支持 |
| K3 Bianbu LXQt/GNOME | ✅ 支持   |

## 技术架构

Seewise 采用客户端-服务器架构，分为三层：

**前端层**：现代化网页界面，支持视频上传、搜索、实时进度显示

**应用服务层**：负责视频处理、检索和数据管理。

**AI 模型层**：图像分析、文本向量化、搜索结果重排序

### 系统架构图

![见智系统架构](../../../static/seewise-1.png)

## 安装与部署

### Debian 包安装

- 使用 APT 从 Bianbu 软件源安装见智。
  ```bash
  sudo apt update
  sudo apt install seewise-2
  ```
- 若发生依赖问题，可先修复：
  ```bash
  sudo apt-get install -f
  ```

![安装见智软件包](../../../static/seewise-7.png)

- 安装后会自动创建并启用 `seewise-2.service`
- 默认根目录：`~/.seewise-2`

> 运行依赖：`llama.cpp-tools-spacemit`、`spacemit-onnxruntime`、`python3-spacemit-ort`等。

### 快速启动

- 网页访问：
  在同一局域网的浏览器中打开 `http://<开发板 IP 地址>:8084`，将占位符替换为实际地址。
- 桌面访问：
  在应用菜单中搜索“Seewise”或“见智”，单击图标打开管理页面。

![从应用菜单打开见智](../../../static/seewise-2.png)

## 模型下载与参数配置

### 模型下载

- 生产环境优先使用 Seewise Web UI 的“设置”下载模型。
- 默认模型目录：

  - VLM：`~/.seewise-2/models/vlm/fastvlm-mm-0.5b-q4_1/`
  - Embedding：`~/.seewise-2/models/embedding/`
  - Rerank：`~/.seewise-2/models/rerank/`
- 建议优先选择推荐模型。
  ![在设置中下载模型](../../../static/seewise-5.jpg)

### 参数配置

- **抽帧间隔**：设置相邻两次抽帧之间的时间。间隔越短，单位时间内需要分析的帧越多。
- **图像尺寸**：设置输入模型的图像大小。较大的图像可保留更多细节，通常需要更长的推理时间。
- **检索参数**：选择检索策略，并设置是否启用重排序（Rerank）。

![配置视频检索参数](../../../static/seewise-6.jpg)

## 视频上传与 RTSP 检索流程

### 本地视频上传流程

1. 在前端页面选择“上传视频”
2. 后端保存到 `data/videos/`
3. 后端调用 FFmpeg 抽帧，生成 `data/frames/` 和 `data/thumbnails/`
4. VLM 生成帧级语义描述
5. Embedding 服务生成向量并写入向量索引
6. 搜索功能可直接检索已处理的视频帧

### RTSP 实时流处理流程

1. 在前端输入 RTSP 地址并开始连接
2. 后端使用 `RTSPCapture` 录制流并封装成 MP4
3. 继续调用 FFmpeg 抽帧并生成缩略图
4. 实时通过 WebSocket 向前端推送处理进度
5. 完成后帧数据写入数据库和向量索引

![接入 RTSP 视频流](../../../static/seewise-3.jpg)

### 搜索流程

1. 上传本地视频或接入 RTSP 视频流。
2. 查看播放器右下角的处理状态。搜索框下方会陆续显示关键帧预览。
3. 等待视频处理完成。当前版本不支持在处理期间同时检索。
4. 在搜索框中输入画面描述，按回车键查看匹配的视频片段。

![按自然语言描述检索视频片段](../../../static/seewise-4.jpg)

应用内置了两个视频及其关键帧语义，用于快速演示相关度搜索等场景。

## 日志与缓存查看 / 清理

### 日志位置

先确认服务状态、运行账户和工作目录，再查看最近的日志。

```bash
systemctl status seewise-2.service --no-pager
systemctl show seewise-2.service -p User -p WorkingDirectory
journalctl -u seewise-2.service -n 80 --no-pager
```

以下 `~` 指服务账户的主目录。请结合实际工作目录确认数据路径。默认日志位于 `~/.seewise-2/logs/`，不同版本的文件名可能包含端口号。按修改时间查找 `backend`、`frontend`、`vlm`、`embedding` 或 `rerank` 对应的日志。

### 缓存与数据目录

- 视频文件：`~/.seewise-2/data/videos/`
- 抽帧图片：`~/.seewise-2/data/frames/`
- 缩略图：`~/.seewise-2/data/thumbnails/`
- SQLite 数据库：`~/.seewise-2/data/video_search.db`
- 向量索引：`~/.seewise-2/data/vector_store.db`

#### 清理缩略图

1. 确认没有正在进行的上传、录制或检索任务，记录服务原始状态。服务正在运行时，执行 `sudo systemctl stop seewise-2.service` 并确认已停止。
2. 使用服务账户，在已确认的数据目录中将需要清理的缩略图移到单独的备份目录。保留原视频、抽帧文件、数据库和向量索引。
3. 如果服务原先在运行，执行 `sudo systemctl start seewise-2.service`。打开 `http://127.0.0.1:8084`，检索一段已知视频并检查预览。若预览缺失，停服后将缩略图恢复到原位置，再启动服务。

#### 重置视频库

重置会影响所有已导入视频及其索引。仅在明确需要重建时进行。停服后，完整备份服务账户下的 `.seewise-2/data/` 目录并核对备份。按所用版本的维护流程重建视频库，不要只删除某一个数据库。若需回滚，停服后将整套数据恢复到原目录并检查属主和权限。恢复服务后，检查 8084 页面、视频播放和检索结果。

## 常见问题 FAQ

### Q: 安装后服务无法启动？

A: 首先检查 `systemctl status seewise-2.service`；如果是依赖问题，确认 `llama.cpp-tools-spacemit`、`spacemit-onnxruntime`、`python3-spacemit-ort` 已安装。

### Q: 模型无法下载或模型服务未启动？

A: 按“日志位置”查看模型服务的最新日志，确认模型目录、可用磁盘空间和下载状态。

### Q: RTSP 连接失败？

A: 请确认 RTSP URL、网络连通性和摄像头状态；RTSP 录制失败时可参考后端日志并检查端口是否被占用。

### Q: 上传视频失败或处理慢？

A: 单个视频文件不能超过 500 MB。请检查服务账户主目录下 `.seewise-2/data/videos/` 和 `.seewise-2/data/frames/` 所在分区的剩余空间。视频较长或同时处理多个文件时，处理时间会增加。

### Q: 搜索结果不准确？

A: 可切换检索模式（语义、关键词或混合检索），或启用重排序（Rerank）。如果确认模型权重损坏，请重新下载模型并重启模型服务。

### Q: 需要清理缓存后重新开始？

A: 先判断是预览异常还是需要重建索引。按“清理缩略图”或“重置视频库”处理，避免删除原始视频。

### 搜索失败时如何排查向量维度不匹配的问题？

在后端最新日志中查找向量维度不匹配的错误，例如：

```
File "app/routes/search.py", line 49, in search
File "app/services/search_service.py", line 272, in hybrid_search
File "app/services/search_service.py", line 43, in semantic_search
File "app/services/vector_store.py", line 119, in query
ValueError: shapes (1024,) and (768,) not aligned: 1024 (dim 0) != 768 (dim 0)
```

切换回建立索引时使用的向量模型，再重新检索。需要更换向量模型时，先备份数据，再用新模型重建索引。

# Local AI Studio — 源码索引（第三阶段）

生成日期：2026-12-09

## 已提供的源码

| 文件 | 大小(bytes) | 行数 | SHA-256 | 是否完整 |
|---|---:|---:|---|---|
| `ui/server.py` | 17445 | 432 | `cc58724efb6ea601935bca801d5218a7aed578d111e4ffe9c56504e41bb22ad3` | 是 |
| `ui/refjob.py` | 21085 | 507 | `97dd0728d52e502d520cf227549a004599e83a8226f991a6064380061f028fa5` | 是 |
| `ui/longjob.py` | 27138 | 700 | `ae67ec66a4df3efe9b40bc51536977c314b869174e7f86eb4084f4c279fbbf7d` | 是 |
| `ui/windowjob.py` | 27675 | 713 | `54592d4fc2ca13eaeafa30b225292030726dfad50b18ec285b8997f7fbdfab24` | 是 |
| `ui/colorjob.py` | 30992 | 785 | `3404e136af8926e6ffd7cdbceabacd54486d42b98cd27389dd940c07af8fed4a` | 是 |
| `启动控制台.bat` | 670 | 25 | `90854576a5f49e9bfc3932487f7906d13dfd040428dbf1d98a9bad42231c1c69` | 是 |
| `长视频.bat` | 692 | 26 | `f21713a9f1a559b10e4a83446c4b8e3b047932938e3f5bff279fc84cbfde3cb4` | 是 |
| `长镜头.bat` | 694 | 26 | `cb530e8ed8af9d08bd25f74d32603714e51f402ddeb5c25cd3d37000c091f5d8` | 是 |
| `锁人物.bat` | 691 | 26 | `064a1f2e7aeadf1b5ea55ee6238bd45895ec2a6d883fecef6dd4a8f458f6b555` | 是 |
| `稳色长视频.bat` | 668 | 23 | `9eb438d3e99b6f681daa87f482f74007f75cfa401e8263071c480026dc52d916` | 是 |
| `long/_test_serve.py` | 1608 | 47 | `53ca126edef1904eb17bf8262d5d2085351fbd9e7f845767c340c4c93f37cf35` | 是 |

完整源码见：`LOCAL_AI_STUDIO_SOURCE_PACKAGE.md`（同目录）。

## 未提供的文件及原因

| 文件 | 原因 |
|---|---|
| `ui/*.html`（5 个） | 本轮要求的是五个 Python 服务源码；HTML 前端未列入必需清单。如需可另行提供。 |
| `ui/__pycache__/*.pyc` | Python 字节码缓存，非源码，且不可读。 |
| `bin/tela.exe` 等二进制 | 第三方引擎二进制，非本项目源码。 |
| `models/` 下的 safetensors | 模型权重，非源码。 |

## 本地 import 依赖

五个 Python 文件**只 import Python 标准库**（base64/json/os/struct/subprocess/threading/time/uuid/http.server/urllib），
**没有 import 任何项目内本地模块**，因此没有需要额外提供的公共进程管理模块。

Windows Job Object 实现内联在三份长视频源码中：`_make_job()`（:110）、`adopt()`（:160），已在源码包中完整提供。

## 存在未提交修改的文件

以下文件相对 `_backup_0.5.1/ui_*.orig` 存在上一轮开发改动（本轮未再修改）：

| 文件 | 变化 | 备份原件 |
|---|---|---|
| `ui/server.py` | +53 / -18 行 | `_backup_0.5.1/ui_server.py.orig` |
| `ui/index.html` | +61 / -28 行 | `_backup_0.5.1/ui_index.html.orig` |

说明：C师审查时请注意 `ui/server.py` 当前版本包含四个新模式（anyflow_t2v / anyflow_ref / pi2 / frames）的代码，这些改动尚未经验收（见第一阶段报告 P1/第二阶段 §6）。

## 完整性校验

每个文件在源码包中都标注了路径、大小、行数、SHA-256 与「是否完整」。
可用以下命令复核（示例）：

```bash
sha256sum ui/server.py
```

本轮为只读交付：未修改任何源码、配置、BAT、模型或历史输出；未升级 Tela；未安装依赖；未执行真实生成任务。

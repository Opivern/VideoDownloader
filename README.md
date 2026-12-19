# VideoDownloader · 视频下载器（界面源码存档）

原 OpenPrepTools 工具合集中的 0009 号“万能视频下载器”，现已独立成仓。

> **重要说明**：原项目出于长期可用性考虑，没有公开视频解析/签名核心模块（界面代码中的 `from core import SignatureGenerator` 所依赖的 `core` 模块）。本仓库只包含原仓库公开的界面源码 `main.py`，**无法直接安装运行**，属于源码存档。待核心模块以合规方式补齐后，才能作为完整工具使用。

## 已有内容

- 基于 PyQt5 的桌面界面：输入视频链接、获取视频信息、选择清晰度、选择保存目录并显示下载进度。
- 依赖：`PyQt5`、`requests`（见 `requirements.txt`）。

## 已知限制

- 缺少 `core.py`（`SignatureGenerator` 解析签名实现），启动时会报 `ModuleNotFoundError: No module named 'core'`。
- 下载接口依赖第三方平台，可能随平台变化失效。

## 许可证

[MIT](LICENSE)

---

返回 [Opivern 项目索引](https://github.com/Opivern/Index)

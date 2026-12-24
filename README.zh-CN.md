# ComfyUI Windows 安装器

ComfyUI 的 Windows 安装与修复界面，管环境、Python、PyTorch 和模型。

<p>
  <a href="https://zhirai.cloud/#work/comfyui-windows-installer"><img src="https://img.shields.io/badge/project-zhirai.cloud-0b7285" alt="project"></a>
  <a href="https://github.com/zhirai-tech/comfyui-windows-installer/releases"><img src="https://img.shields.io/badge/version-v1.2.0-2f9e44" alt="version"></a>
  <img src="https://img.shields.io/badge/license-MIT-868e96" alt="license">
  <img src="https://img.shields.io/badge/access-free-1971c2" alt="access">
</p>

> 项目主页：https://zhirai.cloud/#work/comfyui-windows-installer · [更新记录](https://github.com/zhirai-tech/comfyui-windows-installer/releases) · [English](README.md)

ComfyUI 最烦的是环境：Python 版本、PyTorch 的 CUDA 版本、模型放哪、节点怎么配。这个工具把这些收进一个 Windows 界面。

它不打包 ComfyUI 本体，只负责把本机环境搭好、修好。

![ComfyUI Windows 安装器](screenshots/install.png)

## 功能特性

- 环境检测
- Python 与 PyTorch 安装
- 模型与节点配置
- 修复与版本管理

## 环境要求

| 项 | 要求 |
| --- | --- |
| 支持平台 | Windows x64 |
| 技术栈 | Tauri / React / Python |
| 系统 | Windows 10 / 11 x64 |
| 网络 | 需要联网下载 Python、PyTorch 和依赖 |
| 磁盘 | 给 ComfyUI 和模型留够空间 |

## 安装

1. **下载可执行文件** — 从 GitHub Releases 拿 Windows x64 版本，双击运行。

2. **按向导走** — 先跑环境检测，再装 Python / PyTorch，最后配模型和节点。

3. **从源码跑（开发者）**

   ```bash
   npm install
   npm run dev
   ```

## 使用

- 不想自己编译：直接下 [发布包](https://github.com/zhirai-tech/comfyui-windows-installer/releases/download/v1.2.0/comfyui-installer-v1.2.0-windows-x64.exe)
- 运行环境：Windows x64

## 常见问题

**Q：这个安装包自带 ComfyUI 吗？**

不带。它只搭建或修复本地 ComfyUI 环境，实际安装过程取决于目标机器和外部下载源。

**Q：能离线装吗？**

不行，Python、PyTorch 和依赖都要联网下载。

## 更新记录

| 版本 | 日期 | 内容 |
| --- | --- | --- |
| `v1.2.0` | 2026-12-16 | 环境检测加入 PyTorch CUDA 版本匹配 |
| `v1.1.2` | 2026-11-26 | 修复 Python 3.10 被误判为冲突 |

完整记录见 [Releases](https://github.com/zhirai-tech/comfyui-windows-installer/releases)。

## 已知问题

- 不自带 ComfyUI 本体
- 必须联网下载 Python / PyTorch 与依赖

## 许可

MIT — see [LICENSE](LICENSE).

## 作者与联系

智睿工作室（ZHIRAI Studio）· <https://zhirai.cloud> · [全部作品](https://zhirai.cloud/#works)

## 更多文档

- [STANDARD.md](STANDARD.md)

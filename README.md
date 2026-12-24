# ComfyUI Windows Installer

Windows install and repair UI for ComfyUI: environments, Python, PyTorch and models.

<p>
  <a href="https://zhirai.cloud/#work/comfyui-windows-installer"><img src="https://img.shields.io/badge/project-zhirai.cloud-0b7285" alt="project"></a>
  <a href="https://github.com/zhirai-tech/comfyui-windows-installer/releases"><img src="https://img.shields.io/badge/version-v1.2.0-2f9e44" alt="version"></a>
  <img src="https://img.shields.io/badge/license-MIT-868e96" alt="license">
  <img src="https://img.shields.io/badge/access-free-1971c2" alt="access">
</p>

> Project page: https://zhirai.cloud/#work/comfyui-windows-installer · [Releases](https://github.com/zhirai-tech/comfyui-windows-installer/releases) · [中文文档](README.zh-CN.md)

ComfyUI pain is the environment: Python version, PyTorch CUDA build, where models live, how nodes are configured. This tool puts all of that into one Windows UI.

It does not bundle ComfyUI itself; it only sets up and repairs the local environment.

![ComfyUI Windows Installer](screenshots/install.png)

## Features

- Environment detection
- Python and PyTorch installation
- Model and node configuration
- Repair and version management

## Requirements

| Item | Requirement |
| --- | --- |
| Platforms | Windows x64 |
| Stack | Tauri / React / Python |
| System | Windows 10 / 11 x64 |
| Network | Required to download Python, PyTorch and dependencies |
| Disk | Enough space for ComfyUI and models |

## Install

1. **Download the executable** — Grab the Windows x64 build from GitHub Releases and run it.

2. **Follow the wizard** — Run environment detection, install Python / PyTorch, then configure models and nodes.

3. **Run from source (developers)**

   ```bash
   npm install
   npm run dev
   ```

## Usage

- Skip the build: grab the [release package](https://github.com/zhirai-tech/comfyui-windows-installer/releases/download/v1.2.0/comfyui-installer-v1.2.0-windows-x64.exe)
- Runs on: Windows x64

## FAQ

**Q: Does it include ComfyUI?**

No. It only builds or repairs the local environment; the actual install depends on the target machine and external download sources.

**Q: Can it install offline?**

No, Python, PyTorch and dependencies are downloaded.

## Changelog

| Version | Date |
| --- | --- |
| `v1.2.0` | 2026-12-16 |
| `v1.1.2` | 2026-11-26 |

Full history and assets: [Releases](https://github.com/zhirai-tech/comfyui-windows-installer/releases).

## Known issues

- Does not bundle ComfyUI itself — it only sets up or repairs the local environment.
- Needs network access to download Python, PyTorch and dependencies.

## License

MIT — see [LICENSE](LICENSE).

## Author & Contact

ZHIRAI Studio · <https://zhirai.cloud> · [All works](https://zhirai.cloud/#works)

## More documentation

- [STANDARD.md](STANDARD.md)

# DSH 内网桌面版 · 源码与多架构打包仓库

本仓库是「系统院智能体」内网桌面端的完整源码与 CI 打包工程。桌面壳基于 `anywhere-labs/dsh-desktop`（MIT），内核为官方 `deepseek-harness`（已并入本仓作为普通目录，不再是子模块）。目标：在离网内网环境中，让 Windows / Linux 多架构终端通过桌面界面直连已部署的 AI（OpenAI 兼容接口），插件随包内置。

## 目录结构

```text
.
├── README.md
├── docs/
│   └── 内网适配与交付指南.md            ← 选型/架构/打包/直连/插件/验收排障
└── dsh-desktop-anywhere-labs/           ← 桌面壳源码（含内核目录与构建产物）
    ├── deepseek-harness/                ← 内核源码（普通目录，非子模块）
    ├── dsh-plugin-desktop/              ← Stable 通道桌面产品
    ├── dsh-plugin-desktop-beta/         ← Beta 通道桌面产品
    ├── dsh-desktop-next/                ← Next 实验通道
    ├── dsh-community-market/            ← 社区市场壳
    ├── vendor/                          ← 预置构建输入（runtime tgz、AA bridge 等）
    └── .github/workflows/
        ├── package-desktop.yml          ← 多架构打包（本仓主 CI）
        └── ci.yml.disabled              ← 上游 CI（已禁用，依赖原 submodule 结构）
```

## 一键云端打包（GitHub Actions）

本仓自带 `Package Desktop (multi-arch)` 工作流，手动触发一次即可产出四个平台的安装包：

- **Windows x64**：`windows-latest`
- **Windows arm64**：`windows-11-arm`
- **Linux x64**：`ubuntu-latest`
- **Linux arm64**：`ubuntu-24.04-arm`

触发方式：仓库页 → **Actions** → **Package Desktop (multi-arch)** → **Run workflow**，选择通道（`beta` / `stable`）与目标（默认 `win,linux`）。构建完成后在各 job 的 Artifacts 下载：

- Windows：`*-x64-Setup.exe`、`*-x64-Portable.zip`、`SHA256SUMS-*.txt`
- Linux：`*.AppImage`、`*.deb`、`*.tar.gz`、`SHA256SUMS-*.txt`

> 构建机由 GitHub 提供，无需本机 VS 工具链 / .NET 10 SDK / 交叉编译；依赖、Electron 二进制、NSIS 工具集均由 CI 在线拉取并缓存。

## 本地构建（可选）

本地构建需 Node `^24.22.3` + Yarn `4.18.0`（Corepack），Windows 另需 VS 2022「使用 C++ 的桌面开发」工作负载与 .NET 10 SDK。详见 `docs/内网适配与交付指南.md` 第七节。

```bash
cd dsh-desktop-anywhere-labs
corepack enable
corepack yarn install --immutable
corepack yarn upstream:build          # 构建内核
corepack yarn dist:win                # 或 dist:linux
```

## 交付文档

- [内网适配与交付指南.md](docs/内网适配与交付指南.md)

## 关键结论

- **最终壳**：`anywhere-labs/dsh-desktop`，MIT。
- **内核**：官方 `deepseek-harness`，并入本仓为普通目录，可随桌面壳一起构建。
- **模型直连**：在 profile 的 `llm-pi-ai` provider 中把 `baseURL` 指向本地 AI，本地网关也需占位 Key 或 `Authorization` 头，不需要公网 Key。
- **插件内置**：`dsh plugin --profile desktop add file:<本地路径>` 从本地 checkout 安装 bundle，manifest 声明 `dsh.bundle.patch`，随 profile 整包分发，不走在线市场。

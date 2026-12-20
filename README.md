# Codex Usage Tray

[![Build](https://github.com/Yanghub-code/codex-usage-tray/actions/workflows/build.yml/badge.svg)](https://github.com/Yanghub-code/codex-usage-tray/actions/workflows/build.yml)
[![Release](https://img.shields.io/github/v/release/Yanghub-code/codex-usage-tray)](https://github.com/Yanghub-code/codex-usage-tray/releases/latest)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

一个轻量、零依赖的 Windows 任务栏监控小工具：用两条常驻电池条，直接显示 **Codex 剩余额度** 和 **电脑内存占用**。

[English](README_EN.md)

> 社区开源工具，与 OpenAI 官方无隶属或背书关系。

## 效果

![Codex Usage Tray 效果](docs/images/taskbar-meter.png)

- **紫色电池条**：Codex 剩余额度（取当前更紧张的一档额度窗口）。
- **蓝色电池条**：物理内存已用百分比。
- 百分比常驻显示，不用点击；鼠标悬停看详情，右键出菜单。

## 功能

- 贴在 Windows 系统托盘左侧，不抢窗口焦点，不遮挡正常使用。
- **悬停详情**：额度窗口（如 5 小时窗口已用/剩余、重置时间）、内存已用/总量/可用。
- **刷新周期**：Codex 额度每 5 分钟一次，内存每 30 分钟一次；启动时立即读一次，不用等首个周期。
- **全屏自动隐藏**：主显示器上出现真正的全屏窗口（全屏视频、PPT 放映等）时自动隐藏，退出全屏恢复；普通最大化窗口不触发。右键菜单可开关，默认开启，设置写入 `settings.json`；隐藏期间照常刷新。
- **右键菜单**：立即刷新 / 全屏时自动隐藏 / 打开 Codex / 打开任务管理器 / 退出监控（即退出本次运行，下次登录或 Codex 重开时会被 watcher 拉起）。
- **登录自启 + 独立 watcher**：随 Windows 登录启动；另有一个当前用户级别的监视进程（`--watch-codex`），在 Codex 桌面应用启动或重开时自动恢复指标条。用互斥量保证不会出现重复的指标条实例。
- **状态输出**：每次刷新把最新读数写到安装目录的 `status.json`，方便本地脚本读取。
- **纯本地运行**：不读 Codex 对话内容，不上传任何遥测。

## 系统要求

- Windows 10 / 11（x64）。
- 已安装并登录 Codex 桌面应用或 Codex CLI。
- .NET Framework 4.8（受支持的 Windows 10/11 通常已自带）。

## 快速安装

### 方式 A：用现成的发行包（推荐）

本仓库 `artifacts\` 下已有打包好的 zip：

```
artifacts\CodexUsageTray-v2.0.6-win-x64.zip
```

解压后，在解压目录里执行：

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .\install.ps1
```

> 必须带 `-ExecutionPolicy Bypass`：Windows 默认执行策略禁止直接运行 `.ps1` 脚本。
> 发行包里的 exe 未做商业代码签名，首次运行可能弹出来源提醒；可先核对 Release 的 SHA-256，或按下方步骤自行构建。

### 方式 B：从 GitHub Release 下载

1. 打开 [Releases](https://github.com/Yanghub-code/codex-usage-tray/releases/latest)。
2. 下载 `CodexUsageTray-v2.0.6-win-x64.zip` 并解压。
3. 在解压目录执行上面的 `install.ps1` 命令。

### 安装脚本做了什么

1. 把 `CodexUsageTray.exe` 复制到 `%LOCALAPPDATA%\CodexUsageTray\`；若已有旧实例在跑，先停掉。
2. 在当前用户的「启动」文件夹创建两个快捷方式：
   - `Codex Usage Tray.lnk` —— 指标条本体；
   - `Codex Usage Tray Watcher.lnk` —— 参数 `--watch-codex` 的独立 watcher，隐藏窗口运行，只负责在 Codex 启动/重开时补拉指标条。
3. 立即启动面板。无需管理员权限。

可选参数：`-NoStartup`（不建普通自启快捷方式）、`-NoWatcher`（不建 watcher 快捷方式）、`-NoStart`（装完不立即启动）。

## 文件与数据位置

| 路径 | 作用 |
|---|---|
| `%LOCALAPPDATA%\CodexUsageTray\CodexUsageTray.exe` | 安装后的主程序 |
| `%LOCALAPPDATA%\CodexUsageTray\status.json` | 最新读数快照（`codexRemainingPercent`、`memoryUsedPercent`、`updatedAt` 等） |
| `%LOCALAPPDATA%\CodexUsageTray\settings.json` | 右键设置（全屏自动隐藏开关） |
| `%APPDATA%\Microsoft\Windows\Start Menu\Programs\Startup\Codex Usage Tray.lnk` | 登录自启（指标条） |
| `%APPDATA%\Microsoft\Windows\Start Menu\Programs\Startup\Codex Usage Tray Watcher.lnk` | 登录自启（watcher） |

## 卸载

在发行包解压目录（或仓库 `scripts\` 目录）执行：

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .\uninstall.ps1
```

脚本会：结束安装目录下的 `CodexUsageTray.exe` 进程 → 删除上面两个启动快捷方式 → 递归删除 `%LOCALAPPDATA%\CodexUsageTray`。

**手动卸载**（脚本不在手边，或旧版曾被手动装到别的目录，如 `D:\Program Files\CodexUsageTray`）：

1. 托盘右键 →「退出监控」，或在任务管理器结束所有 `CodexUsageTray.exe`（watcher 也在其中，都要结束）。
2. 删除启动文件夹里的 `Codex Usage Tray.lnk` 与 `Codex Usage Tray Watcher.lnk`。
3. 删除实际安装目录，以及 `%LOCALAPPDATA%\CodexUsageTray`（若存在）。
4. 没有计划任务、没有注册表 Run 项、没有系统服务，无需清理其他位置。

## 从源码构建

不需要 Visual Studio、不需要 NuGet，只要 Windows 自带的 .NET Framework 4.x 编译器 `csc.exe`。

```powershell
cd D:\OpenSource\codex-usage-tray

# 只编译，产物在 artifacts\bin\CodexUsageTray.exe
powershell -NoProfile -ExecutionPolicy Bypass -File .\scripts\build.ps1

# 编译 + 打包成发行 zip（版本号必须形如 x.y.z）
powershell -NoProfile -ExecutionPolicy Bypass -File .\scripts\package.ps1 -Version 2.0.6
```

打包产出：

- `artifacts\CodexUsageTray-v<版本>-win-x64\`：含 exe、`install.ps1`、`uninstall.ps1`、`README.md`、`LICENSE`
- `artifacts\CodexUsageTray-v<版本>-win-x64.zip`
- `artifacts\CodexUsageTray-v<版本>-win-x64.zip.sha256`（SHA-256 校验值）

## 仓库结构

```
codex-usage-tray/
├─ src/CodexUsageTray/
│  ├─ CodexUsageTray.cs        # 全部实现（WinForms + 托盘 + 额度/内存读取 + watcher）
│  └─ CodexUsageTray.csproj
├─ scripts/
│  ├─ build.ps1                # csc.exe 编译
│  ├─ package.ps1              # 编译并打 zip + sha256
│  ├─ install.ps1              # 安装到 %LOCALAPPDATA% 并建启动快捷方式
│  └─ uninstall.ps1            # 卸载
├─ artifacts/                  # 构建产物与历史发行包
├─ docs/images/                # 效果图
├─ CHANGELOG.md
├─ README.md / README_EN.md
└─ LICENSE
```

## 工作原理与隐私

- 内存：调用 Windows `GlobalMemoryStatusEx`，纯本机读取。
- Codex 额度：启动本机 `codex app-server --stdio` 接口读取额度快照。
- 不读取 Codex 会话/对话内容；不联网上报；源码中不含 API Key、Token 或用户路径。
- 只跟随主显示器的任务栏位置。

Codex 本机接口可能随版本变化；若额度读取失效，请附应用版本（见 `status.json` 的 `appVersion`）和脱敏后的错误信息提 Issue。

## 已知限制

- 只跟随主显示器任务栏；任务栏在屏幕底部时位置最准。
- 发行 exe 未做代码签名。
- 额度条依赖 Codex 已登录且 `codex` 命令可用。

## 参与贡献 / 许可

贡献说明见 [CONTRIBUTING.md](CONTRIBUTING.md)，安全问题按 [SECURITY.md](SECURITY.md) 私下报告。

[MIT License](LICENSE)

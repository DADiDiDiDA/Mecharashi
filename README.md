# 钢岚 · 日常挂机

[![Release](https://img.shields.io/github/v/release/DADiDiDiDA/Mecharashi?label=release)](https://github.com/DADiDiDiDA/Mecharashi/releases/latest)
[![License](https://img.shields.io/github/license/DADiDiDiDA/Mecharashi?label=license)](LICENSE)
[![MaaFramework](https://img.shields.io/badge/framework-MaaFramework-blueviolet)](https://github.com/MaaXYZ/MaaFramework)
![Platform](https://img.shields.io/badge/platform-Windows%20%2B%20Android-3ddc84)

> 个人自用存档：基于 [MaaFramework](https://github.com/MaaXYZ/MaaFramework) 把《钢岚》（Mecharashi）的日常任务自动化。
> 任务逻辑都写在 `assets/` 里，欢迎直接 copy 改造，无需询问，也无需另行告知。
> 模拟器仅在 MuMu 模拟器上测试过；若运行在 PC 端，则仅在官方服（官服）测试过。

## 它能做什么

基于 `assets/interface.json` 共提供 **12 项任务**，**默认全部勾选**；在 MAA 启动器（MFAAvalonia）的任务列表中勾选 / 取消对应项，即可自定义要运行的任务。

| 任务 | 说明 | 默认勾选 | 相关选项 |
| --- | --- | --- | --- |
| **启动游戏** | 进入游戏主界面，可在选项中切换是否需要脚本启动 | 是 | 启动方式 |
| **领取邮件** | 领取邮箱内的全部奖励 | 是 | — |
| **灰烬行动** | 自动处理灰烬行动派遣 | 是 | — |
| **使用战术影像** | 完成一次战术影像使用 | 是 | — |
| **击败10个敌对单位** | 完成日常合约中「击败 10 个敌对单位」任务 | 是 | — |
| **机兵强化一次** | 完成日常合约中「强化机兵一次」任务 | 是 | — |
| **刷体力 - 精英战役** | 扫荡精英战役，消耗体力 | 是 | — |
| **刷体力 - 首领剿灭** | 扫荡首领剿灭，可在选项中选择关卡 | 是 | 选择关卡 |
| **刷体力 - 前线试炼** | 扫荡前线试炼，可在选项中选择关卡类型与具体关卡 | 是 | 关卡类型、组件获取关卡 |
| **刷体力 - 战术模拟** | 扫荡战术模拟，可在选项中选择演算类型与芯片颜色 | 是 | 演算类型、芯片颜色 |
| **环岛密令** | 领取环岛密令任务奖励 | 是 | — |
| **领取日常奖励** | 领取日常合约奖励 | 是 | — |

## 任务选项

| 适用任务 | 选项 | 可选值 | 默认 |
| --- | --- | --- | --- |
| 启动游戏 | 启动方式 | 不需要启动游戏 / 需要启动游戏 | 不需要启动游戏 |
| 刷体力 - 首领剿灭 | 选择关卡 | 最长的一天 / 灰烬重燃 / 消逝的光芒 / 野蛮生长 | 最长的一天 |
| 刷体力 - 前线试炼 | 关卡类型 | 组件获取 / 基体搜寻 | 组件获取 |
| 刷体力 - 前线试炼 | └ 组件获取关卡（选「组件获取」后出现） | 驱虎吞狼 / 追歼退却 / 抢滩登陆 | 驱虎吞狼 |
| 刷体力 - 战术模拟 | 演算类型 | α芯片演算 / β芯片演算 / y芯片演算 / γ+芯片演算 | α芯片演算 |
| 刷体力 - 战术模拟 | └ 芯片颜色（选任一演算类型后出现） | 红色芯片 / 蓝色芯片 / 黄色芯片 | 红色芯片 |

- **启动方式**：选择「启动游戏」任务是否需要由脚本启动游戏，默认不需要启动游戏。
- **选择关卡**：选择「首领剿灭」要扫荡的关卡，默认最长的一天。
- **关卡类型**：选择「前线试炼」的关卡类型，默认组件获取。
- **组件获取关卡**：选择「组件获取」下的具体关卡，默认驱虎吞狼。
- **演算类型**：选择「战术模拟」的演算类型，默认 α 芯片演算。
- **芯片颜色**：选择要刷取的芯片颜色，默认红色芯片。

> 「刷体力 - 精英战役」无需额外选项。

## 使用前准备

- **控制器**：桌面端（Windows，窗口标题以「钢岚」或「Mecharashi」开头，`PrintWindow` 截图）或安卓端（ADB，`display_short_side: 720`）
- **模拟器**：MuMu 模拟器，分辨率建议 **1920 × 1080**
- 启动游戏默认「不需要启动游戏」，如需由脚本拉起游戏请在选项中选择「需要启动游戏」

## 安装与运行

### 下载发布包（推荐）

1. 前往 [Releases](https://github.com/DADiDiDiDA/Mecharashi/releases/latest)，按操作系统与架构下载对应压缩包：
    - Windows 通常选择 `Mecharashi-win-x86_64-v*.zip`（ARM 设备选 `aarch64`）
    - macOS / Linux / Android 同理，按 `<os>-<arch>` 选择
2. 解压后运行目录中的 MFAAvalonia 启动器（Windows 为 `MFAAvalonia.exe`）。
    - 启动器为非自包含发布，若提示缺少运行时，请先安装 [.NET 10 Runtime](https://dotnet.microsoft.com/download/dotnet/10.0)
    - Android 平台压缩包不含桌面启动器，仅包含 MaaFramework 资源文件
3. 按「使用前准备」完成模拟器 / PC 端与游戏设置，在启动器中勾选任务后开始运行

### 从源码运行与打包

本仓库基于 [MaaPracticeBoilerplate](https://github.com/MaaXYZ/MaaPracticeBoilerplate) 模板：本地调试与构建流程见 [开发文档](docs/zh_cn/develop/how_to_develop.md)；推送 `v*` 标签后由 [install 工作流](.github/workflows/install.yml) 自动打包并发布 Release。

## 项目结构

```text
assets/
├── interface.json      # 任务、选项与控制器定义（Project Interface V2）
└── resource/
    ├── pipeline/       # 任务流水线
    ├── image/          # 图像模板
    └── model/          # OCR 等模型
agent/                  # Python 自定义动作 / 识别器示例
docs/zh_cn/develop/     # 开发与打包说明
```

## 说明

- 自用稳定，日常够用；遇到问题会更新修复。
- 长期不更新，即视为弃坑。
- 本项目以 [MIT License](LICENSE) 开源，仅供学习与个人使用；请遵守游戏用户协议，使用脚本产生的账号风险由使用者自行承担。

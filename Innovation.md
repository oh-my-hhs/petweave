# PetWeave — Wayland 桌宠框架

PetWeave 是一个 **Wayland 原生的桌宠框架**：运行时 + SDK 约定，让"做一个桌宠"变成"写一个角色包"，并预置 BongoCat 作为开箱即用的第一个宠物。

## 与现有项目的区别

| | wayland-bongocat | deskpet | Tauri BongoCat | Shijima-Qt（已归档） | **PetWeave** |
|---|---|---|---|---|---|
| 定位 | 单个宠物应用 | 单应用+脚本 | 单应用 | 单个跑器 | **框架/平台** |
| 渲染 | SVG 精灵 | 精灵 | WebView + Live2D | Qt | 精灵（CPU/SHM），GPU/Live2D 待技术验证 |
| 内存 | ~8MB | ~18MB | 100MB+ | 重 | **单宠物 5.7–14.9MB**（视素材/缩放） |
| 插件/角色包 | 无 | 内置脚本 | 无 | 无 | **`.petweave` 角色包（已实现：声明式 + Lua）** |
| Wayland 支持 | ✅ | ✅ | ❌ 仅 X11 | 充满 hack | ✅ 原生 |

## 创新点

### 1. 框架定位：从"应用"到"平台"
现有项目大多是单一宠物实现。PetWeave 提供统一的**宠物抽象**（事件/渲染/动画调度），宠物作者只写表现层，Wayland、输入、权限、多显示器全部由运行时承担——一个宠物一套代码，处处可跑。

### 2. 极致轻量
纯 Wayland 客户端，无 WebView/GTK/Qt 运行时。空闲时事件循环阻塞在 poll（~0% CPU），单宠物 RSS 实测 **5.7MB**（niri 264×110 surface）至 **14.9MB**（G2 复测，素材与缩放不同），三宠物同屏 **17.9MB / 空闲 0% CPU**（Tauri BongoCat 的 WebView 是 100MB+）。采用双缓冲 SHM + 预缩放帧缓存 + 按需唤醒的动画调度。

### 3. 开发者体验
- **热重载**：改配置即生效（属性/宠物/尺寸三级应用），角色包选项变更走 Lua `on_config_changed()`，不重启进程
- **调试工具**：`--preview` 导出当前帧为 PNG（无需显示器）、`list-devices` 识别键盘、`doctor` 检测环境、`control` 调试控制通道
- **权限一键**：`petweave doctor --apply` 安装 udev uaccess 规则

### 4. 解决 Wayland 桌宠的痛点
- **输入权限**：udev `uaccess` 规则 + 检测/安装工具，免手动折腾 `input` 组
- **兼容性**：layer-shell 定位、全屏自动隐藏（多合成器策略）、多显示器按名绑定、HiDPI 缓冲缩放；不支持时**诚实降级**而非崩溃
- **健壮性**：键盘热插拔、进程单例（flock PID）、优雅退出

### 5. 面向未来的互动
- 已实现：按键爪击动画、闲置/定时睡眠、系统感知（CPU/内存事件）、拖拽与物理、点击穿透、托盘、多宠物共存
- 已实现（角色包层）：声明式精灵宠物、Lua 沙箱脚本宠物、`[[options]]` 可配置键位与图案、独立设置面板（列表/表单/布局画布/实时预览）
- 规划中（M4.2 起）：GPU 渲染与 Live2D 模型支持（严格限时限范围，先验证后实现；技术边界与授权问题见 [docs/LIVE2D.md](docs/LIVE2D.md)）

## 现状

> 完整勾选与验收记录见 [docs/ROADMAP.md](docs/ROADMAP.md)，本节只做摘要（最后同步 2026-11-18）。

- **已完成**：
  - **M0/M1**：Wayland 渲染管线、BongoCat 爪击移植、热插拔、全屏隐藏、多显示器/HiDPI、睡眠、热重载、系统感知、doctor、单例
  - **M2/M2.6/M2.7**：`.petweave` 角色包格式、声明式 + Lua 脚本宠物、CLI 包管理、SVG 渲染、尺寸与摆放契约
  - **M3**：拖拽/物理/点击穿透/托盘/多宠物共存
  - **M3.5 G0–G4**：独立设置面板（独立 crate + 独立二进制，宿主零 GUI 依赖）、控制通道、布局画布与实时预览、诊断与分发模板
- **进行中**：
  - **M2.5** 可配置键位与图案 —— 清单选项、配置覆盖、Lua 热重载、GUI 键码录入、长按/pattern 档位与校验回归已落地；剩可分发示例包（素材授权待确认）
  - **M3.5 G5** 打磨 —— 待定（包管理 GUI、多语言、布局预设）
- **未开始**：**M4** —— 优先 M4.0 收尾与 M4.1 使用/分发闭环（GUI 包管理、PKGBUILD/Nix、udev 与 NixOS 模块、文档全流程）；GPU/Live2D 到 M4.2 才做限时技术验证
- **质量基线**：离线 `cargo test` **196 项通过**；宿主 release **8.01MiB**、设置面板 **15.03MiB**；`cargo tree -p petweave` 无 egui/eframe/GTK/winit

## 相关文档

- [docs/TECH_STACK.md](docs/TECH_STACK.md) — 技术选型与架构
- [docs/ROADMAP.md](docs/ROADMAP.md) — 功能实现计划（含完成勾选）
- [docs/GUI_ROADMAP.md](docs/GUI_ROADMAP.md) — 独立设置面板的实现计划
- [docs/PACKAGES.md](docs/PACKAGES.md) — 角色包编写教程
- [docs/LIVE2D.md](docs/LIVE2D.md) — Live2D/GPU 的技术与授权边界

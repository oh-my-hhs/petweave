# PetWeave 功能实现计划表

> 依据 `docs/TECH_STACK.md` 的里程碑划分。`- [x]` 表示已完成，`- [ ]` 表示未完成。
> 更新日期：2026-10-25（M4 拆分为分阶段验收；同步现有实现与设计边界）

## 跨模块健壮性评审

- [x] 修复包名越界、安装失败破坏旧包、热重载失败丢失宠物/稳定 ID、边距溢出、Unicode 颜色及 XPM 短行崩溃。
- [x] 静止预览复用纹理，避免 10fps 无变化重绘；新增回归测试后共 **196 项通过**。
- [x] 离线 build/test/clippy、CLI 包安装/重装/导入与预览验证；范围和剩余边界见 [REVIEW.md](REVIEW.md)。

## 当前状态

| 里程碑 | 状态 | 说明 |
|---|---|---|
| M0 项目骨架 | ✅ 完成 | 编译通过、单测通过、niri 上实测可显示 |
| M1 BongoCat 移植 | ✅ 完成 | 爪击动画/热插拔/全屏隐藏/多显示器/睡眠/热重载/系统感知/doctor/单例 |
| M2 SDK / 角色包 | ✅ 完成 | 包格式/声明式精灵宠物/Lua 沙箱运行时/CLI/示例包/SVG 渲染 |
| M2.5 可配置按键/图案 | 🔶 进行中 | 清单选项、配置覆盖、Lua 热重载、GUI 键码录入、仓库内按键示例包已落地；长按档位与校验/迁移回归待补 |
| M2.6 Lua 宿主按键与尺寸 | ✅ 完成 | `[[reactions]]` 解析、`[pet]` 连字符键名、`pet.size` 语义、`OWN_KEYS` |
| M2.7 尺寸与摆放契约（GUI 前置） | ✅ 完成 | 尺寸优先级 `[[pets]]` > 宠物 > `[render]`、等比缩放不拉伸、删除 anchor/bob、`pet.offset(dx,dy)` + `padding`；`Pet::resize_to` / `Runtime::fit_frames` 让配置尺寸真正缩放内容 |
| M3 交互升级 | ✅ 完成 | 指针/拖拽/物理/点击穿透/托盘/多宠物共存；设置面板由 M3.5 G2 完成 |
| M3.5 图形设置界面 | 🔶 进行中 | G0–G4 已落地；G3 于 2026-10-22 在 niri 实机验收，G5 打磨待定。**详细路线见 [`docs/GUI_ROADMAP.md`](GUI_ROADMAP.md)** |
| M4 分阶段扩展 | ⏳ 未开始 | 先完成使用与分发闭环；GPU/Live2D、输入、外部进程和消息接口按需求独立启动 |

---

## M0 项目骨架

- [x] Cargo workspace 布局（`crates/petweave-core` 共享类型 + `crates/petweave` 主机）
- [x] Wayland 连接 + registry + `wlr-layer-shell` surface（niri 实测：连接成功、surface 建立、正常退出）
- [x] SHM 双缓冲 CPU 渲染管线（RGBA `Frame` → BGRA blit → attach/damage/commit）
- [x] 配置系统：TOML + 全默认值 + 校验 + CLI 覆盖（`petweave.toml.example`）
- [x] CLI：`--config / --list-devices / --width / --height / --fps / --device / --no-auto-input / --verbose`
- [x] evdev 键盘发现与读取线程 → calloop 事件总线（`Event::Input`）
- [x] 首个宠物：demo pet（按键时闪白），打通 输入→事件→状态→渲染→呈现 全链路
- [x] SIGINT/SIGTERM 优雅退出（calloop signals）
- [x] 单元测试 13 项（配置解析/校验、Frame 操作、BGRA 转换、锚点/层级解析、颜色解析）
- [x] 示例配置 `petweave.toml.example`
- [x] 离线构建支持（依赖锁定 + vendored Lua，`cargo build --offline` 可复现）
- [x] `petweave doctor` 权限体检工具（udev uaccess 一键安装）—— 在 M1 完成
- [x] PID 文件单例 + `$XDG_RUNTIME_DIR` 安全落盘 —— 在 M1 完成（flock 型）
- [x] 发布加固：LTO + codegen-units=1 + `panic=abort` + strip，二进制 8.8MB → 5.4MB

## M1 BongoCat 移植（目标：在 niri/Hyprland 复现 wayland-bongocat 体验）

- [x] 精灵渲染 + 启动时预缩放帧缓存（`image` 解码 PNG → `Frame`；睡眠帧 SVG/resvg 渲染已在 M2 完成）
- [x] BongoCat 爪击动画状态机：左右手键位映射（与 wayland-bongocat 同表）、
      双爪并发、按键保持时长（`keypress_duration_ms`）、`mirror_x`
- [x] 动画驱动与空闲休眠：`Pet::tick` + `next_deadline` 自适应睡眠（空闲阻塞
      在 poll，~0% CPU）
- [x] 资源指标基线：单宠物 RSS ≈ **5.7MB**（niri，release，264×110 surface；G2 同机复测约 **14.9MB**，环境/资产不同，见文末基线）
- [x] 键盘热插拔：5s 快速重试 → 30s 周期扫描（`input.rs` 管理器线程），
      设备过滤（字母键集合校验，排除音频/媒体按键设备）
- [x] 全屏自动隐藏：`wlr-foreign-toplevel-management`（activated+fullscreen
      状态、按输出判定 + KDE 式全局兜底）；layer=overlay 或
      `disable_fullscreen_hide` 时跳过。注：niri 未实现该协议，优雅降级
- [x] 多显示器：`xdg-output` 按名称绑定 surface（`render.output`），HiDPI
      buffer_scale 整数缩放（逻辑尺寸 → 物理缓冲）
- [x] 闲置/定时睡眠模式：`idle_sleep_timeout_secs` + `enable_scheduled_sleep`
      （HH:MM 窗口）；睡眠帧使用 SVG 栅格化结果（M2 已替换早期 idle 调暗占位帧）
- [x] 配置热重载三段式：属性级（layer/anchor/margins）→ 缓冲区级（尺寸）→
      宠物级（bongo 参数/cat_height）；kind/output 变更提示重启
- [x] 系统感知：`sysinfo` 定时采样 → `Event::System`（CPU/内存快照）
- [x] `petweave doctor` 权限工具（输入权限检测 + udev uaccess 规则安装 `--apply`）
- [x] PID 文件单例：flock 型 `$XDG_RUNTIME_DIR/petweave.pid`（防 stale 竞态）
- [x] `--preview` 帧导出、`list-devices` 子命令、日志级别跟随配置

## M2 SDK / 角色包（核心差异化：从"应用"到"平台"）

- [x] `.petweave` 角色包格式：目录 + zip 打包，`pet.toml` 清单（元数据/动画/事件接线）+ assets
- [x] 清单校验（名字安全、网格整除、reaction 引用存在）—— `petweave-core::manifest`
- [x] 声明式精灵宠物运行时：网格精灵表（Codex 8×N 风格）、循环/一次性动画、
      `idle`/`key-left`/`key-right`/`key-both` 事件接线、大图缩放到表面尺寸
- [x] 包管理 CLI：`install`（目录或 zip）、`uninstall`、`list`、`package`（打包）、
      `import`（Oneko XPM → PNG）；仓库位于 `$XDG_DATA_HOME/petweave/pets/`
- [x] 预置示例包：`packages/bongo-sprite`（声明式 BongoCat 吃狗粮）、`packages/blinky`（网格示例）、
      `packages/lua-demo`（Lua 脚本示例）
- [x] 教程文档 `docs/PACKAGES.md`
- [x] Lua 脚本运行时：mlua（vendored Lua 5.4）沙箱 —— 白名单环境（无 io/os/package/debug）、
      指令预算钩子防死循环、错误吞掉不拖垮宿主
- [x] Lua API v1：事件 `on_key/on_tick/on_system/on_fullscreen/init`；动作 `pet.play/pet.speak`
      （气泡 + 系统字体文本渲染）/`pet.animations`/`pet.current`；查询 `sys.cpu/sys.mem/sys.focus`
- [x] SVG 渲染（resvg）：BongoCat 睡眠帧改用官方 SVG 素材栅格化（`graphics::svg_to_frame`），
      替代调暗占位帧
- [ ] 签名与社区商店—— 包格式预留 `signature` 位置

## M3 交互升级

- [x] 指针事件接入（wl_seat）：悬停/点击反应 → `Event::Pointer`，sprite `click` 反应 + Lua `on_pointer`
- [x] 拖拽：按住左键移动宠物（自动切换自由定位，margin 按渲染帧提交）
- [x] 轻物理：重力 + 屏幕边缘碰撞 + 弹性衰减 + 静止收敛（自研，`physics` 可关）
- [x] 多宠物共存：进程内多实例（共享 Wayland 连接与资产缓存）—— 由 M3.5 G0 完成
      （配置 v2 `[[pets]]`、每宠物独立 surface/拖拽/物理/显隐、运行中增删、轻量资产缓存）
- [x] 点击穿透：`wl_surface.set_input_region` 按 alpha 包围盒收窄（`click_through` 可关）
- [x] 托盘图标（ksni，StatusNotifierItem：左键显隐、菜单退出，`tray_enabled` 可关）
- [x] 设置面板（egui，独立进程）—— 由 M3.5 G2 完成（`petweave-settings`）

## M3.5 图形设置界面（GUI）

> 目标：多宠物管理 + 参数可视编辑 + 布局画布 + 实时预览，GUI 作为**独立进程**，
> 宿主保持零 GUI 依赖。完整需求、协议、配置 v2 与逐项任务见
> **[`docs/GUI_ROADMAP.md`](GUI_ROADMAP.md)**（增量维护，实现时在那里勾选）。

- [x] G0 多宠物运行时与配置 v2：`[[pets]]` 数组 + `[render]` 默认值继承 + 旧 `[pet]` 兼容迁移 + 每宠物独立 surface + 运行中增删
      （详见 [`docs/GUI_ROADMAP.md`](GUI_ROADMAP.md) §9 G0；资源基线见文末）
- [x] G1 控制通道：`$XDG_RUNTIME_DIR/petweave/control.sock`（JSON Lines、版本协商、目录 0700/socket 0600）；
      `Hello`/`ListPets`/`ListOutputs`/`Reload`（含内存补丁）/`SetPlacement`/`SetSize`/`SetVisible`/
      `SetMoveMode`/`SetPaused`/`Quit` + `PetsChanged`/`PetMoved`/`Status` 事件；`RenderPet` 延后
      （`caps.preview=false`）；`petweave control '<json>'` 调试客户端；9 项协议测试 + niri 双宠物实机验收
      （详见 [`docs/GUI_ROADMAP.md`](GUI_ROADMAP.md) §9 G1）
- [x] G2 设置面板 MVP：`crates/petweave-settings`（egui/eframe，MSRV 1.95，glow）+ 宠物列表/参数表单/关于页 +
      非阻塞控制通道 client + 原子保存（`toml_edit` 逐键更新保注释、`.bak`、0600、回读校验、旧格式迁移、外部修改检测）+
      `petweave settings` 入口；热重载：`kind`/`package` 自动重建、配置宽高等比缩放素材、删除宽高（继承）回到宠物固有尺寸；
      21 项库测试 + 4 项集成测试（含 `egui_kittest`）（详见 [`docs/GUI_ROADMAP.md`](GUI_ROADMAP.md) §9 G2）
- [x] G3 布局画布与实时预览：按显示器分页拖拽定位（8px 网格 + 边/中心线吸附、可关）+ 缩略图/动画预览
      （复用宿主 `Runtime`/`Frame` 渲染，~10fps，仅显示时运行）+ 表单与画布双向同步 + 「放到底部居中/恢复默认位置」预设；
      拖拽实时 `SetPlacement`、松手写配置；显示器热插拔重建页面
      （`canvas`/`preview`/`ui::layout`；34 项设置库测试 + 13 项集成测试；已在 niri 实机验收）
- [x] G4 诊断与分发：内嵌诊断页、托盘「设置…」、PKGBUILD/Nix 产物、README 章节
- [x] 入口：`petweave settings`（exec 同目录/`PATH` 的 `petweave-settings`）+ 独立二进制（缺失时给出构建/安装提示）
- [x] 托盘「设置…」入口（G4）
- 验收：不手写 TOML，纯 GUI 完成"三只宠物同屏、各自定位、改 BongoCat 高度并在桌面立即生效"——
     G2 已支持列表增删/复制/排序、anchor+margin 表单、尺寸/参数保存并即时生效；G3 补齐画布拖拽、吸附、
     缩略图/动画预览，并在 niri 上实测通过（拖拽落点 504,200 与 `grim` 逐像素一致，吸附线可见，预览与桌面同帧）

## M4 分阶段扩展（2026-10-25 调整）

> 决策：先完善现有框架的使用与分发闭环，再验证昂贵的新能力。M4 不是必须一次
> 全部完成的发布门槛；M4.2 → M4.3 是依赖链，M4.4–M4.6 为独立的按需分支。
> 以下工期为一名熟悉仓库的开发者全职投入的粗估，包含测试、文档与实机验证，
> 不含模型制作；不是交付承诺，技术验证后重新估算。

### M4.0 · 现有能力收尾（优先）

- [x] 完成 M2.5 剩余项：长按/pattern 档位（M2.5-5）、配置校验与旧配置回归（M2.5-9）。
- [ ] 在真实 GPU 桌面复测设置面板预览 CPU/RSS，并记录宿主单/多宠物的空闲与动画基线。
      历史软件 GL 数据不能直接作为引入宿主 GPU 后端的依据。
- [ ] 完成输入权限说明与键码日志隐私审计；明确默认行为及调试开关。
- [ ] 从兼容矩阵中优先实测 niri 和至少另一种目标合成器，记录不支持的协议及降级行为。

**验收**：仓库内示例可安装、配置、预览及热重载；新增回归通过；实机环境与性能数字可复现。
**预算**：先投入 2–4 人周；合成器或设备不可用的项目明确记录未验证，不勾选完成。

### M4.1 · 使用与分发闭环（优先，承接 G4/G5）

- [ ] GUI 包管理：安装/卸载 `.petweave`，安装后可添加实例；失败反馈与重装保护复用 CLI 逻辑。
      此项与 GUI 路线 G5/F42 为同一任务，两处同步状态。
- [ ] 完善已有 `packaging/PKGBUILD` 和 `packaging/flake.nix`：源码获取、构建入口、
      双二进制安装、运行依赖及干净环境构建验证。
- [ ] 补齐 udev 规则安装与 NixOS 模块，验证权限生效步骤、升级及卸载行为。
- [ ] 文档走通“安装 → 添加角色包 → 调整参数/位置 → 重启后恢复”的完整流程。

**验收**：Arch 与 Nix 各记录一次干净环境安装/启动验证；用户无需手写 TOML 完成上述流程。
G4 已交付的是打包模板和诊断入口，不代表发行包已经验收。
**估算**：3–6 人周（分发约 1–3、GUI 包管理约 2–3）；无需等待 GPU 或 Live2D。

### M4.2 · GPU / Live2D 技术验证（有明确目标模型时启动）

- [ ] 选定一个授权明确的目标模型，核对 SDK/Core 获取方式、目标架构与依赖离线可用性。
- [ ] 验证现有 layer surface 的 GPU 透明呈现路径，比较原生 surface 接入与手工 dmabuf 管理；
      不预先锁定必须自行导出/同步 dmabuf。
- [ ] 跑通目标模型一帧与一个按键动作，与 CPU 精灵宠物共存，记录 CPU/RSS、帧耗时及空闲行为。
- [ ] 写出接口决策：`Pet`/`Runtime` 输出、GPU 资源生命周期、GUI 预览、截图、点击区域、
      无 GPU/设备丢失时的行为；明确持续动画与静止休眠的区别。

**验收**：给出可复现原型、测量结果及继续/缩减/暂停的决策；不以“绑定能编译”代替渲染验收。
**时间盒**：1–2 人周，到期记录尚未解决的问题并重新决策，原型不等于生产支持。
详细技术边界见 [LIVE2D.md](LIVE2D.md)。

### M4.3 · 限定范围的 GPU / Live2D 支持（依赖 M4.2 通过）

- [ ] 按验证结论实现可选 GPU 后端；CPU/SHM 仍为精灵默认路径，宿主不引入 GUI 依赖。
- [ ] 实现模型加载、贴图/遮罩/混合、动作、表情及基础物理；先声明支持的模型版本和特性子集。
- [ ] 接入角色包及现有独立设置面板，定义行为映射、模型切换与错误提示。
- [ ] 落实预览/截图/点击区域策略，以及 resize、HiDPI、多宠物、热重载、设备故障回归。
- [ ] 用目标模型集验收兼容性；记录不支持的特性，不承诺任意社区模型直接可用。

**验收**：目标模型安装、交互、预览、调整尺寸及重载形成闭环；精灵路径与空闲行为无回归。
**估算**：GPU 正式化约 5–10 人周，Live2D 基础支持另约 6–12 人周；M4.2 后修订。
广泛社区兼容、批量导入和模型商店另立需求，预计至少额外 4–8 人周，商店不计入此估算。

### M4.4 · 输入与行为扩展（按角色需求独立启动）

- [ ] 手柄事件、设备热插拔、轴死区与按键映射，接入角色包和 GUI 配置。
- [ ] 如需桌面范围鼠标联动，单独定义输入来源、权限和坐标语义。
      现有 `Event::Pointer`/`Scroll` 已支持宠物表面内交互，不等于全局指针跟踪。
- [ ] 按实际需求增加快捷键/行为或布局预设，与 G5 共用任务，避免重复实现。

**验收**：具体角色包展示需求，验证设备断开、重连及映射修改；不依赖 Live2D。
**估算**：手柄约 1–3 人周；全局指针与预设在需求确定后单独估算。

### M4.5 · 外部宠物进程与隔离（出现 Lua 无法满足的需求后启动）

- [ ] 先明确边界：外部进程发送行为命令，还是产出画面；由此决定数据通道与资源预算。
- [ ] 设计版本化协议、进程启动/退出、超时、背压、断线及崩溃恢复，并实现一个非 Lua 示例。
      G1 的 Unix socket/JSON Lines 经验可复用，但现有控制通道不是外部宠物运行协议。
- [ ] 在权限模型确定后增加可选 seccomp/landlock 隔离，并声明能力限制与平台边界。

**验收**：异常、阻塞或崩溃的外部宠物不会阻塞主循环、拖垮其他宠物；资源上限和清理可验证。
**估算**：协议与示例约 4–8 人周；隔离另约 3–6 人周，取决于允许的文件/网络/GPU 能力。

### M4.6 · 外部消息与 AI 适配（独立可选）

- [ ] 先定义按稳定 pet id 投递的消息事件、长度/速率限制及 Lua `on_message` 回调。
      `pet.speak` 已存在；新增的是外部消息到角色行为的通道。
- [ ] 用一个本地发送端验证消息 → Lua → 气泡/动画，再按需求增加一个外部 AI 服务适配示例。
- [ ] 凭据、网络请求与超时由适配进程处理，宿主主线程只接收消息；CATAI/Sakura 适配待接口调研。

**验收**：消息可路由至指定宠物，服务离线不影响桌宠，脚本无需获得网络或凭据访问能力。
**估算**：基础消息通道与一个适配示例约 1–3 人周；不依赖完整外部宠物协议或 GPU。

## 横切事项

- [ ] 合成器兼容矩阵实测：niri / Hyprland / Sway / KWin(Plasma 6) / GNOME(受限模式)
- [ ] 输入权限文档 + NixOS 模块
- [ ] 性能基线持续测量（每里程碑回归）
- [ ] 隐私审计：确认键码默认不落盘、debug 开关显式化

---

## M2.5 可配置按键与输入图案（proposal）

> 目标：角色包声明可配置项及默认值，用户通过配置文件或设置面板覆盖；
> Lua 脚本在配置热重载后重建自身的按键映射。仓库目前不附带按键表情角色包。

- [x] M2.5-1 包清单声明配置项：`[[options]]` 数组，每项
      `key`（命名空间内唯一）、`label`（中文说明，GUI 表单标题）、`type`
      （`string|int|float|bool|keycode|enum|keycode-list`）、`default`、`min`/`max`、
      `enum`（可选值 + 显示名）、`description`。`petweave-core::manifest` 解析 +
      类型校验（默认值必须满足自身约束），错误信息点名 `options.<key>`。
- [x] M2.5-2 用户配置覆盖：每个 `[[pets]]` 使用 `options = { "key" = value }` 按 key 覆盖包默认值；
      `Config::validate()` 校验通用配置，加载角色包后由清单 schema 校验选项；未声明的 key 报错而不是静默丢弃；
      `[[pets]]` 省略该表时行为与现在完全一致（向后兼容）。
- [x] M2.5-3 运行时下发：`PetConfig` 新增 `options`（已落地的通用通道见下），
      `<pets>.options` → `PetConfig.options` → Lua `config.*`；Lua 侧只暴露包声明的 key，
      读出值已是"默认值 + 用户覆盖"后的最终值。
- [x] M2.5-4 按键映射可配置：包用 `type = "keycode-list"` 声明 `keys.left` / `keys.right`
      （EV_KEY 码），未配置时回退到内置物理左右手映射；按"键码 → 槽位（left/right）"建表，
      同一物理键在两端都出现时以右/左声明顺序为准并给出告警。
- [x] M2.5-5 长按与 pattern 档位：`hold_ms`（按住多久开始轮播，默认 350ms）、
      `pattern.interval_ms`（每档停留，默认 400ms）、`pattern.cycle_ms`（一轮总时长，
      默认 1500ms，0 = 关闭轮播保持旧行为）已在 `krill-pet`/`puro-pet` 落地：按住满
      `hold_ms` 后 pattern0→1→2 轮播一轮，随后回到普通按住姿势，松开再按住重新触发；
      按住的表情键优先于自动档位。宿主侧同步修复：OWN_PIXELS 脚本每 tick 只派发一次
      `on_tick`，按住期间脚本驱动的宠物不再过早休眠。
- [x] M2.5-6 面向 Lua 的读取 API：`config.get(key)` / `config.keys()` / `config.number(key)`，
      沙箱内只读；配置文件热重载时重新下发（`Pet::reload` → `config` 刷新），不重启进程。
- [x] M2.5-7 GUI 表单自动生成：设置面板按清单 `options` 渲染控件（类型 → 控件，
      `label/description` → 文案），用户"改 config 即完成配置"，不写 TOML。
- [x] M2.5-8 仓库内示例：`docs/PACKAGES.md` 已补充可配置项教程；按键表情示例包已入库——
      `packages/krill-pet`、`packages/puro-pet`（原图单格 + 表情键 `pattern.0/1/2`）、
      `packages/oneshot-pet`、`packages/the-lar-pet`、`packages/little-grape-pet`
      （TypingPet 预设移植，规则见 [TYPINGPET_PORTING.md](TYPINGPET_PORTING.md)）。
      注意：素材授权为 `NOASSERTION`，作为移植范例可用，**不随发行包分发**。
- [x] M2.5-9 校验与迁移测试：未知 key、类型不符、越界、枚举非法值、旧配置缺省全覆盖；
      同步修复 Lua 热重载未重新校验的问题——`Pet::reload` 现在先按清单 schema 校验，
      非法值整体拒绝并保持原配置不变。

> 通用配置通道与设置面板已落地；仓库内按键示例包已入库（M2.5-8）；长按/pattern 档位与
> 完整校验回归均已完成（M2.5-5 / M2.5-9）。

### M2.5 实施决策（2026-10-24）

- 包清单使用 `[[options]]`；用户配置使用每个 `[[pets]]` 下的 `options = { "key" = value }`。
- 选项值采用字符串、整数、浮点、布尔和键码数组；`enum` 仍以字符串保存。
- `Config::validate()` 负责结构与基础类型校验；角色包加载后用清单 schema 校验未知 key、范围和枚举。
- Lua 配置热重载只更新只读 `config` 表并调用可选 `on_config_changed()`，不重新执行脚本，保留脚本局部状态。
- 缺失 `keys.left/right` 时回退内置物理左右手映射；冲突以右侧声明优先并记录 warning。

## M2.6 Lua 宿主按键与尺寸（已解决，结论写入文档）

> 实现 Lua 按键行为时，曾发现包内行为没有按预期运行。排查结论：
> **宿主 Lua 状态本身没有丢失**，问题出在三处契约不一致，现已修复。

- [x] M2.6-1 `[[reactions]]` 解析不到：`[[reactions]]` 数组被反序列化成 `keys` 字段，
  而代码读的是 `reactions.extra`，于是逐键反应表永远为空。已改为自定义 `Deserialize`：
  数组元素进入 `extra`，元素里的具名字段（`idle = …`）落到具名反应；`[reactions]` 表
  写法与 `[[reactions.extra]]` 旧拼法继续有效。
- [x] M2.6-2 `[pet]` 的连字符键名被静默忽略：`PetDecl` 没有 `rename_all`，文档写的
  `key-mode` / `bob-pixels` / `anchor-padding` 解析后全是默认值（这就是"press 模式没生效"）。
  已加 `serde(alias = …)`，下划线与连字符两种写法等价，并有测试 `pet_knobs_accept_both_spellings`。
- [x] M2.6-3 `pet.size` 的语义与包脚本的假设相反：旧实现把 `pet.size(w, h)` 当"把图片拉伸到
  `w`x`h`"，而包脚本以为它是"surface 高度"（图片贴顶画、下沿被裁）。现统一为：
  **`pet.size` 设置表面尺寸，图片不缩放、按 `anchor_mode` 摆放、超出部分裁掉**；
  新增 `pet.offset(px)` 做精确像素位移；`anchor_mode = "top" | "bottom"` 决定表面加高
  的方向。内置 `bob-pixels` 只对 `top` 锚点生效（贴底图片上抬会在脚下露空白）。
- [x] M2.6-4 脚本与声明式层抢键：`kind = "lua"` 的包同时被 sprite 的 `press` 模式映射按键，
  把脚本 `pet.play` 的结果覆盖掉。新增脚本声明 `OWN_KEYS`（脚本独占按键，精灵退化为画布）
  与 `OWN_PIXELS`（保留声明式按键，但允许脚本精确摆放）。
- [x] M2.6-5 空闲 CPU：声明 `OWN_KEYS`/`OWN_PIXELS` 的脚本在动画期间由宿主按 16ms 步进 tick，
  静止（没有按住、没有上跳）时 `next_deadline()` 返回 `None`，宿主照常阻塞在 poll。
- [x] M2.6-6 回归补齐：`press_packages_load` / `press_packages_behave` /
  `press_packages_sleep_when_idle_and_wake_on_keys` 三个端到端测试直接用仓库里的两个包驱动
  真实按键事件（交替、按住、表情、上跳 6px、落回 224x140），`sandbox_globals_behave`、
  `script_locals_survive_load` 覆盖沙箱行为。
- [ ] M2.6-7 气泡像素断言（`script_handlers_fire_and_play_animations`）：在测试进程里仍不稳定，
  暂保持只断言气泡状态；与本次按键/尺寸问题无关，留待单独排查。

## M3.1 默认移动模式与渲染层级（已完成）

- [x] 默认移动模式由 `physics` 改为 `drag`（`RenderConfig::default().physics = false`）；
      仍可用 `mode = "physics"` 或旧 `physics = true` 逐只/全局开启重力。
- [x] 托盘新增「渲染层级」子菜单：`Top`（常规，全屏时隐藏）/ `Overlay`（全屏时仍显示）。
      `HostCommand::SetLayer` 在主线程对每只宠物 `apply_props`；overlay 层绕过全屏自动隐藏。

## M2.7 尺寸与摆放契约（GUI 前置，已定案）

> 做设置界面时要能"调大小、调位置"，先得把底层契约定死，否则 UI、协议、配置三处都要返工。
> 决策（Q1A/Q2A/Q3B/Q4A/Q5A/Q6A+B/Q7A）与 `docs/GUI_ROADMAP.md` §13 Q9–Q11 一致。

- [x] 尺寸优先级：显式 `[[pets]].width/height` > 宠物 `preferred_size()` > `[render]`；
      只写一边时另一边按原图比例推算（`petweave_core::pet::scaled_for`）。
- [x] 等比缩放：内容按盒子比例缩放（`scale_to_fit`），永不拉伸；`Pet::resize_to` +
      `Runtime::fit_frames` / `tick_all` 在尺寸变化后同时更新渲染帧与图片。
- [x] 删除 `bob_pixels` / `anchor_padding` / `anchor_x` / `anchor_mode` 与内置弹跳；
      旧包的这些键被忽略、仍可加载。
- [x] 摆放模型：图片贴表面左下角、`pet.offset(dx, dy)`（y 向下）精确位移，
      `pet.padding` 四周预留余量；`pet.bump()` 移除。
- [x] anchor 保持为 layer-shell 实现细节：配置仍用 `anchor/margin_*`，GUI 层翻译为
      x/y + 对齐方式，不新增绝对坐标键（Q4A）。
- [x] `petweave doctor -c <config>`：诊断可针对任意配置文件（GUI 诊断页复用）。
- [x] 包体回归：`packages/` 下 bongo-sprite / blinky / lua-demo
      按新模型预览通过。

## 备注

- 权限工具与 PID 单例随 M1 落地，M0 清单已同步勾选。
- 部分 M0 项（多显示器、全屏隐藏等）设计上依赖协议绑定，统一在 M1 引入
  `wayland-protocols(-wlr)` 的 foreign-toplevel 与 xdg-output 模块。
- **M0 资源基线（实测）**：demo pet + 256×256 surface 运行时 RSS ≈ **4.6 MB**
  （niri，release 构建），空闲时事件循环阻塞在 poll（~0% CPU）——已优于
  wayland-bongocat 的 8MB 与 deskpet 的 18MB 目标。
- **M3.5 选型已定**：GUI 用 egui/eframe，独立 crate + 独立二进制（`petweave-settings`），
  宿主不引入任何 GUI 依赖；布局同时提供"表单"与"画布拖拽"两种方式；先做多宠物运行时
  再做界面。决策与理由见 `docs/GUI_ROADMAP.md` §2（决策记录 D1–D11）。
- **M3 多宠物基线**：三宠物同屏（2×BongoCat + 1 sprite）在 niri 实测通过——三块独立 SHM 缓冲
  （HiDPI scale 1.5 → 物理 ×2）、独立 anchor/margin/click_through/移动模式；热重载 300ms 去抖内
  完成增删（surface 创建/销毁）、换 kind（重建）、改尺寸（重配置）。共享资产缓存使同尺寸的两只
  BongoCat 只解码一次（`hits`/`decoded` 见 `runtime … asset cache` 日志），Q1 结论为**按 key 引用计数共享**。
- **G2 热重载语义（已修复）**：`kind`/`package` 变更自动重建宠物实例；`width/height` 变更把素材等比缩放进盒子（BongoCat 也生效）；删除 `width/height`（GUI「继承」）回到宠物固有尺寸；`output` 变更重建/重绑 surface；其余参数原地应用。GUI 未连接宿主时保存会在握手后补发 `Reload`。
- **G3 自动化基线**：`cargo test --offline` 全量 **186 项**（103 host + 38 core + 45 settings，其中 G3 新增 10 项几何单测、
  2 项控制通道测试、6 项 `egui_kittest` 布局测试、1 项脚本宿主分页/`SetPlacement` 测试）。无 GPU、
  无合成器环境下全部通过；`clippy --all-targets` 对新增代码零警告（`petweave-settings` 无新增告警）。
- **G3 实机基线**（niri 26.04，eDP-1 2560×1600@1.5，release）：面板 RSS **139.6MiB**（Xvfb + llvmpipe 软件 GL，
  真实 GPU 待复测）；面板 CPU：布局页 10fps 预览 **≈139% 单核**、关于页（无预览）**≈2% 单核**；
  宿主 3 宠物（1 BongoCat + 2 demo）RSS **17.9MiB**、空闲 **0% CPU**；拖拽落点与 `grim` 逐像素测量一致（504,200）。
  验收中发现并修复：抓取偏移用了 `drag_started` 帧指针导致宠物跳一个阈值距离（改用 `press_origin()`）、
  画布背景 sense 与宠物框抢 press（改 `hover`）。
- **G3 体积基线**（release，strip）：`petweave` **8.01MiB**（8,399,768 B；宿主本轮零改动，差额来自 G2 之后的两个修复提交）、
  `petweave-settings` **15.03MiB**（15,761,152 B，较 G2 的 12.39MiB +2.64MiB）——预览按 D7 在 GUI 侧调用宿主 runtime，
  resvg/mlua/image 因此进入面板二元；宿主体积与依赖树不受影响（N01 仍满足）。GUI 常驻 RSS 待桌面复测。
- **G2 体积/内存基线**：release 下 `petweave` **7.73MiB**、`petweave-settings` **12.39MiB**；
  GUI 常驻 RSS ≈190MB（Mesa 软件 GL 回退，真实 GPU 待复测），宿主单 BongoCat（scale 2）≈14.9MB。
  宿主依赖树仍无 egui/eframe/winit（N01）。
- **G0 体积基线**：release 二进制 strip 后 7.46MB → **7.76MB（+4%）**，增量来自 `toml_edit`
  （`config migrate` 保注释）与多 surface/资产缓存代码；宿主仍无任何 GUI 依赖（N01 满足）。

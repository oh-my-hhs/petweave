# TypingPet 预设移植指南

> 本文记录把 **TypingPet 预设包**（`basic / left / right / patternN` + `name.txt` + `patterns.txt`）
> 转换成 PetWeave 角色包的完整规则与注意事项。内容来自 `packages/oneshot-pet`、
> `packages/the-lar-pet`、`packages/little-grape-pet` 三个实际移植案例。
>
> 角色包格式本身见 [PACKAGES.md](PACKAGES.md)；本文只讲"TypingPet → PetWeave"的差异。

---

## 0. 一句话规则

一个 TypingPet 预设 = **一个 Lua 角色包**：

| TypingPet | PetWeave |
|---|---|
| `basic.png` | 动画 `basic`（待机，通常是眨眼循环） |
| `left.png` / `right.png` | 动画 `left` / `right`（每次按键交替） |
| `patternN.png` | 动画 `patternN`（逐键反应，按住停留） |
| `patterns.txt` | `[[options]]` 的 `keycode-list`（Windows VK → Linux EV_KEY） |
| `name.txt` | 只做人名展示，写进 `description`；包名必须另取文件系统安全名 |
| GIF / APNG 素材 | 必须先转成 PNG / PNG 精灵表（宿主只解码 PNG） |

左右手是**按每一下按键交替**，不是按键盘左右半区；pattern 键优先于左右手姿势，
按住多个 pattern 时后按的优先，全部松开回 `basic`。

---

## 1. 源包结构 → 目标包结构

TypingPet 导出的预设 zip 通常长这样（三个案例均如此）：

```
OneShot.zip
├── basic.png       # 720x710，可能是 2 帧 GIF
├── left.png        # 720x710
├── right.png
├── pattern0.png    # 720x710，可能是 2 帧 GIF
├── pattern1.png
├── pattern2.png
├── name.txt        # "OneShot"
└── patterns.txt    # 每行一个 pattern 的触发键
```

转换后的 PetWeave 包：

```
packages/oneshot-pet/
├── pet.toml        # 清单：meta / pet / options / animations / reactions
├── main.lua        # 行为脚本（OWN_KEYS）
└── sprites/
    ├── basic.png       # 可能是 1440x710 的横向两帧表
    ├── left.png
    ├── right.png
    ├── pattern0.png    # 可能是 1440x710 的横向两帧表
    └── ...
```

### 包名

- `name.txt` 只是显示名，**不能直接当包名**；`meta.name` 只允许 `[a-zA-Z0-9._-]`。
- 约定：小写 + 短横线，例如：

| `name.txt` | 包名 |
|---|---|
| `OneShot` | `oneshot-pet` |
| `THE LAR` | `the-lar-pet` |
| `小葡萄` | `little-grape-pet` |

- 原始显示名写进 `description`，不要丢。

---

## 2. 素材转换规则

### 2.1 GIF / APNG 必须转成 PNG

宿主 `petweave` 的 `image` 依赖只启用了 `png` feature：

```toml
image = { version = "0.25.10", default-features = false, features = ["png"] }
```

所以**扩展名是 `.png` 不代表内容是 PNG**。TypingPet 预设里经常出现名叫 `basic.png`
实际是 `GIF89a` 的文件；直接安装会在加载时报 `decode ...` 错误。

转换前先确认真实格式：

```bash
file basic.png          # 期望 "PNG image data"；若显示 "GIF image data" 就必须转
python3 -c 'from PIL import Image; print(Image.open("basic.png").format)'
```

用 Pillow 逐帧读取后重新保存为真正的 PNG。APNG 同理：宿主不会播放 APNG 动画，
应把各帧抽出来合成精灵表（Pillow 对 APNG 支持有限时，可先用其他工具拆帧）。

### 2.2 保留完整画布，不要逐张裁剪

同一预设的所有姿势共用同一个 720×710（或 720×670）画布，角色在画布内的位置是
对齐的。**逐张按 alpha bbox 裁剪会破坏姿势之间的相对位置**（例如举手/低头时角色
会跳一下）。

默认做法：整张图原样作为一个格子，不裁剪。如果确有大量透明边距必须裁，也要：

1. 计算**所有帧的并集 bbox**；
2. 对每一张使用同一个裁剪矩形；
3. 按裁剪后的宽高重新计算 `cell_width/height` 和表面尺寸。

### 2.3 动画 GIF → 横向精灵表

PetWeave 的动画是"一张精灵表 + 等尺寸格子 + `frames` 索引"。把 GIF 的 N 帧
按顺序横向拼接：

```
sheet 宽 = 单帧宽 × N
cell_width = 单帧宽
cell_height = 单帧高
frames = [0, 1, ..., N-1]   # 行优先格子索引；横向表就是 0..N-1
```

例如两帧 GIF → `1440×710` 的表，`cell_width = 720`, `cell_height = 710`。

### 2.4 用重复帧还原 GIF 帧时长

PetWeave 的动画只有**一个整数 `fps`**（1–120），没有逐帧时长。TypingPet 的 GIF
常见"长帧 + 短帧"（如 2000ms + 200ms），直接 `fps=5` 播两帧会变成 200ms + 200ms。
正确做法是**重复帧**：

1. 取所有帧时长的最大公约数 `gcd`；
2. `fps = 1000 / gcd`（需为整数且 ≤ 120；不能整除时取最接近的整数 fps 并接受轻微误差）；
3. 第 i 帧在 `frames` 里重复 `duration_i / gcd` 次（至少 1 次）。

案例：

| GIF 时长 | gcd | fps | `frames` | 实际节奏 |
|---|---|---|---|---|
| `[2000, 200]` | 200 | 5 | `[0,0,0,0,0,0,0,0,0,0,1]` | 2.0s + 0.2s |
| `[2000, 500]` | 500 | 2 | `[0,0,0,0,1]` | 2.0s + 0.5s |
| `[1000, 500]` | 500 | 2 | `[0,0,1]` | 1.0s + 0.5s |

静态单帧图不需要 `frames` / `fps` / `loop`，保持默认（`frames=[0]`, `fps=1`）。

### 2.5 表面尺寸

推荐让**表面宽高比等于画布宽高比**，避免等比缩放后出现留白/偏移：

```
surface_height = 140
surface_width  = round(画布宽 × 140 / 画布高)
```

| 画布 | 表面 | 说明 |
|---|---|---|
| `720×710` | `142×140` | OneShot / THE LAR |
| `720×670` | `150×140` | 小葡萄 |

- `[pet].surface_width/height` 是包内默认盒子；`main.lua` 的 `init()` 里用
  `pet.size(w, h)` 再对齐一次。
- 用户在 `petweave.toml` 里写的 `[[pets]].width/height` 优先；只写一边时另一边按
  原图比例推算。
- 宿主按"等比缩放进盒子 + 贴左下角"绘制；比例不一致时只会在盒子里留白，不会拉伸。

---

## 3. `patterns.txt` 与键码映射

### 3.1 文件格式

每个 pattern 一行，逗号分隔 4 个整数：

```text
65,0,0,0
81,0,0,0
76,0,0,0
```

- **第 1 列是 Windows 虚拟键码（VK）**，不是 Linux 键码。
- 第 2–4 列是修饰键/标志位；上游没有公开字段顺序。
- **行号 ↔ `patternN`**：第 1 行是 `pattern0`，第 2 行是 `pattern1`，以此类推。
- 只要第 2–4 列有一个非零，就表示"键 + 修饰键"的组合触发。

### 3.2 Windows VK → Linux EV_KEY

PetWeave 的 `keycode-list` 读取的是 Linux `input-event-codes.h` 的 `EV_KEY` 数值。
案例中出现过的映射：

| VK | 键 | Linux EV_KEY |
|---:|---|---:|
| 8 | Backspace | 14 |
| 32 | Space | 57 |
| 65 | A | 30 |
| 67 | C | 46 |
| 68 | D | 32 |
| 69 | E | 18 |
| 72 | H | 35 |
| 76 | L | 38 |
| 81 | Q | 16 |
| 82 | R | 19 |
| 83 | S | 31 |
| 86 | V | 47 |
| 87 | W | 17 |
| 88 | X | 45 |
| 90 | Z | 44 |

其他键请查 Linux 内核头文件 `include/uapi/linux/input-event-codes.h`，不要拿 XKB
keysym 或 ASCII 码硬套。

### 3.3 修饰键组合：默认留空，允许改绑

PetWeave 的 `on_key(code, pressed)` 只给键码，**没有修饰键状态**，因此无法区分
`Z` 和 `Ctrl+Z`。处理规则：

- 该 pattern 的 `[[options]]` 保留，但 `default = []`；
- 在 `label` / `description` 里注明原包的组合键；
- `[[reactions]]` 不要给它写 `keys`（`keys` 不能为空，也不该绑成裸键造成误触发）；
- 用户可以在设置面板里把它改绑到任意单键。

小葡萄的 `pattern0` 就是这种情况：`patterns.txt` 第一行是 `90,0,1,0`（Z + 修饰键），
而 `pattern11` 是普通 Z。**不要把 pattern0 绑成裸 Z**，否则会与 pattern11 冲突
（后写入的映射生效），表现为其中一个反应永远看不到。

### 3.4 重复键

同一键码被多个 pattern 绑定时，运行时会"后者覆盖前者"（Lua 里按 `pattern.0..N`
顺序写入，manifest 的逐键反应也是后写生效）。移植时应主动消除冲突，而不是依赖
覆盖顺序。

---

## 4. `pet.toml` 写法

最小可运行示例（两个 pattern 的情况）：

```toml
[meta]
name = "my-typing-pet"
version = "0.1.0"
author = "PetWeave"
license = "NOASSERTION"        # 来源许可不明时不要瞎填
description = "显示名：TypingPet 预设移植，待机眨眼 + 按键左右交替 + 2 个按键反应"

[pet]
kind = "lua"
script = "main.lua"
surface_width = 142
surface_height = 140
padding = 0
key_mode = "paw"               # OWN_KEYS 下不参与按键映射，保留默认即可

[[options]]
key = "pattern.0"
label = "反应 1 键码（原 A 键）"
type = "keycode-list"
default = [30]
description = "触发 pattern0（原 TypingPet 包为 A 键）"

[[options]]
key = "pattern.1"
label = "反应 2 键码（原包为 Z 组合键）"
type = "keycode-list"
default = []                   # 修饰键组合：默认留空，可改绑
description = "原包为 Z + 修饰键；PetWeave 键码列表不含修饰键"

[animations.basic]
sheet = "sprites/basic.png"
cell_width = 720
cell_height = 710
frames = [0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 1]  # 原 GIF：2.0s + 0.2s
fps = 5
loop = true

[animations.left]
sheet = "sprites/left.png"
cell_width = 720
cell_height = 710

[animations.right]
sheet = "sprites/right.png"
cell_width = 720
cell_height = 710

[animations.pattern0]
sheet = "sprites/pattern0.png"
cell_width = 720
cell_height = 710

[animations.pattern1]
sheet = "sprites/pattern1.png"
cell_width = 720
cell_height = 710
frames = [0, 0, 1]
fps = 2
loop = true

[[reactions]]
idle = "basic"

# 仅作声明；OWN_KEYS 脚本实际处理按键。
[[reactions]]
keys = [30]
animation = "pattern0"
```

要点：

- `[meta]`：`name` 必填且文件系统安全；来源许可证不明时用 `NOASSERTION`。
- `[[options]]`：每个 pattern 一条，`key = "pattern.N"`，类型必须是 `keycode-list`；
  空数组是合法的。
- `[animations.*]`：id 固定用 `basic` / `left` / `right` / `patternN`，Lua 侧按名字
  `pet.play()`。
- `[[reactions]]`：`idle` 保留；逐键条目只给"有非空默认键"的 pattern。条目必须
  引用存在的动画，`keys` 至少一个。声明了 `OWN_KEYS` 的脚本不会让这些条目抢键，
  它们主要给工具/设置面板看。
- 校验会拒绝：非法包名、格子不能整除、`frames` 越界、反应引用不存在动画、
  `keycode-list` 元素不是整数等。

---

## 5. `main.lua`：行为与状态机

为什么用 Lua 而不是纯声明式：TypingPet 的语义是"**任意非 pattern 键都交替左右手**，
pattern 键优先，多个 pattern 按住时后按的优先，松开逐个回退"。声明式 `press` 模式
可以表达左右交替，但"任意键 + pattern 优先级 + 后按覆盖"用脚本更直接，也便于热重载。

核心状态：

```lua
OWN_KEYS = true              -- 精灵不再按 [[reactions]] 抢键，画面只由脚本决定

local SHOW_H = 140
local IMG_W, IMG_H = 720, 710
local PET_W = math.floor(IMG_W * SHOW_H / IMG_H + 0.5)
local PATTERN_COUNT = 3      -- = patterns.txt 行数

local PATTERN = {}           -- keycode -> "patternN"
local held = {}              -- 按住中的键
local held_n = 0
local pattern_order = {}     -- pattern 键的按下顺序（后按优先）
local pose = "basic"
local next_side = "left"     -- 下一次焦点键要显示的姿势

local function rebuild_pattern()
    PATTERN = {}
    for i = 0, PATTERN_COUNT - 1 do
        local keys = config.get("pattern." .. i)
        if type(keys) == "table" then
            for _, code in ipairs(keys) do PATTERN[code] = "pattern" .. i end
        end
    end
end
rebuild_pattern()

function on_config_changed()  -- 热重载 / 用户改绑后重建映射
    rebuild_pattern()
end

local function apply(new_pose)
    if new_pose ~= pose then
        pose = new_pose
        pet.play(pose)
    end
end

local function held_pattern()
    for i = #pattern_order, 1, -1 do
        if held[pattern_order[i]] then return PATTERN[pattern_order[i]] end
    end
    return nil
end

local function desired_pose()
    if held_n == 0 then return "basic" end
    -- next_side 是"下一次"的图，当前焦点姿势是另一张
    return held_pattern() or ((next_side == "left") and "right" or "left")
end

function on_tick(dt)
    apply(desired_pose())
end

function on_key(code, pressed)
    local is_pattern = PATTERN[code] ~= nil
    if pressed then
        if held[code] then return end        -- 忽略自动重复
        held[code] = true
        held_n = held_n + 1
        if is_pattern then
            table.insert(pattern_order, code)
        else
            next_side = (next_side == "left") and "right" or "left"
        end
    else
        if not held[code] then return end
        held[code] = nil
        held_n = held_n - 1
        if is_pattern then
            for i = #pattern_order, 1, -1 do
                if pattern_order[i] == code then
                    table.remove(pattern_order, i)
                    break
                end
            end
        end
    end
    apply(desired_pose())
end

function init()
    pet.size(PET_W, SHOW_H)
end
```

行为约定：

- **焦点键** = 所有没有绑定 pattern 的键。不要按物理左右半区划分，否则
  Y/U/I/O/P、H/J/K/L、方向键、功能键等会没反应。
- 第一次焦点键显示 `left`，第二次 `right`，依次交替；按住不松保持当前姿势。
- pattern 键按下后显示对应图案，按住停留；再按另一个 pattern 以新的为准。
- 松开 pattern 时若还有别的 pattern 按住，回到更早的那个；否则回到当前焦点姿势；
  全部松开回 `basic`。
- 自动重复（keydown 重复）会被忽略，避免一次长按把状态计数弄乱。
- `on_config_changed()` 必须重建 `PATTERN`；不要只在文件加载时读一次 `config`。
- 即使 `init()` 不改尺寸，也建议显式 `pet.size()`，保证用户改尺寸前的默认一致。

---

## 6. 验证清单

### 6.1 先确认宿主二进制不是旧的

`config` API 是较新提交加入的。如果 `--preview` 报：

```text
attempt to index a nil value (global 'config')
```

先检查二进制是否早于源码，按仓库约定离线重建：

```bash
CARGO_HOME=$PWD/.cargo-home cargo build --offline -p petweave
```

### 6.2 安装与预览（不需要 Wayland）

```bash
./target/debug/petweave install packages/my-pet
./target/debug/petweave list
./target/debug/petweave -c my-preview.toml --preview out.png
```

`my-preview.toml`：

```toml
[pet]
kind = "lua"
package = "my-pet"
```

`--preview` 走完整的清单校验 + 图片解码 + 脚本 `init()`，能发现 GIF 未转 PNG、
格子不能整除、动画引用错误、`config` 为空等问题。注意它只截当前帧（通常是
`basic` 第 0 帧），动画节奏要靠 `frames/fps` 和素材检查确认。

### 6.3 无头行为测试（推荐）

系统有 `lua5.4` 时，可以用桩模拟宿主 API，直接驱动 `main.lua`：

```lua
-- defaults: 从 pet.toml 的 [[options]] 提取的默认值表；dir: 包目录
config = { get = function(k) return defaults[k] end }
local current, size
pet = {
    play = function(id) current = id; return true end,
    size = function(w, h) size = { w, h } end,
}
dofile(dir .. "/main.lua")
init()
```

至少断言：

- 第一次焦点键 → `left`，松开 → `basic`；
- 第二次焦点键 → `right`；
- pattern 键覆盖焦点姿势；
- 两个 pattern 按住时，后按的生效，松开后回退；
- 自动重复的 keydown 不改变状态；
- 改 `config` 后调用 `on_config_changed()`，新键码能触发对应 pattern。

### 6.4 打包往返

```bash
./target/debug/petweave package packages/my-pet -o my-pet.petweave
./target/debug/petweave install my-pet.petweave
```

重装后再 `--preview` 一次，确认打包没有漏素材。

### 6.5 真机（可选）

真实 Wayland 会话下还需要可写 `$XDG_RUNTIME_DIR` 和输入设备权限：

```bash
XDG_RUNTIME_DIR=$PWD/.tmp-run WAYLAND_DISPLAY=/run/user/1000/wayland-1 \
  timeout 10 ./target/debug/petweave -c my.toml
```

---

## 7. 常见坑

| 现象 | 原因 | 处理 |
|---|---|---|
| 加载报 `decode ...` / 图片打不开 | `.png` 实际是 GIF/APNG | 用 Pillow 逐帧转成真 PNG |
| `config` 为 nil | 宿主二进制早于 config API | 离线重建 `petweave` |
| 改绑后不生效 | 只读了一次 `config` | 在 `on_config_changed()` 里重建映射 |
| 某个 pattern 永远看不到 | 两个 pattern 绑了同一个键，后者覆盖 | 消除键码冲突；组合键留空 |
| 姿势切换时角色"跳一下" | 每张图各自裁剪 | 保留完整画布，或统一并集裁剪 |
| 动画节奏不对 | 只设了 fps，没有按 GIF 时长重复帧 | 用 gcd/重复帧（见 §2.4） |
| 角色上下/左右有留白 | 表面宽高比与画布不一致 | 表面按画布比例计算 |
| 包名安装失败 | 用了中文/空格显示名 | 包名用 `[a-zA-Z0-9._-]`，显示名放 description |
| 反应条目校验失败 | `keys` 为空或引用了不存在的动画 | 空默认的 pattern 不写 `[[reactions]]` |
| 空闲 CPU 偏高 | 待机动画 fps 设太高 | 保持 1–10 的合理 fps；静态图不要加循环 |
| 声明式反应与脚本抢键 | 忘记 `OWN_KEYS = true` | 脚本顶部声明 |
| 来源/许可不清 | 直接搬运素材 | `license = "NOASSERTION"`，保留出处说明，不要提交 `Reference/` 内容 |

---

## 8. 三个现成案例

| 源包 | 包名 | pattern 数 | 画布 / 表面 | 特殊点 |
|---|---|---:|---|---|
| `OneShot.zip` | `oneshot-pet` | 3 | `720×710` / `142×140` | `basic`、`pattern0` 是两帧 GIF |
| `THE LAR.zip` | `the-lar-pet` | 3 | `720×710` / `142×140` | 同上 |
| `小葡萄.zip` | `little-grape-pet` | 15 | `720×670` / `150×140` | `basic/left/right` 是两帧 GIF；`pattern0` 是 Z+修饰键，默认留空 |

各包的 `main.lua` 逻辑相同，只有 `IMG_W/IMG_H` 和 `PATTERN_COUNT` 不同；
可以直接复制其中一个作为新移植的起点。

---

## 9. 附：转换脚本关键片段

实际移植用 Python + Pillow 完成。核心两步：

```python
from PIL import Image
import math

def convert(src, dst):
    im = Image.open(src)
    frames = []
    durations = []
    for i in range(getattr(im, "n_frames", 1)):
        im.seek(i)
        frames.append(im.convert("RGBA"))
        durations.append(im.info.get("duration") or 100)

    if len(frames) > 1:                      # 横向拼成精灵表
        w, h = frames[0].size
        sheet = Image.new("RGBA", (w * len(frames), h), (0, 0, 0, 0))
        for i, frame in enumerate(frames):
            sheet.paste(frame, (i * w, 0))
    else:
        sheet = frames[0]
    sheet.save(dst, "PNG", optimize=True, compress_level=9)
    return frames[0].size, durations

def timing(durations):
    g = 0
    for d in durations:
        g = math.gcd(g, d)
    g = g or 100
    fps = max(1, min(120, round(1000 / g)))
    frames = []
    for i, d in enumerate(durations):
        frames.extend([i] * max(1, round(d / g)))
    return frames, fps
```

Windows VK → EV_KEY 只映射实际用到的键即可；遇到新键请对照
`input-event-codes.h` 补表，不要凭 ASCII 猜。

---

相关：[PACKAGES.md](PACKAGES.md)（角色包语法与 Lua API）·
[ARCHITECTURE.md](ARCHITECTURE.md)（运行时分发与渲染）·
`packages/oneshot-pet/`、`packages/the-lar-pet/`、`packages/little-grape-pet/`（完整实现）。

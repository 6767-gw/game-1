# 追光长空 · SKYFORGE RT

**纯 Rust + Blender 建模的 3D 光追风格飞行射击游戏** —— Windows 单文件 exe 与 Android APK 双端发布：36 架战机全部在 Blender 中建模，导出的模型资产在编译期内嵌进 exe 与 apk，两端共用同一份 Blender 网格；地形、天空、UI 与字体为程序化生成。

> A ray-traced-style 3D flight combat game written in pure Rust with aircraft modelled in Blender — shipped as a single Windows executable and an Android APK that embed the very same Blender-authored model asset at compile time; terrain, sky, UI and font are generated procedurally.

![Platform](https://img.shields.io/badge/platform-Windows%2010%2F11%20x64%20%C2%B7%20Android%208%2B%20arm64-0078D6)
![Rust](https://img.shields.io/badge/Rust-stable-orange?logo=rust)
![Blender](https://img.shields.io/badge/models-Blender%205.3%20authored-F5792A?logo=blender&logoColor=white)
![wgpu](https://img.shields.io/badge/wgpu-26.0.1-2ea44f)
![Aircraft](https://img.shields.io/badge/aircraft-36-e63946)
![Theatres](https://img.shields.io/badge/theatres-4-1d9bf0)
![Modes](https://img.shields.io/badge/modes-3-ffb703)
![Size](https://img.shields.io/badge/exe-~23.9%20MB%20%C2%B7%20apk-~22.9%20MB-555)

**简体中文** ｜ [English](#english) ｜ [GitHub 仓库](https://github.com/6767-gw/game-1) ｜ [在线页面（GitHub Pages）](https://6767-gw.github.io/game-1/)

---

## 简体中文

### 简介

《追光长空 · SKYFORGE RT》是一款用 Rust（`wgpu 26` + `winit 0.30`）从零实现的 3D 飞行射击游戏，同时发布 **Windows exe** 与 **Android APK**：

- **36 种可选机型**：从歼-10C、F-22A 到安-225、B-2A、图-160M，再到米格-25PD、SR-71A、苏-47、歼-36、X-15A-2、F-14D 六款「超推 HYPER」高推力爽机，每架都有独立的 **Blender 建模** 3D 模型、尺寸、飞行参数与 6 项能力条；
- **双端同源**：Windows exe 与 Android apk 在编译期内嵌同一份 Blender 导出的模型资产 `skyforge_models.bin`（40 个机体条目：36 架玩家机 + 4 架赤隼敌机涂装，约 7.4 MB），两端外观完全一致；
- **4 张战区地图**：曙光群岛、北境冰原、赤岩熔漠、幽蓝夜海，各有独立地形、岛屿、航点、云层与天空配色；
- **3 种玩法模式**：巡航训练 / 制空对抗 / 极速穿环，与 4 张地图自由组合（12 种组合）；
- **光追风格画面**：海面实时平面反射、软阴影、HDR + 4× MSAA、两级泛光、ACES 色调映射、程序化 HDR 天空与体积云；
- **零外部依赖**：没有一张图片、一个模型文件或字体文件——飞机模型是内嵌的 Blender 二进制资产，其余全部在启动时程序化生成。

### 特性亮点

- 自研渲染管线（WGSL）：阴影 → 平面反射 → HDR 主场景 → 泛光 → 色调映射/调色 → 2D UI；
- 压坡度协调转弯：`A`/`D` 自动压坡度（最大约 57°）并协调转弯，松开自动改平；关闭飞行辅助后是自由滚转；
- 完整空战闭环：机炮、锁定式空空导弹、来袭告警（RWR）、热焰弹诱骗、敌机 AI（巡航/追踪/规避）、两波敌机、S/A/B/C/D 评级；
- 无限弹药（机炮 / 导弹 / 热焰弹只需等冷却，数量不减）；
- **加力推力翻倍 + 武器冷却减半**：节流 > 93% 的加力额外推力由 +30% 上调到 +60%，开加力平飞极速约 1.26× 标称极速（原 1.14×）；机炮射击间隔减半，导弹发射冷却由 1.05 s 减半到 0.52 s；
- **作者密码 `7878` 三档循环**：标准 → 「作者模式」（**无限机炮 + 推力 129**）→ 「超推狂暴」（36 架全机增益）→ 标准；
- **Blender 建模管线**：`tools/blender/` 脚本在 Blender 5.3 中生成 36 架战机（含 4 套「赤隼」敌机涂装）→ `.blend` 源文件 + `skyforge_models.bin`（SFM1）→ `include_bytes!` 同时编进 exe 与 apk；
- **Android 触控版**：浮动虚拟摇杆 + 6 按钮触控 HUD，暂停页带「作者码 7878」按钮（触屏也能切三档）；
- 程序化合成音效（Windows 版默认静音，可一键开启；Android 版静音运行）；
- 鼠标可拖拽旋转的 3D 机库转台，平台尺寸随机型体量自适应。

### 运行

双击 `SkyforgeRT.exe` 即可，数秒内进入机库主菜单（内嵌 40 个 Blender 模型的上传约 2 秒）。

- 系统：Windows 10 / 11 x64，需要支持 Vulkan 或 DX12 的独立显卡或核显（开发机 RX 580，1920×1080 流畅）；
- 窗口默认 1600×900，按 `F11` 或点右上角「全屏」切换无边框全屏；
- **默认静音启动**（无音乐、无音效），需要声音时按 `M` 或点右上角「音效」按钮；
- 首次运行会在 exe 同目录生成 `skyforge_rt.log`（记录启动、开局、按键与异常，便于排查）。

#### Android 版（APK）

下载并安装 `SkyforgeRT.apk`（要求 Android 8.0+、arm64-v8a 设备，Vulkan 或 OpenGL ES 3.0 驱动）。

- 启动后横屏进入机库：单指在 3D 区域拖动旋转视角，点按选择机型 / 模式 / 地图，点「开始飞行」出击；
- 飞行中为触控 HUD：左半屏任意位置按下出现**浮动虚拟摇杆**（左右 = 滚转/压坡度协调转弯，上下 = 俯仰），右下角 6 个圆形按钮（机炮、导弹、热焰、加力、减速、视角），左上角为暂停；
- 暂停界面左下角有「作者码 7878」按钮，点一下循环三档（标准 → 作者模式 → 超推狂暴），按钮文字会随之变为「作者码 · 低难度」/「作者码 · 超推狂暴」；
- Android 版**静音运行**（音频模块在 Android 上停用）；
- **已知限制**：APK 已完成交叉编译、v2/v3 签名与 16 KB 页对齐校验，但开发环境没有 Android 真机或模拟器，**尚未做实机运行验证**；如遇到启动异常欢迎提 Issue。

### 操作键位

#### 机库菜单

| 操作 | 按键 |
| --- | --- |
| 选择机型（36 种） | `↑` / `↓` 或 `W` / `S`，或鼠标点击左侧列表（显示 10 行，随选择自动滚动，右侧滚动条） |
| 切换模式（3 种） | `←` / `→` 或 `A` / `D`，或点击底部模式卡 |
| 切换战区地图（4 张） | `Tab` 循环，或 `1`–`4` 直选，或点击左侧面板底部的地图条 |
| 开始任务 | `Enter` / `空格`，或点击「开始飞行」 |
| 旋转机库视角 | 鼠标按住拖拽 3D 区域 |
| 帮助 / 全屏 / 音效 | 右上角按钮，或 `H` / `F11` / `M` |

#### 飞行中

| 操作 | 按键 |
| --- | --- |
| 俯仰 | `S` / `↓` 抬头，`W` / `↑` 低头 |
| 转弯（压坡度） | `A` / `D` 或 `←` / `→`（辅助开启时自动压坡度协调转弯，松开自动改平；关闭辅助后为原始滚转） |
| 方向舵 | `Q` / `E` |
| 节流 | `Shift` 加力 / `Ctrl` 减速 |
| 减速板 | `X` |
| 机炮 | `空格`（按住连射） |
| 空空导弹 | `F`（准星对准敌机自动积累锁定后发射） |
| 热焰弹 | `C`（导弹来袭时释放诱骗） |
| 切换视角 | `T`（追尾 / 座舱 / 远景） |
| 暂停 | `Esc` 或 `P` |
| 光追反射 开/关 | `G` |
| 飞行辅助 开/关 | `V`（压坡度转弯 / 自动改平 / 低空保护） |
| 俯仰反转 | `I` |
| 静音 / 恢复音效 | `M` |
| 帮助 | `H` |
| 全屏 / 窗口 | `F11` |

#### 结算界面

`R` / `Enter` 再次挑战，`Esc` 返回机库（也可直接点击按钮）。

#### 触控操作（Android 版）

| 操作 | 触控方式 |
| --- | --- |
| 机库旋转视角 | 在 3D 区域单指拖动 |
| 选择机型 / 模式 / 地图 / 开始 | 点按对应按钮 |
| 俯仰 | 左半屏任意位置按住出现浮动虚拟摇杆：上推 = 抬头（同 `S` / `↓`），下拉 = 低头 |
| 转弯（滚转） | 虚拟摇杆左右 = 滚转 / 压坡度协调转弯（同 `A` / `D`） |
| 机炮 | 右下「机炮」按钮，按住连射 |
| 导弹 | 右下「导弹」按钮 |
| 热焰弹 | 右下「热焰」按钮 |
| 加力 / 减速 | 按住右下「加力」/「减速」按钮 |
| 切换视角 | 右下「视角」按钮 |
| 暂停 / 恢复 | 左上角暂停按钮 |
| 作者码（三档难度） | 暂停界面左下角「作者码 7878」按钮，点一下循环一档 |

### 三种模式

| 模式 | 目标 |
| --- | --- |
| **01 巡航训练** | 穿越 8 个航点，熟悉起降与转向。飞完全部航点结算评级；坠毁扣分并空中重生。 |
| **02 制空对抗** | 两波「赤隼」敌机。敌机编队进入空域并发射导弹（HUD 有「导弹来袭」告警与距离），用 `C` 热焰弹规避、锁定后 `F` 击落；两波全灭胜利，座机被击落失败。 |
| **03 极速穿环** | 95 秒限时穿越尽可能多的航点。离地瞬间开始倒计时，坠毁每次扣 6 秒；倒计时结束结算评级与奖励分。 |

> 三种模式在「曙光群岛」上分别对应三套时段光照：巡航＝黎明、制空对抗＝黄昏、极速穿环＝正午；其余三张战区各有独立的固定光照与天空配色。

**无限弹药**：机炮、导弹与热焰弹均无限使用（HUD 数量保持满值），只需等待发射冷却。

### 作者密码 7878（三档循环）

在**机库主菜单**或**暂停界面**依次按数字键 `7` `8` `7` `8`（小键盘也可以），每输入一次就在三档之间循环一次：

| 档位 | 顶部徽标 | 说明 |
| --- | --- | --- |
| 0 · 标准 | 无 | 默认难度 |
| 1 · 作者模式（无限机炮 + 推力 129） | 绿色「作者模式 · 无限机炮」（暂停面板徽标为「作者模式 · 无限机炮 · 推力129」） | 降低难度 + 无限机炮 + 全机推力 129（见下） |
| 2 · 超推狂暴 | 橙色「超推狂暴 · 36 架全机增益」 | 36 架战机全部吃到增益（见下） |

当前档位会即时显示在机库顶栏、HUD 顶栏（「作者模式 · 无限机炮 · 推力129」/「超推狂暴」）与暂停面板徽标上；飞行途中在暂停界面输入也会立刻对当前座机生效（血量按当前百分比换算）。

**① 作者模式（无限机炮 + 推力 129）**
- **无限机炮**：机炮冷却清零——按住开火键即连续双管齐射（每秒 60 轮、约 120 发，帧率无关），HUD 武器卡显示「无限连射」，无需等待任何冷却；
- **推力 129**：座机额定推力直接给到 129（全场原最高为 X-15A-2 的 42），起飞滑跑与加速几乎瞬间拉满（极速仍受 1.28× 标称极速上限约束）；
- 敌机血量 −30%，航速与转向更慢；敌机导弹齐射上限 1 发、发射间隔约翻倍，导弹更慢更笨、寿命更短；
- 敌机机炮射程更近、开火窗口更窄、散布翻倍、连射更短、冷却更长；
- 我方受到的导弹 / 机炮 / 撞机伤害降至 45%；
- 坠机惩罚减轻：巡航 −50 分（原 −200），极速穿环 −2.5 秒（原 −6 秒），重生等待缩短到 1.2 秒；
- 导弹锁定速度提升 50%。

**② 超推狂暴（36 架全机增益，从安-225 到 X-15A-2 全部生效）**
- 推力 ×1.60、极速上限 ×1.25：开加力平飞约 1.58× 标称极速（例如歼-20 由 1.26× → 1.58×，约 560 → 885 m/s），起飞滑跑距离大幅缩短；
- 机动 ×1.35：俯仰 / 滚转 / 偏航速率与压坡度转向全面加强；
- 机体 HP ×1.50，受到的导弹 / 机炮 / 撞机伤害 ×0.70；
- 机炮间隔再 ×0.70（连射更密）且单发伤害 ×1.30；导弹冷却再 ×0.75（0.52 → 0.39 s），弹速 / 加速 / 追踪与伤害（×1.25）全面提升；
- 导弹锁定速度 ×1.6；
- 视觉反馈：加力尾焰更长更亮、加力时镜头 FOV 再放宽、节流条显示「加力 · 狂暴」。

### 36 种机型

| # | 机型 | 定位 | # | 机型 | 定位 |
| --- | --- | --- | --- | --- | --- |
| 01 | 安-225 梦想号 `HEAVY` | 六发超重型战略运输机 | 19 | 米格-31BM 猎狐犬 | 高空高速截击机 |
| 02 | 歼-20 威龙 | 重型隐身制空战斗机 | 20 | 苏-34 鸭嘴兽 | 战斗轰炸机 |
| 03 | 歼-16 潜龙 | 双座双发重型多用途战斗机 | 21 | 幻影 2000-5 | 单发三角翼制空战斗机 |
| 04 | 歼-10C 猛龙 | 单发轻型多用途战斗机 | 22 | JAS-39E 鹰狮 | 轻型多用途战斗机 |
| 05 | 歼-35A 鹘鹰 | 中型双发隐身多用途战斗机 | 23 | F-15EX 鹰 II | 重型制空战斗机 |
| 06 | F-22A 猛禽 | 第五代重型隐身制空战斗机 | 24 | F-16V 战隼 | 轻型多用途战斗机 |
| 07 | F-35A 闪电 II | 第五代单发隐身多用途战斗机 | 25 | F/A-18E 超级大黄蜂 | 舰载多用途战斗机 |
| 08 | 苏-57 重罪犯 | 俄罗斯第五代重型隐身战斗机 | 26 | F-117A 夜鹰 | 隐身攻击机 |
| 09 | 台风战斗机 | 双发鸭式三角翼多用途战斗机 | 27 | A-10C 雷电 II | 近距离空中支援攻击机 |
| 10 | 阵风战斗机 | 双发鸭式多用途战斗机 | 28 | B-2A 幽灵 `HEAVY` | 隐身飞翼战略轰炸机 |
| 11 | 歼-11B 应龙 | 重型制空战斗机 | 29 | 运-20B 鲲鹏 `HEAVY` | 四发重型战略运输机 |
| 12 | 歼-15T 飞鲨 | 舰载重型多用途战斗机 | 30 | 图-160M 白天鹅 `HEAVY` | 超音速战略轰炸机 |
| 13 | 歼-8F 长须鲸 | 高空高速截击机 | 31 | 米格-25PD 狐蝠 `HYPER` | 双发涡喷暴力截击机 |
| 14 | 歼-16D 咆哮狼 | 电子战战斗机 | 32 | SR-71A 黑鸟 `HYPER` | 极速高空侦察截击机 |
| 15 | 教练-10 猎鹰 | 高级教练 / 轻攻击机 | 33 | 苏-47 金雕 `HYPER` | 前掠翼超机动验证机 |
| 16 | 苏-27 侧卫 | 重型制空战斗机 | 34 | 歼-36 玄龙 `HYPER` | 三发无尾六代重型战斗机 |
| 17 | 苏-35S 超侧卫 | 超机动重型制空战斗机 | 35 | X-15A-2 火箭试验机 `HYPER` | 火箭动力高超音速试验机 |
| 18 | 米格-29 支点 | 前线制空战斗机 | 36 | F-14D 超级雄猫 `HYPER` | 舰载重型制空战斗机 |

- **36 架全部由 Blender 建模**：`tools/blender/` 的 Blender Python 脚本在 Blender 5.3 里生成网格对象（机身 + 起落架两个对象、共享 PBR 顶点属性材质、自定义法线），保存为 `assets/models/skyforge_models.blend` 并导出 `assets/models/skyforge_models.bin`（SFM1）；其中 01–10 与 B-2A 为手工机型（`sf_hc.py`），11–36 由**参数化规格表**（`AirSpec` → `air_specs.json` + `sf_spec.py`）生成：升力体机身、5 种座舱（气泡/串列/并排/运输机窗带/隐身小舱）、腹部盒 / 两侧盒 / DSI 进气道、主翼（上反/下反、翼尖吊舱、前掠翼、鸭翼）、单垂尾 / 双垂尾 / 外倾双垂尾 / V 尾 / T 尾 / 双尾撑 / **无垂尾**、单发 / 并列双发 / 宽间距双发 / 翼下或机身侧 2–4 发吊舱发动机 / **三发（两侧双发 + 机背中发）**、单轮 / 双轮 / 四轮小车起落架与专属涂装。
- B-2A 幽灵为单独手工建模的锯齿后缘飞翼（4 喷口 + 翼面小隆起座舱）。
- 四架重型机（安-225、B-2A、运-20B、图-160M）在列表里带橙色 `HEAVY` 徽标。
- 六架「超推」新机（31–36）在列表里带红色 `HYPER` 徽标。
- 每架飞机都有独立档案：尺寸、重量、乘员、动力、武器、6 项能力条与专属台词。

#### 六款「超推 HYPER」新机（31–36）

| # | 机型 | 定位 | 极速 | 推力 | 爽点 |
| --- | --- | --- | --- | --- | --- |
| 31 | 米格-25PD 狐蝠 | 双发涡喷暴力截击机 | 620 m/s | 32 | 亮钢机身 + 巨大方形进气道 + 双垂尾，皮实耐造（HP 120），直线莽穿 |
| 32 | SR-71A 黑鸟 | 极速高空侦察截击机 | 700 m/s | 36 | 全场第一速度、32.7 m 修长机身，8 导弹 + 6 热焰弹 |
| 33 | 苏-47 金雕 | 前掠翼超机动验证机 | 580 m/s | 31 | 前掠翼黑金涂装，机动 100 / 滚转 3.3 / 俯仰 1.5，近距狗斗主场 |
| 34 | 歼-36 玄龙 | 三发无尾六代重型战斗机 | 640 m/s | 35 | 无垂尾大三角翼 + 鸭翼 + 三台发动机三道尾焰，HP 135 的六边形战士 |
| 35 | X-15A-2 火箭试验机 | 火箭动力高超音速试验机 | 720 m/s | 42 | 全场第一推力（42），单发巨型喷口 + 橙色火焰，没有进气口的纯暴力火箭 |
| 36 | F-14D 超级雄猫 | 舰载重型制空战斗机 | 600 m/s | 34 | 宽间距双发 + 双垂尾 + 可变后掠翼造型，8 导弹 6 热焰弹的舰队防空核心 |

> 极速、推力为游戏内数值（极速单位 m/s；马赫数 = 速度 ÷ 340）。6 款新机均由 Blender 参数化脚本（`sf_spec.py`）生成，并新增了「无垂尾」与「三发」两种建模分支。

### 四张战区地图

在机库左侧面板底部「战区地图」一栏选择（`Tab` 循环 / `1`–`4` 直选 / 鼠标点击）。HUD 顶栏左侧显示当前战区徽标，右下角雷达按该战区实际岛屿轮廓绘制。

| # | 战区 | 地貌与光照 | 岛屿 |
| --- | --- | --- | --- |
| 1 | **曙光群岛** | 翠岛、雪峰、赤岩与雾岛错落的热带群岛，随模式切换黎明 / 黄昏 / 正午三套光照 | 曙光岛、翡翠环礁、天柱峰、赤岩岛、雾隐岛（5 座混合地貌） |
| 2 | **北境冰原** | 五座终年积雪的冰峰刺破铅蓝色海面，空气清冽、能见度极高（冰原晴空） | 霜牙主岛、冰穹峰、白鲸礁、裂冰峡、永冻原（5 座雪峰） |
| 3 | **赤岩熔漠** | 层层台地与风蚀柱林染成赭红，夕阳把海面烤成铜色，沙尘薄雾压低能见度（赤漠落日） | 赤岩台地、丹霞岛、火焰山、风蚀柱林（4 座红岩）+ 月牙绿洲（环礁） |
| 4 | **幽蓝夜海** | 深蓝月夜配一轮冷月，月光把雾岛山脊与环礁照成银蓝色，海面铺开一条月光浪线（极夜冷月） | 幽影主岛、月蚀峰、雾岛（3 座雾岛）+ 星环礁、磷光环礁（2 座环礁） |

- 每张地图都有独立的 8 个航点（三种模式共用）、地形网格、云层分布与高度（种子、云团数量、海拔区间各不相同）以及专属配色。
- 切换地图后，菜单与出击会即时切换对应的地形、云层与天空环境；敌方 AI、雷达、撞山判定、回合逻辑全部按当前地图计算。
- 三种模式与四张地图可自由组合（共 12 种玩法组合）。

### 画面与技术

- **渲染管线（自研，wgpu 26 / WGSL）**：HDR（RGBA16F）× 4× MSAA 主场景 → 泛光链（亮部提取 + 两级高斯模糊）→ ACES 色调映射与调色（对比度 / 饱和 / 暗角 / 胶片颗粒 / 色散）→ 2D UI 叠加层。
- **光追风格特效**：
  - 海面**实时平面反射**（半分辨率镜像 pass，含天空 / 岛屿 / 战机倒影与日落波光），`G` 可开关对比；
  - 2048² 软阴影（PCF 采样）；
  - 程序化 HDR 天空：太阳盘 + 大气辉光 + 卷云；曙光群岛三套时段配色 + 冰原晴空 / 赤漠落日 / 极夜冷月三套战区配色（共 6 套）；
  - 体积感云团 billboard、尾焰 / 加力蓝焰、热焰弹、曳光弹、导弹烟迹、撞击水花烟雾；
  - 机库场景：圆形发光平台、灯柱、轮转展示台与切机摆动动画（平台尺寸随机型体量自适应）。
- **多地图渲染**：静态网格槽位 92 个——4 张地形网格 + 36 套玩家机体 / 起落架 + 4 套敌机机体 / 起落架 + 基地 / 雷达 / 航点环 / 机库 / 导弹 / 海面；全部机体网格来自 Blender 导出的模型资产（`skyforge_models.bin`，40 条目约 7.4 MB），缺失时回退到旧的程序化建模。
- **跨平台**：同一份 `lib.rs` 共享 crate 同时编译为 Windows 原生 exe（`main.rs` → `desktop_main`）与 Android 原生库 `libskyforge.so`（`android_main`，`#[no_mangle]` 导出给 NativeActivity）；Android 上 wgpu 使用 Vulkan 后端，并自动回退 OpenGL ES。
- **飞行模型**：升力 / 阻力 / 推力 / 失速、起落架与地面滑跑、跑道约束、加力推力（节流 > 93% 额外 +60% 推力）、G 载荷与过载提示、地形撞海 / 撞山判定、空中重生；压坡度协调转弯。
- **战斗**：机炮（射速 / 散布 / 命中率统计）、锁定式空空导弹（锁定环 / 目标框 / 锁定音）、来袭导弹告警 RWR、热焰弹诱骗、敌机 AI（巡航 / 追踪 / 规避）、波次生成、得分与评级（S/A/B/C/D 与评语）。
- **界面**：内嵌中文字体渲染的矢量 HUD（速度 / 马赫 / 高度 / 垂直速度 / G / 节流 / 加力条 / 航向罗盘 / 武器卡 / 雷达 / 准星 / 锁定环 / 告警横幅 / Toast / 提示条 / 任务进度），主菜单（可滚动机型列表 + 滚动条 + 战区地图条）、暂停、帮助、结算弹层全部为程序化绘制。

### Blender 建模管线

- **脚本目录 `skyforge-rt/tools/blender/`**：
  - `build_skyforge_models.py`：入口，在 Blender 5.3 无界面模式下运行（`blender -b --factory-startup --python …`）；
  - `sf_core.py`：向量 / 矩阵、材质角色与网格构建器（放样机身、机翼、尾翼、盒体、圆柱、椭球等图元）；
  - `sf_hc.py`：10 架手工机型（安-225、歼-20、歼-16、歼-10C、歼-35A、F-22A、F-35A、苏-57、台风、阵风）+ B-2A；
  - `sf_spec.py` + `air_specs.json`：11–36 参数化机型（规格表由 `cargo test dump_air_specs_and_stats` 从 `data.rs` 导出，保证与机型数据一致）。
- **输出**：
  - `assets/models/skyforge_models.blend`：Blender 源文件，40 个机体对象（每架分机身 / 起落架两个对象，共享顶点属性 PBR 材质 `Skyforge_PBR`），可在 Blender 里继续编辑；
  - `assets/models/skyforge_models.bin`：SFM1 二进制资产（40 条目：36 架玩家机 + 4 架「赤隼」敌机涂装，7,403,988 字节），由 `include_bytes!` 同时编进 exe 与 apk。
- **重新生成**：

```powershell
cd skyforge-rt
blender.exe -b --factory-startup --python tools\blender\build_skyforge_models.py -- --out-bin assets\models\skyforge_models.bin --out-blend assets\models\skyforge_models.blend
# 如改动了机型规格表，先重新导出 air_specs.json：
$env:SF_SPECS_OUT = "tools\blender\air_specs.json"; cargo test --release dump_air_specs_and_stats -- --nocapture
```

- **运行时接入**：`src/gfx/blender_models.rs` 解析 SFM1 → `MeshBuilder`；`lib.rs` 的 `upload_static` 优先使用 Blender 模型，缺失条目时回退到 `models.rs` 的程序化建模。单元测试 `parses_asset`、`matches_procedural` 校验 Blender 网格与原程序化几何逐顶点一致（最大误差 < 3e-4）。

### 工程结构与构建

```
skyforge-rt/
├─ Cargo.toml
├─ assets/
│  ├─ models/skyforge_models.bin     Blender 导出模型资产（SFM1，编译期内嵌进 exe 与 apk）
│  ├─ models/skyforge_models.blend   Blender 源文件（40 个机体对象）
│  └─ simhei.ttf                     内嵌中文字体
├─ tools/blender/                    Blender 建模脚本与参数化规格表（见上一节）
├─ android/
│  ├─ AndroidManifest.xml
│  ├─ res/mipmap-xxxhdpi/ic_launcher.png  应用图标
│  └─ build_apk.ps1                  APK 打包签名脚本（aapt2 + zipalign -P 16 + apksigner）
└─ src/
   ├─ lib.rs         共享 crate 根：状态机、输入（键鼠 / 触控）、相机、场景 / FX 组装、每帧渲染调度、android_main
   ├─ main.rs        Windows 入口（调用 desktop_main）
   ├─ screens.rs     菜单 / HUD / 暂停 / 帮助 / 结算 / 触控 HUD 全部 2D 界面（含列表滚动窗口与地图条）
   ├─ ui.rs          2D 顶点批处理 + 字体图集（ab_glyph）
   ├─ flight.rs      飞行动力学与输入
   ├─ combat.rs      任务逻辑：武器、锁定、敌机 AI、波次、计分、评级、按地图取航点
   ├─ data.rs        36 种机型数据、三种模式、4 张战区地图（岛屿/航点/配色/云参数）、环境配色
   ├─ models.rs      程序化飞机建模（作为 Blender 资产缺失时的回退；同时导出参数化机型规格）
   ├─ world.rs       多地图地形/云层/基地跑道/海面/航点环/机库平台（ACTIVE_MAP 活动地图）
   ├─ audio.rs       cpal 实时合成音效（默认静音；Android 上为静音实现）
   ├─ mathx.rs       glam 辅助
   └─ gfx/
      ├─ blender_models.rs  SFM1 模型资产解析（aircraft(index, enemy)）
      ├─ mesh.rs            网格构建器
      ├─ render.rs          wgpu 渲染器（槽位管理 / 阴影 / 反射 / 主场景 / 泛光 / 合成 / UI 管线）
      └─ shaders/*.wgsl     scene / sky / ocean / fx / shadow / post / composite / ui
```

构建与测试：

```powershell
cd skyforge-rt
cargo build --release      # 产物：target\release\SkyforgeRT.exe
cargo test --release       # 飞行模型单元测试 + Blender 模型资产解析 / 与原程序化几何一致性测试
```

Android 交叉编译与打包（需要 JDK 21、Android SDK Platform 36、Build-Tools 36.0.0、NDK 28 clang 工具链，以及 `rustup target add aarch64-linux-android`）：

```powershell
# 设置好 NDK 的 linker / CC / CXX / AR 环境变量后：
cargo build --release --target aarch64-linux-android --lib   # 产物：target\aarch64-linux-android\release\libskyforge.so
pwsh -NoProfile -File android\build_apk.ps1                    # 打包并签名 SkyforgeRT.apk（输出到工程上一级目录）
```

APK 信息：包名 `io.github.gw6767.skyforge`，应用名「追光长空」，minSdk 26 / targetSdk 36，仅 `arm64-v8a`，v2 + v3 签名，16 KB 页对齐（`zipalign -P 16`）。签名 keystore 只保留在本地，不随仓库公开。

依赖版本（均已锁定）：`wgpu =26.0.1`、`winit =0.30.13`、`glam =0.30.9`、`bytemuck =1.23.0`、`cpal =0.15.3`、`ab_glyph =0.2.33`、`pollster =0.4.0`。

GitHub 仓库：<https://github.com/6767-gw/game-1>（GitHub Pages：<https://6767-gw.github.io/game-1/> ，`main` 分支根目录部署）

仓库根目录布局：

```
game-1/
├─ README.md          本说明（中英双语）
├─ SkyforgeRT.exe     可直接运行的 Windows 可执行文件（内嵌 Blender 模型资产）
└─ SkyforgeRT.apk     Android 安装包（arm64-v8a，内嵌同一份 Blender 模型资产）
```

> 本版本文件校验（SHA-256）：
> - `SkyforgeRT.exe`（23,972,864 字节）：`0115CDC82A9F0755B2B616AA3AF5C753F1C21C3F75AAFFF26C94035D32B47744`
> - `SkyforgeRT.apk`（22,946,295 字节）：`F33608CCFE34AE13BE8DE7AC1EBAC34E1BF579BE1D698D0C4944F1DCF8D0ACC2`

### 说明与已知限制

- 游戏**默认静音**（Windows 版按 `M` 开启合成音效：引擎轰鸣、加力、锁定音、告警、机炮与 UI 音）；**Android 版无音频输出**（静音运行）。
- **Android 版尚未在真机 / 模拟器上实测**：交叉编译、APK 结构、ELF 16 KB 页对齐、v2/v3 签名校验均已通过，但触控手感与各厂商 GPU 驱动（Vulkan / GLES 3.0）兼容性未经实机验证。
- Blender 导出的模型网格与原程序化几何逐顶点一致（最大误差 < 3e-4），画面观感与原版相同；要改造型请修改 `tools/blender/` 脚本后重新导出。
- 座舱视角为简化的机头视角（无独立座舱内饰建模）。
- 制空对抗中任何原因的坠机都会显示为「座机被敌机击落」的失败文案。
- 机库展示台会缓慢自转，超重型机（安-225 / B-2A / 运-20B / 图-160M）转到机头正对镜头时在画面中会显大，属正常透视效果；可拖动鼠标把视角转开。
- 多张战区地图的 3 套「模式时段光照」只作用于「曙光群岛」；冰原 / 熔漠 / 夜海各有独立固定的天空与光照。
- 若运行异常，可查看 exe 同目录 `skyforge_rt.log`（含按键事件与 panic 信息）；Android 版日志位于应用内部存储 `/data/data/io.github.gw6767.skyforge/files/skyforge_rt.log`。

### 声明

- 本作是个人兴趣向的虚构游戏作品；机型名称、尺寸与性能多为艺术化、简化处理，所有模型均为 Blender 脚本建模的风格化近似，与任何飞机制造商、军方或组织无关，也不构成对真实装备性能的描述。
- 游戏内不含任何联网、内购或数据收集功能。

---

<a id="english"></a>

## English

### Overview

**Skyforge RT** (追光长空) is a 3D flight combat game written from scratch in Rust (`wgpu 26` + `winit 0.30`) with all aircraft modelled in Blender, shipping as both a **Windows executable** and an **Android APK**:

- **36 playable aircraft** — from the J-10C and F-22A to the An-225, B-2A and Tu-160M, plus six high-thrust "HYPER" showstoppers (MiG-25PD, SR-71A, Su-47, J-36, X-15A-2, F-14D); each has its own **Blender-modelled** 3D model, dimensions, flight parameters and six stat bars.
- **One model asset, two platforms** — the Windows exe and the Android apk embed the very same Blender-exported asset `skyforge_models.bin` at compile time (40 airframe entries: 36 player aircraft + 4 Red Falcon enemy liveries, ~7.4 MB), so both look identical.
- **4 theatre maps** — Dawn Archipelago, Frostfall Reach, Ember Mesa and Nocturne Sea, each with its own terrain, islands, waypoints, clouds and sky palette.
- **3 game modes** — Cruise Training / Air Superiority / Time Attack, freely combinable with any map (12 combinations).
- **Ray-traced-style visuals** — real-time planar sea reflections, soft shadows, HDR + 4× MSAA, two-stage bloom, ACES tone mapping, procedural HDR sky and volumetric clouds.
- **Zero external assets** — no image, model or font files: aircraft meshes are an embedded Blender binary asset, and everything else is generated procedurally at startup.

### Highlights

- Custom WGSL render pipeline: shadows → planar reflection → HDR scene → bloom → tone mapping / grading → 2D UI overlay.
- Bank-to-turn flight: `A` / `D` rolls into a bank (up to ~57°) and turns coordinately, levelling out automatically on release; disable flight assist for free rolling.
- Complete air-combat loop: cannon, lock-on air-to-air missiles, incoming-missile warning (RWR), flare decoys, enemy AI (patrol / pursue / evade), two enemy waves, S/A/B/C/D rating.
- Infinite ammo — cannon, missiles and flares only need cooldown, counts never drop.
- **Double afterburner thrust + halved weapon cooldowns** — above 93% throttle the afterburner bonus went from +30% to +60% of rated thrust, so full-afterburner level speed is now ~1.26× listed vmax (was 1.14×); the cannon interval is halved and the missile launch cooldown drops from 1.05 s to 0.52 s.
- **Author code `7878` cycles three tiers** — Standard → "Author Mode" (**infinite cannon + thrust 129**) → "Overdrive" (a buff for all 36 aircraft) → Standard.
- **Blender modelling pipeline** — scripts under `tools/blender/` build all 36 aircraft (plus 4 Red Falcon enemy liveries) in Blender 5.3, producing an editable `.blend` source and `skyforge_models.bin` (SFM1), which is compiled into both the exe and the apk via `include_bytes!`.
- **Android touch build** — floating virtual stick + 6-button touch HUD, and an "Author code 7878" button on the pause screen so the three tiers work without a keyboard.
- Procedurally synthesized audio (muted by default on Windows, one-key toggle; the Android build runs silent).
- Draggable 3D hangar turntable whose platform scales with the aircraft's size.

### Running

Just double-click `SkyforgeRT.exe`; the hangar menu is ready within a few seconds (uploading the 40 embedded Blender models takes about 2 seconds).

- OS: Windows 10 / 11 x64 with a Vulkan- or DX12-capable GPU (developed and tested on an RX 580 at 1920×1080).
- The window starts at 1600×900; press `F11` or click "全屏" (Fullscreen) to toggle borderless fullscreen.
- **Starts muted** (no music, no sound effects). Press `M` or click "音效" (Sound) to enable.
- On first launch a `skyforge_rt.log` file is created next to the executable (startup, mission start, key presses, errors).

#### Android build (APK)

Download and install `SkyforgeRT.apk` (requires Android 8.0+, arm64-v8a device with a Vulkan or OpenGL ES 3.0 driver).

- Launches in landscape straight into the hangar: drag with one finger in the 3D view to rotate it, tap to pick aircraft / mode / map, then tap "开始飞行" (Start) to sortie.
- In flight the HUD is touch-driven: press anywhere on the left half of the screen to summon a **floating virtual stick** (left / right = roll and bank-to-turn, up / down = pitch); six round buttons sit at the bottom right (cannon, missile, flares, afterburner, decelerate, camera); the pause button is at the top left.
- The pause screen has an "作者码 7878" button at the bottom left; each tap cycles one tier (Standard → Author Mode → Overdrive) and the label changes to "作者码 · 低难度" / "作者码 · 超推狂暴" accordingly.
- The Android build runs **silent** (the audio module is disabled on Android).
- **Known limitation**: the APK has been cross-compiled, signed (v2 + v3) and verified for 16 KB page alignment, but the development environment had no Android device or emulator, so **it has not been run on real hardware yet** — please open an issue if it fails to start.

### Controls

#### Hangar menu

| Action | Keys |
| --- | --- |
| Select aircraft (36) | `↑` / `↓` or `W` / `S`, or click the left-hand list (10 rows visible, auto-scrolls, scrollbar on the right) |
| Switch mode (3) | `←` / `→` or `A` / `D`, or click the mode cards at the bottom |
| Switch theatre map (4) | `Tab` cycles, `1`–`4` selects directly, or click the map strip at the bottom-left |
| Start mission | `Enter` / `Space`, or click the start button |
| Rotate the hangar view | Click and drag inside the 3D view |
| Help / Fullscreen / Sound | Top-right buttons, or `H` / `F11` / `M` |

#### In flight

| Action | Keys |
| --- | --- |
| Pitch | `S` / `↓` nose up, `W` / `↑` nose down |
| Turn (bank) | `A` / `D` or `←` / `→` — with flight assist on, banks and turns coordinately, auto-levels on release; with assist off, raw roll |
| Rudder | `Q` / `E` |
| Throttle | `Shift` afterburner / `Ctrl` decelerate |
| Airbrake | `X` |
| Cannon | `Space` (hold to fire) |
| Air-to-air missile | `F` (keep the reticle on a target to build lock, then launch) |
| Flares | `C` (release when a missile is incoming) |
| Camera | `T` (chase / cockpit / wide) |
| Pause | `Esc` or `P` |
| Ray-traced reflection on/off | `G` |
| Flight assist on/off | `V` (bank-to-turn / auto-level / low-altitude protection) |
| Invert pitch | `I` |
| Mute / unmute | `M` |
| Help | `H` |
| Fullscreen / windowed | `F11` |

#### Result screen

`R` / `Enter` to retry, `Esc` to return to the hangar (or click the buttons).

#### Touch controls (Android build)

| Action | Touch |
| --- | --- |
| Rotate the hangar view | Drag with one finger in the 3D view |
| Select aircraft / mode / map / start | Tap the corresponding buttons |
| Pitch | Press anywhere on the left half to summon the floating virtual stick: push up = nose up (same as `S` / `↓`), pull down = nose down |
| Turn (roll) | Stick left / right = roll and bank-to-turn (same as `A` / `D`) |
| Cannon | "机炮" button (bottom right), hold for continuous fire |
| Missile | "导弹" button (bottom right) |
| Flares | "热焰" button (bottom right) |
| Afterburner / decelerate | Hold the "加力" / "减速" buttons (bottom right) |
| Camera | "视角" button (bottom right) |
| Pause / resume | Pause button at the top left |
| Author code (3 tiers) | "作者码 7878" button at the bottom left of the pause screen — one tap per tier |

### Game modes

| Mode | Objective |
| --- | --- |
| **01 Cruise Training** | Fly through 8 waypoints to practise take-off, landing and turns. Complete all waypoints for a rating; crashing costs points and respawns you mid-air. |
| **02 Air Superiority** | Two waves of "Red Falcon" enemies. They enter the airspace and launch missiles (the HUD shows an incoming-missile warning and range); evade with `C` flares and lock on with `F` to shoot them down. Clear both waves to win; being shot down fails the mission. |
| **03 Time Attack** | 95 seconds on the clock — pass as many waypoints as possible. The countdown starts at lift-off; each crash costs 6 seconds; remaining time is converted into bonus score. |

> On Dawn Archipelago the three modes use three times of day: Cruise = dawn, Air Superiority = dusk, Time Attack = noon. The other three theatres each have their own fixed lighting and sky palette.

**Infinite ammo**: cannons, missiles and flares are unlimited (HUD counts stay full); only launch cooldowns apply.

### Author code 7878 (three-tier cycle)

Type `7` `8` `7` `8` (top row or numpad) in the **hangar menu** or on the **pause screen**; each entry cycles one step:

| Tier | Top-bar badge | What it does |
| --- | --- | --- |
| 0 · Standard | — | Default difficulty |
| 1 · Author Mode (infinite cannon + thrust 129) | green "作者模式 · 无限机炮" badge (pause-panel badge reads "作者模式 · 无限机炮 · 推力129") | Easier enemies + infinite cannon + thrust 129 on every airframe (below) |
| 2 · Overdrive | orange "超推狂暴 · 36 架全机增益" badge | Buffs every one of the 36 airframes (below) |

The active tier is shown immediately in the hangar top bar, the HUD top strip ("作者模式 · 无限机炮 · 推力129" / "超推狂暴") and the pause-panel badge. Toggling mid-flight from the pause screen re-bases the hull HP to the new maximum while keeping the current damage percentage.

**① Author Mode (infinite cannon + thrust 129)**
- **Infinite cannon** — the gun cooldown is wiped: hold the trigger for continuous twin-barrel fire (60 bursts ≈ 120 rounds per second, frame-rate independent); the HUD weapon card reads "无限连射" and no cooldown ever applies.
- **Thrust 129** — rated thrust is pinned to 129 on every airframe (the stock maximum is the X-15A-2's 42), so take-off rolls and acceleration are near-instant (top speed still obeys the 1.28× vmax clamp).
- Enemy HP −30%, slower speed and turn rate; enemy missile salvos capped at 1 with roughly double the launch interval, slower and shorter-lived missiles.
- Enemy cannon range is shorter, firing windows narrower, spread doubled, bursts shorter and cooldowns longer.
- Damage taken by the player from missiles / cannon / collisions drops to 45%.
- Crash penalties are reduced: Cruise −50 points (from −200), Time Attack −2.5 s (from −6 s), respawn delay down to 1.2 s.
- Missile lock speed +50%.

**② Overdrive (all 36 aircraft, from the An-225 to the X-15A-2)**
- Thrust ×1.60 and top-speed cap ×1.25: full-afterburner level speed reaches ~1.58× listed vmax (e.g. the J-20 goes from 1.26× to 1.58×, roughly 560 → 885 m/s), and take-off rolls get much shorter.
- Agility ×1.35: pitch / roll / yaw rates and banked turns.
- Hull HP ×1.50 and incoming missile / cannon / collision damage ×0.70.
- Cannon interval ×0.70 with ×1.30 damage per round; missile cooldown ×0.75 (0.52 → 0.39 s) with faster, more agile and harder-hitting (×1.25) missiles.
- Missile lock speed ×1.6.
- Visual feedback: longer, brighter afterburner plumes, wider camera FOV under afterburner, and the throttle bar reads "加力 · 狂暴".

### 36 aircraft

| # | Aircraft | Role | # | Aircraft | Role |
| --- | --- | --- | --- | --- | --- |
| 01 | An-225 Mriya `HEAVY` | Six-engine ultra-heavy strategic airlifter | 19 | MiG-31BM Foxhound | High-altitude high-speed interceptor |
| 02 | J-20 Chengdu | Heavy stealth air-superiority fighter | 20 | Su-34 Fullback | Fighter-bomber |
| 03 | J-16 | Twin-seat, twin-engine heavy multirole fighter | 21 | Mirage 2000-5 | Single-engine delta-wing fighter |
| 04 | J-10C | Single-engine light multirole fighter | 22 | JAS-39E Gripen | Light multirole fighter |
| 05 | J-35A | Medium twin-engine stealth multirole fighter | 23 | F-15EX Eagle II | Heavy air-superiority fighter |
| 06 | F-22A Raptor | 5th-gen heavy stealth air-superiority fighter | 24 | F-16V Fighting Falcon | Light multirole fighter |
| 07 | F-35A Lightning II | 5th-gen single-engine stealth multirole fighter | 25 | F/A-18E Super Hornet | Carrier-based multirole fighter |
| 08 | Su-57 Felon | Russian 5th-gen heavy stealth fighter | 26 | F-117A Nighthawk | Stealth attack aircraft |
| 09 | Eurofighter Typhoon | Twin-engine canard-delta multirole fighter | 27 | A-10C Thunderbolt II | Close air support attack aircraft |
| 10 | Dassault Rafale | Twin-engine canard multirole fighter | 28 | B-2A Spirit `HEAVY` | Stealth flying-wing strategic bomber |
| 11 | J-11B | Heavy air-superiority fighter | 29 | Y-20B Kunpeng `HEAVY` | Four-engine heavy strategic airlifter |
| 12 | J-15T Flying Shark | Carrier-based heavy multirole fighter | 30 | Tu-160M White Swan `HEAVY` | Supersonic strategic bomber |
| 13 | J-8F Finback | High-altitude high-speed interceptor | 31 | MiG-25PD Foxbat `HYPER` | Twin-engine turbojet brute-force interceptor |
| 14 | J-16D Growler | Electronic-warfare fighter | 32 | SR-71A Blackbird `HYPER` | Ultimate-speed high-altitude recon interceptor |
| 15 | JL-10 Falcon | Advanced trainer / light attack aircraft | 33 | Su-47 Berkut `HYPER` | Forward-swept-wing super-agility demonstrator |
| 16 | Su-27 Flanker | Heavy air-superiority fighter | 34 | J-36 `HYPER` | Tri-engine tailless 6th-gen heavy fighter |
| 17 | Su-35S Super Flanker | Super-maneuverable heavy fighter | 35 | X-15A-2 `HYPER` | Rocket-powered hypersonic testbed |
| 18 | MiG-29 Fulcrum | Frontline air-superiority fighter | 36 | F-14D Super Tomcat `HYPER` | Carrier-based heavy fleet defender |

- **All 36 aircraft are modelled in Blender**: the Blender Python scripts under `tools/blender/` build mesh objects in Blender 5.3 (two objects per aircraft — airframe + landing gear — sharing a vertex-attribute PBR material, with custom normals), save `assets/models/skyforge_models.blend` and export `assets/models/skyforge_models.bin` (SFM1). Aircraft 01–10 and the B-2A are hand-modelled (`sf_hc.py`); 11–36 come from the **parametric spec table** (`AirSpec` → `air_specs.json` + `sf_spec.py`): blended fuselage lofts, 5 canopy styles (bubble / tandem / side-by-side / transport window band / stealth hump), box / side-box / DSI intakes, wings (anhedral/dihedral, wingtip pods, forward-swept wings, canards), single / twin / canted twin / V-tail / T-tail / twin-boom / **tailless** tails, single / paired / wide-spaced twin / podded 2–4 engine layouts / **triple engines (two flanking + one dorsal centre)**, single / dual / four-wheel bogie landing gear and dedicated liveries.
- The B-2A Spirit is a separately hand-modelled flying wing with a sawtooth trailing edge (4 exhausts + small cockpit hump).
- The four heavies (An-225, B-2A, Y-20B, Tu-160M) carry an orange `HEAVY` badge in the list.
- The six "HYPER" newcomers (31–36) carry a red `HYPER` badge in the list.
- Every aircraft has its own dossier: dimensions, weight, crew, powerplant, weapons, six stat bars and a quote.

#### Six "HYPER" high-thrust newcomers (31–36)

| # | Aircraft | Role | Top speed | Thrust | What makes it fun |
| --- | --- | --- | --- | --- | --- |
| 31 | MiG-25PD Foxbat | Twin-engine turbojet brute-force interceptor | 620 m/s | 32 | Bright-steel airframe, huge boxy intakes, twin tails and a tough HP 120 hull — point it straight and punch through |
| 32 | SR-71A Blackbird | Ultimate-speed high-altitude recon interceptor | 700 m/s | 36 | Fastest aircraft in the game, 32.7 m sleek black fuselage, 8 missiles + 6 flares |
| 33 | Su-47 Berkut | Forward-swept-wing super-agility demonstrator | 580 m/s | 31 | Black-and-gold forward-swept wings, agility 100 / roll 3.3 / pitch 1.5 — born for close-in dogfights |
| 34 | J-36 | Tri-engine tailless 6th-gen heavy fighter | 640 m/s | 35 | Tailless blended delta with canards and three engines burning three flame plumes; an all-round hexagon fighter with HP 135 |
| 35 | X-15A-2 | Rocket-powered hypersonic testbed | 720 m/s | 42 | Highest thrust in the game (42), single giant rocket nozzle with orange flame — pure brute force with no intakes |
| 36 | F-14D Super Tomcat | Carrier-based heavy fleet defender | 600 m/s | 34 | Wide-spaced twin engines, twin tails and swing-wing silhouette; 8 missiles and 6 flares guarding the fleet |

> Top speed and thrust are in-game values (speed in m/s; Mach = speed ÷ 340). All six newcomers are built by the Blender parametric script (`sf_spec.py`), which gained two new branches: **tailless** tails and **triple** engines.

### Four theatre maps

Pick a map on the "战区地图" (theatre) strip at the bottom of the left panel in the hangar (`Tab` to cycle, `1`–`4` for direct selection, or click). The HUD shows the current theatre badge at the left of the top bar, and the radar draws the real island outlines of that theatre.

| # | Theatre | Terrain & lighting | Islands |
| --- | --- | --- | --- |
| 1 | **Dawn Archipelago** | Mixed tropical isles — green islands, snow peaks, red rock and mist; lighting follows the mode: dawn / dusk / noon | Dawn Island, Emerald Atoll, Sky Pillar, Red Rock Island, Mistveil Island (5 mixed) |
| 2 | **Frostfall Reach** | Five year-round snow peaks piercing a lead-blue sea, crisp air and very high visibility (Frost Clear Sky) | Frostfang, Ice Dome Peak, White Whale Reef, Rift Ice Gorge, Permafrost Plain (5 snow peaks) |
| 3 | **Ember Mesa** | Terraced mesas and wind-eroded pillar forests dyed ochre-red; the sunset turns the sea copper and dust haze lowers visibility (Ember Sunset) | Ember Mesa, Danxia Island, Flame Mountain, Wind Pillars (4 red-rock) + Crescent Oasis (atoll) |
| 4 | **Nocturne Sea** | Deep-blue moonlit night with a cold moon; moonlight paints the mist-island ridges and atolls silver-blue and lays a glitter path across the sea (Polar Night Moon) | Shadow Isle, Eclipse Peak, Mist Island (3 mist) + Star Ring Atoll, Phosphor Atoll (2 atolls) |

- Every map has its own 8 waypoints (shared by the three modes), terrain mesh, cloud distribution and altitude band (different seeds, cluster counts and altitude ranges) and its own palette.
- Switching a map immediately swaps terrain, clouds and sky for both the hangar and the sortie; enemy AI, radar, terrain-crash checks and round logic all follow the active map.
- All 3 modes work on all 4 maps (12 combinations).

### Graphics & tech

- **Custom render pipeline (wgpu 26 / WGSL)**: HDR (RGBA16F) × 4× MSAA scene → bloom chain (bright-pass + two-stage Gaussian blur) → ACES tone mapping & grading (contrast / saturation / vignette / film grain / chromatic aberration) → 2D UI overlay.
- **Ray-traced-style effects**:
  - Real-time **planar sea reflection** (half-resolution mirror pass with sky / islands / aircraft reflections and sun glitter); toggle with `G`.
  - 2048² soft shadows (PCF sampling).
  - Procedural HDR sky: sun disc + atmospheric glow + cirrus; 3 time-of-day palettes for Dawn Archipelago plus Frost Clear Sky / Ember Sunset / Polar Night Moon (6 palettes in total).
  - Volumetric billboard clouds, exhaust and afterburner plumes, flares, tracers, missile smoke trails, splash and debris FX.
  - Hangar scene: glowing circular platform, light masts, rotating turntable and aircraft-switch swing animation (platform size adapts to the aircraft).
- **Multi-map rendering**: 92 static mesh slots — 4 terrain meshes + 36 player airframes / gear sets + 4 enemy airframes / gear sets + base / radar / waypoint rings / hangar / missiles / ocean; every aircraft mesh comes from the Blender-exported asset (`skyforge_models.bin`, 40 entries, ~7.4 MB), falling back to the legacy procedural builder if an entry is missing.
- **Cross-platform**: the same shared crate `lib.rs` compiles to a native Windows exe (`main.rs` → `desktop_main`) and to the Android native library `libskyforge.so` (`android_main`, exported `#[no_mangle]` for NativeActivity); on Android wgpu uses the Vulkan backend with automatic OpenGL ES fallback.
- **Flight model**: lift / drag / thrust / stall, landing gear and ground roll, runway constraints, afterburner thrust (+60% above 93% throttle), G-load and overload cues, terrain / sea crash detection, mid-air respawn, bank-to-turn coordination.
- **Combat**: cannon (fire rate / spread / hit statistics), lock-on air-to-air missiles (lock ring / target box / lock tone), RWR incoming-missile warning, flare decoys, enemy AI (patrol / pursue / evade), wave spawning, scoring and S/A/B/C/D rating with remarks.
- **UI**: vector HUD rendered with an embedded Chinese/English glyph font (speed / Mach / altitude / vertical speed / G / throttle / afterburner bar / heading compass / weapon cards / radar / reticle / lock ring / warning banners / toasts / hints / mission progress). The main menu (scrollable aircraft list + scrollbar + theatre strip), pause, help and result overlays are all drawn procedurally.

### Blender modelling pipeline

- **Scripts in `skyforge-rt/tools/blender/`**:
  - `build_skyforge_models.py` — entry point, run headless via `blender -b --factory-startup --python …`;
  - `sf_core.py` — vectors / matrices, material roles and the mesh builder (lofted fuselages, wings, fins, boxes, cylinders, ellipsoids, …);
  - `sf_hc.py` — 10 hand-modelled aircraft (An-225, J-20, J-16, J-10C, J-35A, F-22A, F-35A, Su-57, Typhoon, Rafale) + B-2A;
  - `sf_spec.py` + `air_specs.json` — the 11–36 parametric aircraft (the spec table is dumped from `data.rs` by `cargo test dump_air_specs_and_stats`, so it stays in sync with the aircraft data).
- **Outputs**:
  - `assets/models/skyforge_models.blend` — Blender source file with 40 airframe objects (each split into airframe + landing-gear objects sharing the vertex-attribute PBR material `Skyforge_PBR`), editable in Blender;
  - `assets/models/skyforge_models.bin` — SFM1 binary asset (40 entries: 36 player + 4 Red Falcon enemy liveries, 7,403,988 bytes) embedded into both exe and apk via `include_bytes!`.
- **Regenerate**:

```powershell
cd skyforge-rt
blender.exe -b --factory-startup --python tools\blender\build_skyforge_models.py -- --out-bin assets\models\skyforge_models.bin --out-blend assets\models\skyforge_models.blend
# after editing the aircraft spec table, re-dump air_specs.json first:
$env:SF_SPECS_OUT = "tools\blender\air_specs.json"; cargo test --release dump_air_specs_and_stats -- --nocapture
```

- **Runtime hook-up**: `src/gfx/blender_models.rs` parses SFM1 → `MeshBuilder`; `upload_static` in `lib.rs` prefers the Blender model and falls back to the procedural `models.rs` builder when an entry is missing. Unit tests `parses_asset` and `matches_procedural` verify the Blender mesh matches the original procedural geometry vertex-for-vertex (max error < 3e-4).

### Project layout & build

```
skyforge-rt/
├─ Cargo.toml
├─ assets/
│  ├─ models/skyforge_models.bin     Blender-exported model asset (SFM1, embedded into exe & apk at compile time)
│  ├─ models/skyforge_models.blend   Blender source file (40 airframe objects)
│  └─ simhei.ttf                     embedded CJK font
├─ tools/blender/                    Blender modelling scripts & parametric spec table (see previous section)
├─ android/
│  ├─ AndroidManifest.xml
│  ├─ res/mipmap-xxxhdpi/ic_launcher.png  app icon
│  └─ build_apk.ps1                  APK packaging/signing script (aapt2 + zipalign -P 16 + apksigner)
└─ src/
   ├─ lib.rs         shared crate root: state machine, input (keyboard/mouse + touch), camera, scene/FX assembly, per-frame rendering, android_main
   ├─ main.rs        Windows entry point (calls desktop_main)
   ├─ screens.rs     menu / HUD / pause / help / result / touch HUD 2D screens (incl. scrolling list window & theatre strip)
   ├─ ui.rs          2D vertex batching + glyph atlas (ab_glyph)
   ├─ flight.rs      flight dynamics & controls
   ├─ combat.rs      mission logic: weapons, lock-on, enemy AI, waves, scoring, rating, per-map waypoints
   ├─ data.rs        36 aircraft definitions, 3 modes, 4 theatre maps (islands/waypoints/palettes/cloud params), env palettes
   ├─ models.rs      procedural aircraft modelling (fallback when the Blender asset is missing; also dumps the parametric spec)
   ├─ world.rs       multi-map terrain/clouds/base runway/ocean/waypoint rings/hangar platform (ACTIVE_MAP)
   ├─ audio.rs       cpal real-time synthesized sound (muted by default; silent stub on Android)
   ├─ mathx.rs       glam helpers
   └─ gfx/
      ├─ blender_models.rs  SFM1 model-asset parser (aircraft(index, enemy))
      ├─ mesh.rs            mesh builder
      ├─ render.rs          wgpu renderer (slot management / shadow / reflection / scene / bloom / composite / UI pipelines)
      └─ shaders/*.wgsl     scene / sky / ocean / fx / shadow / post / composite / ui
```

Build & test:

```powershell
cd skyforge-rt
cargo build --release      # output: target\release\SkyforgeRT.exe
cargo test --release       # flight-model unit tests + Blender asset parsing / procedural-parity tests
```

Android cross-compilation & packaging (requires JDK 21, Android SDK Platform 36, Build-Tools 36.0.0, the NDK 28 clang toolchain, and `rustup target add aarch64-linux-android`):

```powershell
# with the NDK linker / CC / CXX / AR environment variables set:
cargo build --release --target aarch64-linux-android --lib   # output: target\aarch64-linux-android\release\libskyforge.so
pwsh -NoProfile -File android\build_apk.ps1                    # packages & signs SkyforgeRT.apk (written one level above the project)
```

APK details: package `io.github.gw6767.skyforge`, app label 追光长空, minSdk 26 / targetSdk 36, `arm64-v8a` only, v2 + v3 signatures, 16 KB page alignment (`zipalign -P 16`). The release keystore stays local and is not published in the repository.

Pinned dependencies: `wgpu =26.0.1`, `winit =0.30.13`, `glam =0.30.9`, `bytemuck =1.23.0`, `cpal =0.15.3`, `ab_glyph =0.2.33`, `pollster =0.4.0`.

GitHub repository: <https://github.com/6767-gw/game-1> — GitHub Pages: <https://6767-gw.github.io/game-1/> (deployed from the `main` branch root)

Repository root layout:

```
game-1/
├─ README.md          this document (Chinese + English)
├─ SkyforgeRT.exe     ready-to-run Windows executable (embeds the Blender model asset)
└─ SkyforgeRT.apk     Android package (arm64-v8a, embeds the same Blender model asset)
```

> Checksums of this release (SHA-256):
> - `SkyforgeRT.exe` (23,972,864 bytes): `0115CDC82A9F0755B2B616AA3AF5C753F1C21C3F75AAFFF26C94035D32B47744`
> - `SkyforgeRT.apk` (22,946,295 bytes): `F33608CCFE34AE13BE8DE7AC1EBAC34E1BF579BE1D698D0C4944F1DCF8D0ACC2`

### Notes & known limitations

- The game **starts muted** (press `M` on Windows to enable synthesized SFX: engine roar, afterburner, lock tone, warnings, cannon and UI sounds); **the Android build has no audio output** and runs silent.
- **The Android build has not been tested on a real device or emulator**: cross-compilation, the APK structure, ELF 16 KB page alignment and v2/v3 signature verification all pass, but touch feel and GPU driver compatibility across vendors (Vulkan / GLES 3.0) are unverified on hardware.
- The Blender-exported meshes match the original procedural geometry vertex-for-vertex (max error < 3e-4), so the visuals are identical to the procedural version; edit the scripts in `tools/blender/` and re-export to change a shape.
- The cockpit view is a simplified nose view (no separate cockpit interior model).
- In Air Superiority, any crash is reported as "aircraft shot down".
- The hangar turntable spins slowly; very heavy aircraft (An-225 / B-2A / Y-20B / Tu-160M) look large when their nose faces the camera — normal perspective; drag the mouse to rotate the view away.
- The three "mode time-of-day" palettes only apply to Dawn Archipelago; Frostfall / Ember / Nocturne each have their own fixed sky and lighting.
- If something goes wrong, check `skyforge_rt.log` next to the executable (key events and panic messages); on Android the log lives in the app's internal storage at `/data/data/io.github.gw6767.skyforge/files/skyforge_rt.log`.

### Disclaimer

- This is a personal, hobbyist fictional game. Aircraft names, dimensions and performance figures are artistically simplified; all models are stylised approximations modelled by Blender scripts and are not affiliated with any manufacturer, military or organisation, nor do they describe real equipment performance.
- The game performs no networking, contains no in-app purchases and collects no data.
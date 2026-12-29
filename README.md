# 追光长空 · SKYFORGE RT

**纯 Rust + Blender 建模的 3D 光追风格飞行射击游戏** —— Windows 单文件 exe 与 Android APK 双端发布：46 架飞机（40 架战机 / 特种机 + 6 架民航客机）全部在 Blender 中建模，导出的模型资产在编译期内嵌进 exe 与 apk，两端共用同一份 Blender 网格；地形、天空、UI 与字体为程序化生成。

> A ray-traced-style 3D flight combat game written in pure Rust with aircraft modelled in Blender — shipped as a single Windows executable and an Android APK that embed the very same Blender-authored model asset at compile time; terrain, sky, UI and font are generated procedurally.

![Platform](https://img.shields.io/badge/platform-Windows%2010%2F11%20x64%20%C2%B7%20Android%208%2B%20arm64-0078D6)
![Rust](https://img.shields.io/badge/Rust-stable-orange?logo=rust)
![Blender](https://img.shields.io/badge/models-Blender%205.3%20authored-F5792A?logo=blender&logoColor=white)
![wgpu](https://img.shields.io/badge/wgpu-26.0.1-2ea44f)
![Aircraft](https://img.shields.io/badge/aircraft-46-e63946)
![Theatres](https://img.shields.io/badge/theatres-5-1d9bf0)
![Modes](https://img.shields.io/badge/modes-4-ffb703)
![Tech points](https://img.shields.io/badge/tech%20tree-1000-30c48d)
![Size](https://img.shields.io/badge/exe-~25.0%20MB%20%C2%B7%20apk-~23.8%20MB-555)

**简体中文** ｜ [English](#english) ｜ [GitHub 仓库](https://github.com/6767-gw/game-1) ｜ [在线页面（GitHub Pages）](https://6767-gw.github.io/game-1/)

---

## 简体中文

### 简介

《追光长空 · SKYFORGE RT》是一款用 Rust（`wgpu 26` + `winit 0.30`）从零实现的 3D 飞行射击游戏，同时发布 **Windows exe** 与 **Android APK**：

- **46 种可选机型**：40 架战机 / 特种机（歼-10C、F-22A 到安-225、B-2A、图-160M；米格-25PD、SR-71A、苏-47、歼-36、X-15A-2、F-14D 六款「超推 HYPER」高推力爽机；以及 **v9.5 新增四款全场最强战机：歼-50 玄鸟、米格-41 猎狐犬 II、F-47 下一代空优战机、追光者 X-900 终极验证机（六项满分）**）+ 6 架民航客机（C919 翔凤、A320neo、波音 787-9 梦想客机、C929 宽体客机、A380-800 空中巨无霸、追光 S-1 超音速客机），每架都有独立的 **Blender 建模** 3D 模型、尺寸、飞行参数与 6 项能力条；
- **双端同源**：Windows exe 与 Android apk 在编译期内嵌同一份 Blender 导出的模型资产 `skyforge_models.bin`（50 个机体条目：46 架玩家机 + 4 架赤隼敌机涂装，约 9.2 MB），两端外观完全一致；
- **5 张战区地图**：曙光群岛、北境冰原、赤岩熔漠、幽蓝夜海，以及新增的 **霓虹都会 NEON HARBOR CITY**（滨海大都会天际线 + 摩天楼群 + 霓虹灯带，通用地图且为民航航线模式专属空域），各有独立地形、岛屿、航点、云层与天空配色；
- **4 种玩法模式**：巡航训练 / 制空对抗 / 极速穿环 / **民航航线**；前三种可与 5 张地图自由组合（15 种），民航航线固定执飞霓虹都会；
- **航空公司经营 + 1000 项科技点**：驾驶客机穿越 8 个城市航点、返场对准 36 号跑道平稳着陆 → 按着陆评分与准点情况结算金钱与科技点；**制空对抗每击落 1 架敌机 +￥5,000、极速穿环每穿过 1 个光环 +￥5,000**，**作者模式（7878 档位 1 / 2）下每次击落 / 穿环直接 +￥1,000,000**（实时入账并自动存档）；金钱可在「科技树」页直接用金币兑换科技点（**￥500 → 10 点、￥2,500 → 55 点、￥10,000 → 250 点**，大额档位加赠 +10% / +25%，或点面板底部整行「★ 一键兑换科技点」把全部资金按最优档位一次换完、不足 ￥50 的零头留作资金）；科技点可在 10 大类 × 100 项 = 1000 项科技树中升级（加成作用于全部飞行、着陆与战斗），进度自动存档；
- **全机型资金购买**：全部 46 架战机 / 客机都要用资金解锁（新档免费拥有歼-10C 猛龙与 C919 翔凤）—— 在机库选中任意机型按 `B` 或 `Enter` 购买，客机也可在「机队」页购买；旧版 v9.4 存档自动迁移（原 40 架战机全部保留为已拥有，新四款战机与三款新客机需另行购买）；
- **空战导弹无需锁定 · 自动追踪**：按 `F` 直接发射，导弹自动挑选空域内敌机（前向 60° 锥内优先、其次最近），以比例导引提前量追踪，目标被击落或失效时途中自动重捕获下一架敌机，并带近炸引信放宽命中半径；
- **所有机型、所有模式都可跑道降落**：不止民航客机 —— 任意战机 / 运输机 / 轰炸机在任意模式返场对准 36 号跑道轻接地即判「着陆成功」，按接地质量给出 S/A/B/C 评级并奖励 +100 ～ +500 分，加力滑跑拉动即可再次起飞；
- **光追风格画面**：海面实时平面反射、软阴影、HDR + 4× MSAA、两级泛光、ACES 色调映射、程序化 HDR 天空与体积云；
- **零外部依赖**：没有一张图片、一个模型文件或字体文件——飞机模型是内嵌的 Blender 二进制资产，其余全部在启动时程序化生成。

### 特性亮点

- 自研渲染管线（WGSL）：阴影 → 平面反射 → HDR 主场景 → 泛光 → 色调映射/调色 → 2D UI；
- 压坡度协调转弯：`A`/`D` 自动压坡度（最大约 57°）并协调转弯，松开自动改平；关闭飞行辅助后是自由滚转；
- 完整空战闭环：机炮、**无需锁定的自动追踪空空导弹**（也可提前锁定指定目标）、来袭告警（RWR）、热焰弹诱骗、敌机 AI（巡航/追踪/规避）、两波敌机、S/A/B/C/D 评级；
- 无限弹药（机炮 / 导弹 / 热焰弹只需等冷却，数量不减）；
- **击落 / 穿环现金奖励**：制空对抗每击落 1 架敌机 +￥5,000，极速穿环每穿过 1 个光环 +￥5,000；**作者模式（7878 档位 1「作者模式」或档位 2「超推狂暴」）下每次击落 / 穿环直接 +￥1,000,000**；事件发生当帧直接入账到航空公司资金并写入存档（中途退出也保留），Toast、HUD 状态行「奖金 ￥xx」与结算面板底部奖励条实时显示本局累计奖金（固定金额，不乘科技倍率）；
- **金币兑换科技点**：航空公司面板「科技树」页底部新增金色「金币兑换科技点 · CASH → TECH POINTS」面板，三个档位一键把资金换成科技点——`￥500 → 10`、`￥2,500 → 55（+10%）`、`￥10,000 → 250（+25%）`，基础比率 ￥50 = 1 科技点；到账即时计入可用科技点 / 累计科技点并自动存档，资金不足的档位按钮置灰、点击提示「无法兑换科技点：资金不足」且不扣款；兑换为固定比率，不乘商业运营 / 客舱服务倍率；面板底部整行金色「★ 一键兑换科技点」按钮可把当前全部资金按最划算的档位组合一次换完——先用 ￥10,000 → 250，再用 ￥2,500 → 55，再用 ￥500 → 10，余款按基础比率 ￥50 → 1 点，不足 ￥50 的零头留在资金里；按钮实时预览「￥花费 → 科技点 +收益（余 ￥零头）」，资金不足 ￥50 时置灰并提示「无法一键兑换科技点：资金不足」，点击立即入账并存档；
- **加力推力翻倍 + 武器冷却减半**：节流 > 93% 的加力额外推力由 +30% 上调到 +60%，开加力平飞极速约 1.26× 标称极速（原 1.14×）；机炮射击间隔减半，导弹发射冷却由 1.05 s 减半到 0.52 s；
- **作者密码 `7878` 三档循环**：标准 → 「作者模式」（**无限机炮 + 推力 129 + 每次 ￥1,000,000**）→ 「超推狂暴」（**46 架全机增益 + 每次 ￥1,000,000**）→ 标准；
- **民航航线 + 航空公司面板**：机库按 `L`（或点顶栏「航空公司」）打开全屏面板，含「概览 / 航线订单 / 机队 / 科技树」四个页签——接单、买机、单类升级 / 本类一键 / 全局一键（最便宜优先）升级；**10 条城市环线订单（￥2,600 ～ ￥52,000）**、**6 架客机（C919 默认拥有，A320neo ￥16,800，787-9 ￥68,000，C929 ￥120,000，A380-800 ￥220,000，追光 S-1 ￥360,000）**、10 大类共 1000 项科技点，以及科技树页底部的**金币兑换科技点**面板（￥500 → 10 / ￥2,500 → 55 / ￥10,000 → 250 + 整行「★ 一键兑换科技点」按钮）；
- **Blender 建模管线**：`tools/blender/` 脚本在 Blender 5.3 中生成 46 架飞机（40 架战机 / 特种机 + 6 架客机，另含 4 套「赤隼」敌机涂装）→ `.blend` 源文件 + `skyforge_models.bin`（SFM1）→ `include_bytes!` 同时编进 exe 与 apk；
- **Android 触控版**：浮动虚拟摇杆 + 6 按钮触控 HUD，顶栏「航空公司」按钮可开经营面板，暂停页带「作者码 7878」按钮（触屏也能切三档）；
- 程序化合成音效（Windows 版默认静音，可一键开启；Android 版静音运行）；
- 鼠标可拖拽旋转的 3D 机库转台，平台尺寸随机型体量自适应。

### 运行

双击 `SkyforgeRT.exe` 即可，数秒内进入机库主菜单（内嵌 50 个 Blender 模型的上传约 2 秒）。

- 系统：Windows 10 / 11 x64，需要支持 Vulkan 或 DX12 的独立显卡或核显（开发机 RX 580，1920×1080 流畅）；
- 窗口默认 1600×900，按 `F11` 或点右上角「全屏」切换无边框全屏；
- **默认静音启动**（无音乐、无音效），需要声音时按 `M` 或点右上角「音效」按钮；
- 首次运行会在 exe 同目录生成 `skyforge_rt.log`（记录启动、开局、按键与异常，便于排查）；航空公司经营存档 `skyforge_airline.txt` 也在同目录（首次完成航班结算或购买 / 升级后写入）。

#### Android 版（APK）

下载并安装 `SkyforgeRT.apk`（要求 Android 8.0+、arm64-v8a 设备，Vulkan 或 OpenGL ES 3.0 驱动）。

- 启动后横屏进入机库：单指在 3D 区域拖动旋转视角，点按选择机型 / 模式 / 地图，点「开始飞行」出击；顶栏「航空公司」按钮打开经营面板（接单 / 买机 / 科技树，点按操作）；
- 飞行中为触控 HUD：左半屏任意位置按下出现**浮动虚拟摇杆**（左右 = 滚转/压坡度协调转弯，上下 = 俯仰），右下角 6 个圆形按钮（机炮、导弹、热焰、加力、减速、视角），左上角为暂停（民航航线模式下接地后自动刹车滑跑，无需手动刹车）；
- 暂停界面左下角有「作者码 7878」按钮，点一下循环三档（标准 → 作者模式 → 超推狂暴），按钮文字会随之变为「作者码 · 低难度」/「作者码 · 超推狂暴」；
- Android 版**静音运行**（音频模块在 Android 上停用）；
- **已知限制**：APK 已完成交叉编译、v2/v3 签名与 16 KB 页对齐校验，但开发环境没有 Android 真机或模拟器，**尚未做实机运行验证**；如遇到启动异常欢迎提 Issue。

### 操作键位

#### 机库菜单

| 操作 | 按键 |
| --- | --- |
| 选择机型（46 种） | `↑` / `↓` 或 `W` / `S`，或鼠标点击左侧列表（显示 10 行，随选择自动滚动，右侧滚动条；未拥有的机型带「未购买 · ￥价格」标记，客机带 `PAX` 徽标） |
| 购买选中机型 | `B`（或未拥有时按 `Enter` / 点击「购买解锁 ￥xx」：资金足够立即购买并解锁，再按一次 Enter / 点击开始飞行；资金不足提示差额） |
| 切换模式（4 种） | `←` / `→` 或 `A` / `D`，或点击底部模式卡 |
| 切换战区地图（5 张） | `Tab` 循环，或 `1`–`5` 直选，或点击左侧面板底部的地图条（民航航线固定「霓虹都会」） |
| 航空公司经营面板 | `L`（或点顶栏「航空公司」）：概览 / 航线订单 / 机队 / 科技树；面板打开时 `1`–`4` 切页签、`Esc` 或 `L` 关闭，按钮可鼠标点击；「科技树」页底部兑换面板可点三个档位按钮，或点整行「★ 一键兑换科技点」把全部资金一次换完 |
| 开始任务 | `Enter` / `空格`，或点击「开始飞行」（民航航线为「执飞航班」）；未拥有的机型会先走购买流程 |
| 旋转机库视角 | 鼠标按住拖拽 3D 区域 |
| 帮助 / 全屏 / 音效 | 顶栏按钮「航空公司 / 帮助 / 全屏 / 音效」，或 `L` / `H` / `F11` / `M` |

#### 飞行中

| 操作 | 按键 |
| --- | --- |
| 俯仰 | `S` / `↓` 抬头，`W` / `↑` 低头 |
| 转弯（压坡度） | `A` / `D` 或 `←` / `→`（辅助开启时自动压坡度协调转弯，松开自动改平；关闭辅助后为原始滚转） |
| 方向舵 | `Q` / `E` |
| 节流 | `Shift` 加力 / `Ctrl` 减速 |
| 减速板 | `X` |
| 机炮 | `空格`（按住连射） |
| 空空导弹 | `F`（**无需锁定**：直接发射并自动追踪空域内敌机；准星对准某架敌机时优先锁定该目标） |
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
| 选择机型 / 模式 / 地图 / 开始 | 点按对应按钮（列表与地图条同样可点按） |
| 航空公司经营面板 | 顶栏「航空公司」按钮，面板内点按接单 / 买机 / 升级 / 页签 |
| 俯仰 | 左半屏任意位置按住出现浮动虚拟摇杆：上推 = 抬头（同 `S` / `↓`），下拉 = 低头 |
| 转弯（滚转） | 虚拟摇杆左右 = 滚转 / 压坡度协调转弯（同 `A` / `D`） |
| 机炮 | 右下「机炮」按钮，按住连射 |
| 导弹 | 右下「导弹」按钮 |
| 热焰弹 | 右下「热焰」按钮 |
| 加力 / 减速 | 按住右下「加力」/「减速」按钮 |
| 切换视角 | 右下「视角」按钮 |
| 暂停 / 恢复 | 左上角暂停按钮 |
| 作者码（三档难度） | 暂停界面左下角「作者码 7878」按钮，点一下循环一档 |

### 四种模式

| 模式 | 目标 |
| --- | --- |
| **01 巡航训练** | 穿越 8 个航点，熟悉起降与转向。飞完全部航点结算评级；坠毁扣分并空中重生。 |
| **02 制空对抗** | 两波「赤隼」敌机。敌机编队进入空域并发射导弹（HUD 有「导弹来袭」告警与距离），用 `C` 热焰弹规避、按 `F` 直接发射自动追踪导弹（**无需锁定**）击落；两波全灭胜利，座机被击落失败。**每击落 1 架敌机实时奖励 ￥5,000**（两波 5 架全灭共 ￥25,000；**作者模式档位每架 ￥1,000,000**，5 架共 ￥5,000,000），奖励在击落瞬间入账并存档。任意机型都可返场对准跑道降落（+100 ～ +500 着陆奖励分）再起飞。 |
| **03 极速穿环** | 95 秒限时穿越尽可能多的航点。离地瞬间开始倒计时（安全着陆停稳时倒计时暂停），坠毁每次扣 6 秒；倒计时结束结算评级与奖励分。**每穿过 1 个光环实时奖励 ￥5,000**（8 环全穿共 ￥40,000；**作者模式档位每环 ￥1,000,000**），奖励在穿环瞬间入账并存档。 |
| **04 民航航线** | 驾驶**已拥有的客机**（C919 / A320neo / 787-9 / C929 / A380-800 / S-1）在「霓虹都会」执飞已接订单：起飞后依次穿越 8 个城市航点（摩天楼天际线 → 北湾 → 云顶雪山 → 东湾）→ 返场沿南侧五边下滑线与 6 个绿色引导环对准 36 号跑道平稳接地 → 自动刹车滑跑至停稳，按**着陆评分**与**准点**结算金钱与科技点。 |

> 前三种模式在「曙光群岛」上分别对应三套时段光照：巡航＝黎明、制空对抗＝黄昏、极速穿环＝正午；其余战区（冰原 / 熔漠 / 夜海 / 霓虹都会）各有独立的固定光照与天空配色。民航航线固定使用「霓虹都会」，并在选择该模式时自动切到地图 5 与一架已拥有的客机。

**无限弹药**：机炮、导弹与热焰弹均无限使用（HUD 数量保持满值），只需等待发射冷却。

**击落 / 穿环现金奖励**：制空对抗每击落 1 架「赤隼」敌机 **+￥5,000**，极速穿环每穿过 1 个光环 **+￥5,000**；**作者模式（7878 档位 1「作者模式」或档位 2「超推狂暴」）下每次击落 / 穿环直接 +￥1,000,000**。奖励不等到结算——击落 / 穿环当帧就实时计入航空公司资金并立即写入本地存档 `skyforge_airline.txt`（中途退出、任务失败、重开都不丢）；击落 Toast 显示「击落 赤隼-XX +1900 · +￥5,000」（作者模式档位追加「（作者模式）」），穿环 Toast 显示「穿环 01/08 通过 +250 · +￥5,000」，HUD 顶部状态行显示本局「奖金 ￥xx」，结算面板在统计格增加「击落奖金 / 穿环奖金」并在底部显示金色奖励条（常规「击落 5 架敌机 × ￥5,000 · 现金奖励 +￥25,000 已入账 · 资金结余 ￥xx」，作者模式档位为 × ￥1,000,000）。奖励为固定金额，不受客舱服务 / 商业运营科技倍率影响；巡航训练、民航航线不触发该奖励（民航航线按订单结算）。

### 民航航线与航空公司经营

机库顶栏的「航空公司」（或 `L` 键）打开经营全屏面板，四个页签：

| 页签 | 内容 |
| --- | --- |
| **概览** | 资金 / 科技点 / 完成航班 / 机库总拥有（x/46）/ 机队规模（x/6）/ 科技树点亮进度、当前已接订单与赚钱流程提示（民航订单 + 制空对抗击落 ￥5,000/架 + 极速穿环 ￥5,000/环 + 作者模式 7878 每次 ￥1,000,000 + 金币兑换科技点档位 + 一键兑换科技点） |
| **航线订单** | **10 条城市环线订单**（￥2,600 ～ ￥52,000），可接单（「★ 已接单」）；标注基础报酬、科技点、准点目标时长与机型要求（任意客机 / 需 A320neo 及以上 / 需 787-9、C929、A380、S-1 宽体客机） |
| **机队** | 6 架客机（2×3 六卡）：C919 翔凤（默认拥有）、A320neo（￥16,800）、波音 787-9（￥68,000）、C929 宽体客机（￥120,000）、A380-800 空中巨无霸（￥220,000）、追光 S-1 超音速客机（￥360,000），购买后永久拥有并写入存档；显示每架客机的性能档案与执飞说明 |
| **科技树** | 10 大类 × 100 项 = **1000 项科技点**：选类 → 单级升级 / 「本类一键升级」/「全局一键升级（最便宜优先）」；页底内置金色**金币兑换科技点**面板（￥500 → 10 / ￥2,500 → 55 / ￥10,000 → 250），以及整行金色「★ 一键兑换科技点」按钮（全部资金按最优档位贪心拆解：￥10,000 → 250 → ￥2,500 → 55 → ￥500 → 10 → 基础 ￥50 → 1，不足 ￥50 的零头留在资金里） |

**10 大类科技（每类 100 层，层数 0–100 累加生效）**：

| 大类 | 每级效果 | 大类 | 每级效果 |
| --- | --- | --- | --- |
| 动力推进 | 加力推力 +0.4% | 商业运营 | 科技点收益 +0.8% |
| 气动外形 | 机动 +0.3% / 极速 +0.1% | 燃油经济 | 极速 +0.15% |
| 结构材料 | 机体强度 +0.5% | 武器火力 | 机炮 / 导弹威力 +0.6% |
| 航电导航 | 锁定速度 +0.8% | 装甲防护 | 受到伤害 −0.35%（下限 55%） |
| 客舱服务 | 航班收入 +0.8% | 起降保障 | 着陆容错与评分加成（每级 +0.006，上限 0.6） |

- 每类 100 项科技名由 10 个阶名（微调 / 校准 / 强化 / 增压 / 超频 / 矢量 / 磁流 / 离子 / 聚变 / 曲率）× 罗马数字 I–X 组成；升级费用随层数递增（`10 + 4×当前层数 + 20×(当前层数÷10)` 科技点），单类 100 层全部升满共需 29,800 点。
- 科技加成对**所有模式、所有机型**生效：加力推力、机动、极速、机体强度、锁定速度、武器伤害、减伤进入飞行 / 战斗计算；航班收入与科技点倍率进入结算；起降保障放宽接地容错（允许更大下沉率 / 坡度，并给着陆评分加分与接地后小幅修复机体）。
- **民航航线玩法**：机库选「民航航线」→ 自动切到霓虹都会 + 已拥有客机 → 起飞机头离地开始计时 → 8 个城市航点（HUD 有航点距离、计时与订单信息行，雷达标出下一航点）→ 第 6 个航点之后航线切到城市南侧的**五边进近线**（第 7 点 `(420,150,3500)` → 第 8 点 `(0,105,3150)`，正对 36 号跑道中线、已在约 3° 下滑道高度上）→ 飞过最后一个光环后进入返场进近：跟着 6 个**绿色下滑引导环**（z = 3450 → 3000 → 2550 → 2100 → 1650 → 1200 m，间隔 450 m，约 3° 下滑角）逐级下降，接地区立有绿色光柱；HUD 实时显示距接地区距离、中线偏移、离地高度、下沉率与航向偏差，下沉率超过上限时变红告警 → 在 36 号跑道**整条道面（含两端）任意位置**接地都算数（机轮离道面 ≤ 1.2 m）：机头俯仰 −37°…+20°、下沉率 ≤ 30 m/s（起降保障满级 +18 → 48 m/s）、坡度 ≤ 32°（满级 +9.6° → 41.6°）、速度 ≥ 失速线的 55%，超出容限（大角度俯冲砸地 / 大坡度 / 失速）才按坠毁处理（本班失事、本单无收入，可重飞）→ 接地成功进入自动刹车滑跑，停稳即结束并结算。
- **提前落地保护**：还没飞完 8 个城市航点（进近阶段之前）把客机稳稳落在跑道上**不再判坠毁**——只是本次落地不计成绩、不结算，已通过的航点全部保留，并提示「尚未飞完 8 个城市航点 · 落地不计成绩」，加大油门滑跑起飞即可继续飞完航段；真正的大角度俯冲砸地 / 大坡度 / 失速仍按坠毁处理。
- **起飞与起落架**：滑跑时按住 Shift 加油门，速度超过**抬轮速度（0.82 × 标称起飞速度，C919 约 85 m/s）**后按住 S / ↓ 拉杆立刻抬头离地（HUD 速度块下方实时显示「抬轮速度 / 当前速度」）；继续爬离跑道 40 m 后起落架自动收起（提示「起落架已收起」）；8 个航点飞完进入返场进近时起落架**自动放下**（HUD 显示「进近着陆 · 起落架放下」），地面滑跑 / 自动刹车时始终放下；提前落地后加油门拉杆可再次起飞，已通过航点保留。（v9.2 修复：v9.1 中着陆判定会把刚抬轮离地的飞机当帧按回跑道导致「拉不起来」，现已在离地帧与爬升段屏蔽接地捕获。）
- **着陆评分（0–100）**：从 100 分起扣——下沉率 ×2.4、中线偏移 ×(24 / 22 m)、坡度 ×1.15、超接地速度 ×0.22（最多扣 18），再加起降保障科技加成（最多 +10），下限 20 分。评级：**完美着陆 S ≥ 92 / 平稳着陆 A ≥ 80 / 合格着陆 B ≥ 65 / 颠簸着陆 C**。
- **全机型全模式可降落（v9.5）**：降落不再局限于民航航线 —— 巡航训练 / 制空对抗 / 极速穿环中驾驶任意机型（40 架战机 / 特种机或 6 架客机）靠近跑道时起落架自动放下（提示「起落架已放下 · 对准跑道轻接地即可降落」），在 36 号跑道任意位置轻接地（机轮离道面 ≤ 1.2 m 且姿态合规：俯仰 −37°…+20°、下沉率 ≤ 30 m/s、坡度 ≤ 32°、速度 ≥ 55% 失速线）即判**着陆成功**：按同一套 0–100 评分给出 S/A/B/C 评级并奖励 **+100 ～ +500 分**（评分 × 5），提示「着陆成功 · 评级（xx 分）· 着陆奖励 +xxx 分 · 加力滑跑可再次起飞」，油门回到怠速、修复少量 HP，按住 Shift 加油门滑跑、超过抬轮速度后按住 S / ↓ 即可再次起飞；极速穿环中落地停稳时倒计时暂停。姿态不合规（大角度俯冲砸地 / 大坡度 / 失速）仍按坠毁处理。
- **结算公式**：金钱 = 订单报酬 × (0.55 + 0.45 × 着陆评分/100) × 客舱服务倍率，超时（实际用时 > 目标 + 10 s）再 × 0.85，四舍五入到 10 且保底 ￥10；科技点 = 订单科技点 × (0.60 + 0.40 × 着陆评分/100) × 商业运营倍率，保底 1 点。初始资金 ￥5,000、初始科技点 0；所有进度自动写入本地存档 `skyforge_airline.txt`。
- **金币兑换科技点**：在「科技树」页底部的金色「金币兑换科技点 · CASH → TECH POINTS」面板（同时显示当前资金与可用科技点余额），可直接用航空公司资金购买科技点，三个档位：`￥500 → 10 科技点`、`￥2,500 → 55 科技点`（+10%）、`￥10,000 → 250 科技点`（+25%）；基准比率 ￥50 = 1 科技点，大额档位为固定金额加赠、不乘科技倍率；兑换即时到账，同时计入可用科技点、累计获得与总科技点并立即写入 `skyforge_airline.txt`；资金不足的档位按钮置灰，点击会提示「无法兑换科技点：资金不足（需 ￥xx，当前 ￥yy）」且不扣款。
- **一键兑换科技点**：同一面板底部新增整行金色「★ 一键兑换科技点」按钮，把当前全部资金按最划算的档位组合一次换完——贪心顺序 ￥10,000 → 250 → ￥2,500 → 55 → ￥500 → 10 → 基础 ￥50 → 1 点，不足 ￥50 的零头（￥0–￥49）留在资金里；按钮文字实时预览「￥花费 → 科技点 +收益（余 ￥零头）」，资金不足 ￥50 时置灰显示「资金不足（至少 ￥50 = 1 科技点）」，点击提示「无法一键兑换科技点：资金不足（至少需要 ￥50 = 1 科技点，当前 ￥xx）」且不扣款；兑换成功立即计入可用 / 累计 / 总科技点并写入 `skyforge_airline.txt`（Toast 与日志均记录花费、收益、零头与兑换后余额）。
- **10 条订单**：晨光通勤·都会环线（￥2,600 / 40 科技点 / 240 s / 任意客机）→ 霓虹观光·追光天际线（￥3,600 / 60 / 230 s / 任意）→ 滨海夜航·东港走廊（￥5,200 / 90 / 220 s / 任意）→ 跨湾商务快线（￥6,800 / 120 / 210 s / 需 A320neo 及以上）→ 云顶雪峰观景航班（￥8,600 / 160 / 220 s / 需 A320neo 及以上）→ 都会贵宾环线（￥11,000 / 200 / 210 s / 需 A320neo 及以上）→ 梦想客机·宽体展示航班（￥18,000 / 320 / 200 s / 需宽体）→ 追光一号·旗舰跨洋（￥26,000 / 480 / 200 s / 需宽体）→ **C929·洲际快线（￥36,000 / 620 / 190 s / 需宽体）** → **追光 S-1·超音速旗舰航班（￥52,000 / 950 / 165 s / 需宽体）**。宽体客机指 787-9、C929、A380-800、追光 S-1。
- 战斗机不可执飞航班订单；未购买的客机在列表中带「未购买」标记，需先在「机队」页购买。
- **全机型资金购买与 SFAL2 存档**：新档只免费拥有 **04 歼-10C 猛龙** 与 **41 C919 翔凤**，其余 44 架（39 架战机 / 特种机 + 5 架客机）全部要用资金购买 —— 在机库选中未拥有机型按 `B` 或 `Enter`（或点击「购买解锁 ￥xx」）即扣款解锁并自动存档，资金不足则提示所需金额与当前资金；存档格式升级为 **SFAL2**（记录 46 架拥有位图），读取 v9.4 的 **SFAL1** 旧档时原 40 架战机 / 特种机自动保留为已拥有、原已购买的客机保持不变，随后写回 SFAL2。
- **任意模式任意机型都能降落**：不止民航航线 —— 制空对抗 / 极速穿环 / 巡航训练中驾驶任意战机或客机贴近跑道时起落架自动放下，轻接地即按同一套 0–100 评分判 S/A/B/C 并奖励 **+100 ～ +500 分**，可继续加油门滑跑再次起飞（极速穿环中接地停稳后倒计时暂停，不会白白烧时间）。

### 作者密码 7878（三档循环）

在**机库主菜单**或**暂停界面**依次按数字键 `7` `8` `7` `8`（小键盘也可以），每输入一次就在三档之间循环一次：

| 档位 | 顶部徽标 | 说明 |
| --- | --- | --- |
| 0 · 标准 | 无 | 默认难度 |
| 1 · 作者模式（无限机炮 + 推力 129 + 每次 ￥1,000,000） | 绿色「作者模式 · 无限机炮 · 每次 ￥1,000,000」（暂停面板徽标为「作者模式 · 无限机炮 · 推力129 · 每次 ￥1,000,000」） | 降低难度 + 无限机炮 + 全机推力 129 + 每次击落 / 穿环 ￥1,000,000（见下） |
| 2 · 超推狂暴（46 架全机增益 + 每次 ￥1,000,000） | 橙色「超推狂暴 · 46 架全机增益 · 每次 ￥1,000,000」 | 46 架飞机全部吃到增益 + 每次击落 / 穿环 ￥1,000,000（见下） |

当前档位会即时显示在机库顶栏、HUD 顶栏（「作者模式 · 无限机炮 · 每次 ￥1,000,000」/「超推狂暴 · 每次 ￥1,000,000」）与暂停面板徽标上；飞行途中在暂停界面输入也会立刻对当前座机生效（血量按当前百分比换算）。

**① 作者模式（无限机炮 + 推力 129）**
- **无限机炮**：机炮冷却清零——按住开火键即连续双管齐射（每秒 60 轮、约 120 发，帧率无关），HUD 武器卡显示「无限连射」，无需等待任何冷却；
- **推力 129**：座机额定推力直接给到 129（原最高为追光者 X-900 的 56），起飞滑跑与加速几乎瞬间拉满（极速仍受 1.28× 标称极速上限约束）；
- 敌机血量 −30%，航速与转向更慢；敌机导弹齐射上限 1 发、发射间隔约翻倍，导弹更慢更笨、寿命更短；
- 敌机机炮射程更近、开火窗口更窄、散布翻倍、连射更短、冷却更长；
- 我方受到的导弹 / 机炮 / 撞机伤害降至 45%；
- 坠机惩罚减轻：巡航 −50 分（原 −200），极速穿环 −2.5 秒（原 −6 秒），重生等待缩短到 1.2 秒；
- 导弹锁定速度提升 50%。
- **每次击落 / 穿环 ￥1,000,000**：制空对抗每击落 1 架敌机、极速穿环每穿过 1 个光环，当帧直接入账 ￥1,000,000 并写入存档（击落 Toast 追加「（作者模式）」，HUD 本局奖金与结算面板奖励条同步按 ￥1,000,000 / 次显示）；

**② 超推狂暴（46 架全机增益，从安-225、六架客机到追光者 X-900 全部生效）**
- 推力 ×1.60、极速上限 ×1.25：开加力平飞约 1.58× 标称极速（例如歼-20 由 1.26× → 1.58×，约 560 → 885 m/s），起飞滑跑距离大幅缩短；
- 机动 ×1.35：俯仰 / 滚转 / 偏航速率与压坡度转向全面加强；
- 机体 HP ×1.50，受到的导弹 / 机炮 / 撞机伤害 ×0.70；
- 机炮间隔再 ×0.70（连射更密）且单发伤害 ×1.30；导弹冷却再 ×0.75（0.52 → 0.39 s），弹速 / 加速 / 追踪与伤害（×1.25）全面提升；
- 导弹锁定速度 ×1.6；
- 视觉反馈：加力尾焰更长更亮、加力时镜头 FOV 再放宽、节流条显示「加力 · 狂暴」。
- **每次击落 / 穿环 ￥1,000,000**：与作者模式档位相同 —— 制空对抗每击落 1 架敌机、极速穿环每穿过 1 个光环实时入账 ￥1,000,000 并写入存档（超推狂暴 + 百万奖励双 Buff 同时生效）。

### 46 种机型（40 架战机 / 特种机 + 6 架民航客机）

| # | 机型 | 定位 | # | 机型 | 定位 |
| --- | --- | --- | --- | --- | --- |
| 01 | 安-225 梦想号 `HEAVY` | 六发超重型战略运输机 | 24 | F-16V 战隼 | 轻型多用途战斗机 |
| 02 | 歼-20 威龙 | 重型隐身制空战斗机 | 25 | F/A-18E 超级大黄蜂 | 舰载多用途战斗机 |
| 03 | 歼-16 潜龙 | 双座双发重型多用途战斗机 | 26 | F-117A 夜鹰 | 隐身攻击机 |
| 04 | 歼-10C 猛龙 | 单发轻型多用途战斗机（新档免费拥有） | 27 | A-10C 雷电 II | 近距离空中支援攻击机 |
| 05 | 歼-35A 鹘鹰 | 中型双发隐身多用途战斗机 | 28 | B-2A 幽灵 `HEAVY` | 隐身飞翼战略轰炸机 |
| 06 | F-22A 猛禽 | 第五代重型隐身制空战斗机 | 29 | 运-20B 鲲鹏 `HEAVY` | 四发重型战略运输机 |
| 07 | F-35A 闪电 II | 第五代单发隐身多用途战斗机 | 30 | 图-160M 白天鹅 `HEAVY` | 超音速战略轰炸机 |
| 08 | 苏-57 重罪犯 | 俄罗斯第五代重型隐身战斗机 | 31 | 米格-25PD 狐蝠 `HYPER` | 双发涡喷暴力截击机 |
| 09 | 台风战斗机 | 双发鸭式三角翼多用途战斗机 | 32 | SR-71A 黑鸟 `HYPER` | 极速高空侦察截击机 |
| 10 | 阵风战斗机 | 双发鸭式多用途战斗机 | 33 | 苏-47 金雕 `HYPER` | 前掠翼超机动验证机 |
| 11 | 歼-11B 应龙 | 重型制空战斗机 | 34 | 歼-36 玄龙 `HYPER` | 三发无尾六代重型战斗机 |
| 12 | 歼-15T 飞鲨 | 舰载重型多用途战斗机 | 35 | X-15A-2 火箭试验机 `HYPER` | 火箭动力高超音速试验机 |
| 13 | 歼-8F 长须鲸 | 高空高速截击机 | 36 | F-14D 超级雄猫 `HYPER` | 舰载重型制空战斗机 |
| 14 | 歼-16D 咆哮狼 | 电子战战斗机 | 37 | 歼-50 玄鸟 `HYPER` | 六代无尾舰载重型战斗机 |
| 15 | 教练-10 猎鹰 | 高级教练 / 轻攻击机 | 38 | 米格-41 猎狐犬 II `HYPER` | 高超音速远程截击机 |
| 16 | 苏-27 侧卫 | 重型制空战斗机 | 39 | F-47 下一代空优战机 `HYPER` | 六代有人 / 无人协同制空机 |
| 17 | 苏-35S 超侧卫 | 超机动重型制空战斗机 | 40 | 追光者 X-900 终极验证机 `HYPER` | 追光计划终极高超音速验证机（全场最强战机） |
| 18 | 米格-29 支点 | 前线制空战斗机 | 41 | C919 翔凤 `PAX` | 国产干线民航客机（新档免费拥有） |
| 19 | 米格-31BM 猎狐犬 | 高空高速截击机 | 42 | A320neo 新引擎选装 `PAX` | 单通道节油干线客机 |
| 20 | 苏-34 鸭嘴兽 | 战斗轰炸机 | 43 | 波音 787-9 梦想客机 `PAX` | 宽体远程洲际客机 |
| 21 | 幻影 2000-5 | 单发三角翼制空战斗机 | 44 | C929 宽体客机 `PAX` | 国产宽体远程洲际客机 |
| 22 | JAS-39E 鹰狮 | 轻型多用途战斗机 | 45 | A380-800 空中巨无霸 `PAX` | 四发双层超大型远程客机 |
| 23 | F-15EX 鹰 II | 重型制空战斗机 | 46 | 追光 S-1 超音速客机 `PAX` | 超音速旗舰干线客机（全场最强客机） |

- **全部 46 架都用资金购买**：新档免费拥有 `04 歼-10C 猛龙` 与 `41 C919 翔凤`，其余 44 架按标价用资金解锁（机库选中按 `B` / `Enter` 或点击「购买解锁 ￥xx」，客机也可在「机队」页购买）；飞机越强价格越高，四款新战机与三款新客机位于价格顶端。
- **46 架全部由 Blender 建模**：`tools/blender/` 的 Blender Python 脚本在 Blender 5.3 里生成网格对象（机身 + 起落架两个对象、共享 PBR 顶点属性材质、自定义法线），保存为 `assets/models/skyforge_models.blend` 并导出 `assets/models/skyforge_models.bin`（SFM1）；其中 01–10 与 B-2A 为手工机型（`sf_hc.py`），11–46 由**参数化规格表**（`AirSpec` → `air_specs.json` + `sf_spec.py`，36 条规格）生成：升力体机身、5 种座舱（气泡/串列/并排/运输机窗带/隐身小舱）、腹部盒 / 两侧盒 / DSI 进气道、主翼（上反/下反、翼尖吊舱、前掠翼、鸭翼）、单垂尾 / 双垂尾 / 外倾双垂尾 / V 尾 / T 尾 / 双尾撑 / **无垂尾**、单发 / 并列双发 / 宽间距双发 / 翼下或机身侧 2–4 发吊舱发动机 / **三发（两侧双发 + 机背中发）**、单轮 / 双轮 / 四轮小车起落架与专属涂装；六架客机还用到客机舷窗带座舱、翼下大涵道比双发 / 四发吊舱、垂尾饰带与宽轮距双轮主起落架。
- B-2A 幽灵为单独手工建模的锯齿后缘飞翼（4 喷口 + 翼面小隆起座舱）。
- 四架重型机（安-225、B-2A、运-20B、图-160M）在列表里带橙色 `HEAVY` 徽标。
- 十架「超推」新机（31–40：米格-25PD、SR-71A、苏-47、歼-36、X-15A-2、F-14D，以及新增的歼-50、米格-41、F-47、追光者 X-900）在列表里带红色 `HYPER` 徽标。
- 六架民航客机（41–46）在列表里带青色 `PAX` 徽标，未购买时显示灰色「未购买」标记。
- 每架飞机都有独立档案：尺寸、重量、乘员、动力、武器、6 项能力条与专属台词。

#### 四款「超强」新战机（37–40 · v9.5 · 数值目前全场最强）

| # | 机型 | 定位 | 极速 | 推力 | 价格 | 爽点 |
| --- | --- | --- | --- | --- | --- | --- |
| 37 | 歼-50 玄鸟 | 六代无尾舰载重型战斗机 | 700 m/s | 46 | ￥150,000 | 无尾兰姆达翼 + 全动翼尖 + 2 台二元隐身喷口矢量发动机；HP 150、10 导弹、8 热焰弹，六维 100 / 100 / 99 / 98 / 97 / 94 |
| 38 | 米格-41 猎狐犬 II | 高超音速远程截击机 | 780 m/s | 50 | ￥130,000 | 2 台超燃冲压 / 涡扇组合循环发动机 —— 战机里极速第一（780 m/s）；HP 140、8 导弹、6 热焰弹，直线截击的暴力美学 |
| 39 | F-47 下一代空优战机 | 六代有人 / 无人协同制空机 | 730 m/s | 48 | ￥160,000 | 扁平宽体无尾布局 + 机翼下隐身进气道 + 自适应循环发动机；HP 155、10 导弹、8 热焰弹，机炮 0.040 s / 8.5 伤害，综合评分仅次于追光者 X-900 |
| 40 | 追光者 X-900 终极验证机 | 追光计划终极高超音速验证机 | 820 m/s | 56 | ￥260,000 | **全场最强战机**：3 台组合循环发动机、六项能力全 100；HP 180、12 导弹、10 热焰弹、机炮 0.036 s / 10 伤害，极速 820 m/s 与推力 56 双料第一 |

> 极速、推力为游戏内数值（极速单位 m/s；马赫数 = 速度 ÷ 340）。四款新战机均由 Blender 参数化脚本（`sf_spec.py`）生成。

#### 六架民航客机「客机 PAX」（41–46 · 民航航线主力）

| # | 机型 | 定位 | 极速 | 推力 | 价格 | 特点 |
| --- | --- | --- | --- | --- | --- | --- |
| 41 | C919 翔凤 | 国产干线民航客机 | 262 m/s | 13.5 | ￥0（起始机队） | LEAP-1C 翼下大涵道比双发 + 翼梢小翼，白色机身配中国蓝饰带；HP 165、2 导弹、6 热焰弹，操控柔和适合新手执飞 |
| 42 | A320neo 新引擎选装 | 单通道节油干线客机 | 268 m/s | 14.5 | ￥16,800 | 大涵道比新引擎 + 鲨鳍小翼，推重比在单通道客机里最出挑；HP 160、2 导弹、6 热焰弹，解锁「需 A320neo 及以上」的商务快线与中高报酬订单 |
| 43 | 波音 787-9 梦想客机 | 宽体远程洲际客机 | 290 m/s | 22.0 | ￥68,000 | 62.8 m 机身 / 60.1 m 翼展 / 17 m 机高；HP 215、2 导弹、8 热焰弹，解锁全部宽体订单（「梦想客机 · 宽体展示航班」「追光一号 · 旗舰跨洋」等） |
| 44 | C929 宽体客机 | 国产宽体远程洲际客机 | 296 m/s | 25.0 | ￥120,000 | 63.7 m 机身 / 61.0 m 翼展，HP 240、2 导弹、10 热焰弹；两台 CJ-2000 级大涵道比涡扇带来客机里一流的加速与爬升，宽体订单全部通吃 |
| 45 | A380-800 空中巨无霸 | 四发双层超大型远程客机 | 286 m/s | 32.0 | ￥220,000 | 72.7 m 机身 / 79.8 m 翼展 —— 全场体量最大的客机；四台发动机、HP 300（客机最硬）、4 导弹、12 热焰弹，客机里体量与防护之最 |
| 46 | 追光 S-1 超音速客机 | 超音速旗舰干线客机 | 460 m/s | 36.0 | ￥360,000 | **全场最强客机**：四台带加力涡扇 + 双三角翼全动鸭翼，极速 460 m/s、推力 36、HP 260、4 导弹、12 热焰弹，速度 / 推力 / 防护 / 操控全部客机第一，可执飞全公司最赚钱的「追光 S-1 · 超音速旗舰航班」（￥52,000） |

> 六架客机均为 `PAX` 客机（列表青色徽标）：可在任意模式驾驶（任意模式中同样可以降落），但只有已拥有的客机才能执飞「民航航线」订单；客机在民航航线模式中无需开火（HUD 武器卡显示为「机炮 / 民航客机 / —」）。参数：接地/抬轮速度 vto 104 / 102 / 108 / 110 / 118 / 112 m/s，失速线 vstall 62 / 60 / 64 / 63 / 66 / 62 m/s。

<details>
<summary><b>全部 46 架机型售价一览（￥ · 新档免费拥有 04 歼-10C 与 41 C919）</b></summary>

| # | 机型 | 售价 | # | 机型 | 售价 |
| --- | --- | --- | --- | --- | --- |
| 01 | 安-225 梦想号 | ￥88,000 | 24 | F-16V 战隼 | ￥11,000 |
| 02 | 歼-20 威龙 | ￥36,000 | 25 | F/A-18E 超级大黄蜂 | ￥21,000 |
| 03 | 歼-16 潜龙 | ￥26,000 | 26 | F-117A 夜鹰 | ￥18,000 |
| 04 | 歼-10C 猛龙 | ￥0（免费初始） | 27 | A-10C 雷电 II | ￥6,000 |
| 05 | 歼-35A 鹘鹰 | ￥30,000 | 28 | B-2A 幽灵 | ￥52,000 |
| 06 | F-22A 猛禽 | ￥38,000 | 29 | 运-20B 鲲鹏 | ￥16,000 |
| 07 | F-35A 闪电 II | ￥28,000 | 30 | 图-160M 白天鹅 | ￥58,000 |
| 08 | 苏-57 重罪犯 | ￥34,000 | 31 | 米格-25PD 狐蝠 | ￥10,000 |
| 09 | 台风战斗机 | ￥22,000 | 32 | SR-71A 黑鸟 | ￥66,000 |
| 10 | 阵风战斗机 | ￥22,000 | 33 | 苏-47 金雕 | ￥27,000 |
| 11 | 歼-11B 应龙 | ￥14,000 | 34 | 歼-36 玄龙 | ￥48,000 |
| 12 | 歼-15T 飞鲨 | ￥17,000 | 35 | X-15A-2 火箭试验机 | ￥56,000 |
| 13 | 歼-8F 长须鲸 | ￥7,000 | 36 | F-14D 超级雄猫 | ￥23,000 |
| 14 | 歼-16D 咆哮狼 | ￥20,000 | 37 | 歼-50 玄鸟 | ￥150,000 |
| 15 | 教练-10 猎鹰 | ￥4,000 | 38 | 米格-41 猎狐犬 II | ￥130,000 |
| 16 | 苏-27 侧卫 | ￥12,000 | 39 | F-47 下一代空优战机 | ￥160,000 |
| 17 | 苏-35S 超侧卫 | ￥19,000 | 40 | 追光者 X-900 终极验证机 | ￥260,000 |
| 18 | 米格-29 支点 | ￥8,000 | 41 | C919 翔凤 | ￥0（免费初始） |
| 19 | 米格-31BM 猎狐犬 | ￥11,000 | 42 | A320neo 新引擎选装 | ￥16,800 |
| 20 | 苏-34 鸭嘴兽 | ￥15,000 | 43 | 波音 787-9 梦想客机 | ￥68,000 |
| 21 | 幻影 2000-5 | ￥13,000 | 44 | C929 宽体客机 | ￥120,000 |
| 22 | JAS-39E 鹰狮 | ￥9,000 | 45 | A380-800 空中巨无霸 | ￥220,000 |
| 23 | F-15EX 鹰 II | ￥24,000 | 46 | 追光 S-1 超音速客机 | ￥360,000 |

</details>

### 五张战区地图

在机库左侧面板底部「战区地图」一栏选择（`Tab` 循环 / `1`–`5` 直选 / 鼠标点击）。HUD 顶栏左侧显示当前战区徽标，右下角雷达按该战区实际岛屿轮廓绘制。

| # | 战区 | 地貌与光照 | 岛屿 |
| --- | --- | --- | --- |
| 1 | **曙光群岛** | 翠岛、雪峰、赤岩与雾岛错落的热带群岛，随模式切换黎明 / 黄昏 / 正午三套光照 | 曙光岛、翡翠环礁、天柱峰、赤岩岛、雾隐岛（5 座混合地貌） |
| 2 | **北境冰原** | 五座终年积雪的冰峰刺破铅蓝色海面，空气清冽、能见度极高（冰原晴空） | 霜牙主岛、冰穹峰、白鲸礁、裂冰峡、永冻原（5 座雪峰） |
| 3 | **赤岩熔漠** | 层层台地与风蚀柱林染成赭红，夕阳把海面烤成铜色，沙尘薄雾压低能见度（赤漠落日） | 赤岩台地、丹霞岛、火焰山、风蚀柱林（4 座红岩）+ 月牙绿洲（环礁） |
| 4 | **幽蓝夜海** | 深蓝月夜配一轮冷月，月光把雾岛山脊与环礁照成银蓝色，海面铺开一条月光浪线（极夜冷月） | 幽影主岛、月蚀峰、雾岛（3 座雾岛）+ 星环礁、磷光环礁（2 座环礁） |
| 5 | **霓虹都会** | 黄昏时分的滨海大都会：摩天楼群亮起万家灯火，霓虹灯带与追光塔倒映海湾，暖橙地平线 + 蓝调暮色（蓝调霓虹）；**通用地图，同时是民航航线模式的专属执飞空域** | 追光都会主岛、东港半岛、西湾新区（3 座都会高台，建有摩天楼群 / 霓虹灯带 / 追光塔 / 东港双子塔）+ 云顶雪山（雪峰）+ 灯塔礁（环礁） |

- 每张地图都有独立的 8 个航点、地形网格、云层分布与高度（种子、云团数量、海拔区间各不相同）以及专属配色；霓虹都会的 8 个城市航点沿「都会天际线 → 北湾 → 云顶雪山 → 东湾」绕城一周；最后两点（`(420,150,3500)` → `(0,105,3150)`）组成正对 36 号跑道的五边下滑线，飞完后跟着 6 个绿色引导环逐级下降到接地区。
- 切换地图后，菜单与出击会即时切换对应的地形、云层与天空环境；敌方 AI、雷达、撞山判定、回合逻辑全部按当前地图计算。
- 前三种战斗模式（巡航训练 / 制空对抗 / 极速穿环）可与 5 张地图自由组合（15 种玩法组合）；民航航线固定使用霓虹都会。

### 画面与技术

- **渲染管线（自研，wgpu 26 / WGSL）**：HDR（RGBA16F）× 4× MSAA 主场景 → 泛光链（亮部提取 + 两级高斯模糊）→ ACES 色调映射与调色（对比度 / 饱和 / 暗角 / 胶片颗粒 / 色散）→ 2D UI 叠加层。
- **光追风格特效**：
  - 海面**实时平面反射**（半分辨率镜像 pass，含天空 / 岛屿 / 战机倒影与日落波光），`G` 可开关对比；
  - 2048² 软阴影（PCF 采样）；
  - 程序化 HDR 天空：太阳盘 + 大气辉光 + 卷云；曙光群岛三套时段配色 + 冰原晴空 / 赤漠落日 / 极夜冷月 / 蓝调霓虹四套战区配色（共 7 套）；
  - 体积感云团 billboard、尾焰 / 加力蓝焰、热焰弹、曳光弹、导弹烟迹、撞击水花烟雾；
  - 机库场景：圆形发光平台、灯柱、轮转展示台与切机摆动动画（平台尺寸随机型体量自适应）；
  - 霓虹都会城市天际线：都会高台上程序化生成的摩天楼群（玻璃幕墙 + 窗灯）、霓虹灯带、追光塔与东港双子塔，以及民航航线的航点光柱与返场进近引导环。
- **多地图渲染**：113 个静态网格槽位 + 1 个海面槽位（共 114 个网格槽）——5 张地形网格 + 46 套玩家机体 / 起落架 + 4 套敌机机体 / 起落架 + 基地 / 雷达 / 航点环 / 机库 / 导弹 / 城市天际线；全部机体网格来自 Blender 导出的模型资产（`skyforge_models.bin`，50 条目约 9.2 MB），缺失时回退到旧的程序化建模。
- **跨平台**：同一份 `lib.rs` 共享 crate 同时编译为 Windows 原生 exe（`main.rs` → `desktop_main`）与 Android 原生库 `libskyforge.so`（`android_main`，`#[no_mangle]` 导出给 NativeActivity）；Android 上 wgpu 使用 Vulkan 后端，并自动回退 OpenGL ES。
- **飞行模型**：升力 / 阻力 / 推力 / 失速、起落架与地面滑跑、跑道约束、加力推力（节流 > 93% 额外 +60% 推力）、G 载荷与过载提示、地形撞海 / 撞山判定、空中重生；压坡度协调转弯。
- **战斗**：机炮（射速 / 散布 / 命中率统计）、**无锁定自动追踪空空导弹**（按 F 直接发射；自动选敌 / 前向 60° 锥优先 / 途中重捕获 / 比例导引提前量 / 近炸引信；锁定环、目标框与锁定音保留作提前锁定辅助）、来袭导弹告警 RWR、热焰弹诱骗、敌机 AI（巡航 / 追踪 / 规避）、波次生成、得分与评级（S/A/B/C/D 与评语）、任意模式任意机型跑道降落与着陆奖励分。
- **界面**：内嵌中文字体渲染的矢量 HUD（速度 / 马赫 / 高度 / 垂直速度 / G / 节流 / 加力条 / 航向罗盘 / 武器卡 / 雷达 / 准星 / 锁定环 / 告警横幅 / Toast / 提示条 / 任务进度 / 民航航线订单状态行与航点雷达），主菜单（可滚动机型列表 + 滚动条 + 战区地图条 + 资金/科技点/已接订单钱包条）、**航空公司全屏面板**（概览 / 航线订单 / 机队 / 科技树）、暂停、帮助、结算弹层全部为程序化绘制。

### Blender 建模管线

- **脚本目录 `skyforge-rt/tools/blender/`**：
  - `build_skyforge_models.py`：入口，在 Blender 5.3 无界面模式下运行（`blender -b --factory-startup --python …`）；
  - `sf_core.py`：向量 / 矩阵、材质角色与网格构建器（放样机身、机翼、尾翼、盒体、圆柱、椭球等图元）；
  - `sf_hc.py`：10 架手工机型（安-225、歼-20、歼-16、歼-10C、歼-35A、F-22A、F-35A、苏-57、台风、阵风）+ B-2A；
  - `sf_spec.py` + `air_specs.json`：11–46 参数化机型（36 条规格：11–40 战机 / 特种机 + 41–46 六架客机；规格表由 `cargo test dump_air_specs_and_stats` 从 `data.rs` 导出，保证与机型数据一致）。
- **输出**：
  - `assets/models/skyforge_models.blend`：Blender 源文件，50 个机体对象（46 架玩家机 + 4 套敌机涂装；每架分机身 / 起落架两个对象，共享顶点属性 PBR 材质 `Skyforge_PBR`），可在 Blender 里继续编辑；
  - `assets/models/skyforge_models.bin`：SFM1 二进制资产（50 条目：46 架玩家机 + 4 架「赤隼」敌机涂装，9,233,392 字节），由 `include_bytes!` 同时编进 exe 与 apk。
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
│  ├─ models/skyforge_models.blend   Blender 源文件（50 个机体对象）
│  └─ simhei.ttf                     内嵌中文字体
├─ tools/blender/                    Blender 建模脚本与参数化规格表（见上一节）
├─ android/
│  ├─ AndroidManifest.xml
│  ├─ res/mipmap-xxxhdpi/ic_launcher.png  应用图标
│  └─ build_apk.ps1                  APK 打包签名脚本（aapt2 + zipalign -P 16 + apksigner）
└─ src/
   ├─ lib.rs         共享 crate 根：状态机、输入（键鼠 / 触控）、相机、场景 / FX 组装、航空公司面板交互、存档读写、每帧渲染调度、android_main
   ├─ main.rs        Windows 入口（调用 desktop_main）
   ├─ screens.rs     菜单 / HUD / 暂停 / 帮助 / 结算 / 触控 HUD / 航空公司面板（概览 / 航线订单 / 机队 / 科技树）全部 2D 界面（含列表滚动窗口与地图条）
   ├─ ui.rs          2D 顶点批处理 + 字体图集（ab_glyph）
   ├─ flight.rs      飞行动力学与输入（含科技加成参数）
   ├─ combat.rs      任务逻辑：武器、无锁定自动追踪导弹、敌机 AI、波次、计分、评级、全机型接地判定 / 自动滑跑 / 订单结算
   ├─ airline.rs     航空公司经营：金钱、科技点、10 大类 × 100 项科技树（1000 项）、6 架客机机队、10 条订单、全 46 架机型价格与资金购买、SFAL2 存档（兼容 SFAL1 迁移）、结算公式与 skyforge_airline.txt 本地存档
   ├─ data.rs        46 种机型（40 战机 / 特种机 + 6 客机）数据、四种模式、5 张战区地图（岛屿/航点/配色/云参数）、环境配色
   ├─ models.rs      程序化飞机建模（作为 Blender 资产缺失时的回退；同时导出参数化机型规格）
   ├─ world.rs       多地图地形/城市天际线/云层/基地跑道/海面/航点环/机库平台（ACTIVE_MAP 活动地图）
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
cargo test --release       # 35 项单元测试：飞行模型 / 航空公司经营（全机型资金购买、SFAL1→SFAL2 旧档迁移、金币兑换科技点三档 ￥500→10 / ￥2,500→55 / ￥10,000→250 与余额不足保护、一键兑换科技点最优档位贪心拆解 / 零头留资金 / 不足 ￥50 保护 / 存档往返）/ 民航着陆与起飞模拟（自动飞控落 36 号跑道、跑道头接地、提前落地保护、俯冲仍坠毁、正常起飞离地不被按回跑道、提前落地后可再次起飞）/ 制空对抗击落每架 +￥5,000、极速穿环每环 +￥5,000 / 作者模式档位每次 ￥1,000,000 / 导弹无锁定自动追踪 / 任意机型在制空对抗中降落并再次起飞 + Blender 模型资产解析（46 架玩家机 + 4 架敌机共 50 条目）/ 与原程序化几何一致性测试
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
> - `SkyforgeRT.exe`（26,166,272 字节）：`4143AD871BA3809F43D104739A2CCA7A4D2C931003B4FE084DC92D5858E777D0`
> - `SkyforgeRT.apk`（25,006,583 字节）：`82330A6F5EECEA9DBBC5B4D6BF81D51C20B4C2382357AC980F39351FD623D283`

### 说明与已知限制

- 游戏**默认静音**（Windows 版按 `M` 开启合成音效：引擎轰鸣、加力、锁定音、告警、机炮与 UI 音）；**Android 版无音频输出**（静音运行）。
- **Android 版尚未在真机 / 模拟器上实测**：交叉编译、APK 结构、ELF 16 KB 页对齐、v2/v3 签名校验均已通过，但触控手感与各厂商 GPU 驱动（Vulkan / GLES 3.0）兼容性未经实机验证。
- Blender 导出的模型网格与原程序化几何逐顶点一致（最大误差 < 3e-4），画面观感与原版相同；要改造型请修改 `tools/blender/` 脚本后重新导出。
- 座舱视角为简化的机头视角（无独立座舱内饰建模）。
- 制空对抗中任何原因的坠机都会显示为「座机被敌机击落」的失败文案。
- 机库展示台会缓慢自转，超重型机（安-225 / B-2A / 运-20B / 图-160M）转到机头正对镜头时在画面中会显大，属正常透视效果；可拖动鼠标把视角转开。
- 多张战区地图的 3 套「模式时段光照」只作用于「曙光群岛」；冰原 / 熔漠 / 夜海 / 霓虹都会各有独立固定的天空与光照。
- **民航航线仅限「霓虹都会」地图**：选择民航航线模式时地图会自动切到地图 5，且必须驾驶已拥有的客机（战斗机不可执飞订单）；首次选该模式会自动切换到已拥有的客机（默认 C919）。
- 民航航线中若未能在跑道范围内以合规姿态接地（大角度俯冲 / 大坡度 / 失速 / 撞楼撞海等），该航班按失事处理：本单无收入与科技点，可在结算界面重飞；接地后会自动刹车滑跑，无需手动操作。整条跑道（含两端）都可接地；航段没飞完就提前落在跑道上不算坠毁，可原地重新起飞继续飞完航点。
- 存档 `skyforge_airline.txt` 与日志同目录（Windows：exe 同目录；Android：应用内部存储 `files/` 目录，与 `skyforge_rt.log` 同处）。删除该文件即可重置资金、已购机型（战机 / 客机）与科技树进度。
- **全部 46 架机型都要用资金购买**：新档只免费拥有歼-10C 猛龙与 C919 翔凤；旧版 SFAL1 存档首次读取会自动把原 40 架战机 / 特种机全部标记为已拥有（原已购客机保持不变），新四款战机与 C929 / A380-800 / S-1 仍需购买，随后以 SFAL2 格式写回。
- **作者模式 ￥1,000,000 奖励**：仅在 7878 档位 1（作者模式）与档位 2（超推狂暴）生效；标准档位下击落 / 穿环仍为 ￥5,000。
- **任意模式任意机型都可跑道降落**：巡航 / 制空对抗 / 极速穿环中任何战机、运输机、轰炸机或客机轻接地都能获得 S/A/B/C 评级与 +100～+500 着陆奖励分并再次起飞；大角度俯冲砸地 / 大坡度 / 失速仍按坠毁处理。
- 若运行异常，可查看 exe 同目录 `skyforge_rt.log`（含按键事件与 panic 信息）；Android 版日志位于应用内部存储 `/data/data/io.github.gw6767.skyforge/files/skyforge_rt.log`。

### 声明

- 本作是个人兴趣向的虚构游戏作品；机型名称、尺寸与性能多为艺术化、简化处理，所有模型均为 Blender 脚本建模的风格化近似，与任何飞机制造商、军方或组织无关，也不构成对真实装备性能的描述。
- 游戏内不含任何联网、内购或数据收集功能。

---

<a id="english"></a>

## English

### Overview

**Skyforge RT** (追光长空) is a 3D flight combat game written from scratch in Rust (`wgpu 26` + `winit 0.30`) with all aircraft modelled in Blender, shipping as both a **Windows executable** and an **Android APK**:

- **46 playable aircraft** — 40 combat / special-mission aircraft (from the J-10C and F-22A to the An-225, B-2A and Tu-160M; six high-thrust "HYPER" showstoppers — MiG-25PD, SR-71A, Su-47, J-36, X-15A-2, F-14D — and **four all-new top-tier fighters in v9.5: J-50 XuanNiao, MiG-41 Foxhound II, F-47 NGAD and the Skyforge X-900 Flagship (six perfect 100 stats)**) and **6 airliners** (COMAC C919, Airbus A320neo, Boeing 787-9 Dreamliner, COMAC C929, Airbus A380-800 and Skyforge S-1 Supersonic); each has its own **Blender-modelled** 3D model, dimensions, flight parameters and six stat bars.
- **One model asset, two platforms** — the Windows exe and the Android apk embed the very same Blender-exported asset `skyforge_models.bin` at compile time (50 airframe entries: 46 player aircraft + 4 Red Falcon enemy liveries, ~9.2 MB), so both look identical.
- **5 theatre maps** — Dawn Archipelago, Frostfall Reach, Ember Mesa, Nocturne Sea and the new **Neon Harbor City** (a dusk waterfront metropolis with skyscraper skyline, neon light bands and a landmark tower; a general-purpose theatre and the dedicated airspace of Airline Ops), each with its own terrain, islands, waypoints, clouds and sky palette.
- **4 game modes** — Cruise Training / Air Superiority / Time Attack / **Airline Ops**; the three combat modes combine freely with all 5 maps (15 combinations), while Airline Ops always flies over Neon Harbor City.
- **Airline management + 1,000 tech points** — fly an airliner through 8 city waypoints, return and land smoothly on Runway 36 to earn money and tech points based on your landing score and punctuality; **Air Superiority pays +￥5,000 per enemy shot down and Time Attack pays +￥5,000 per ring passed — and on the author tiers (author code 7878 tier 1 / 2) each kill or ring pays ￥1,000,000** (credited and saved instantly); convert funds straight into tech points on the Tech Tree tab (￥500 → 10, ￥2,500 → 55, ￥10,000 → 250; +10% / +25% bonus on the larger tiers) — or hit the full-width "★ 一键兑换科技点" (one-click exchange all) button at the bottom of the panel to convert every last yuan at the best tiers at once, keeping any remainder under ￥50 as cash — and spend tech points in a 10-category × 100-item = **1,000-item tech tree** (bonuses apply to all flight, landing and combat), with automatic local saving.
- **Every aircraft is bought with money** — all 46 jets / airliners must be unlocked with funds (a fresh save owns the J-10C and the C919 for free): select any aircraft in the hangar and press B or Enter to buy it, or buy airliners from the Fleet tab; v9.4 saves migrate automatically (all 40 original combat aircraft stay owned; the four new fighters and three new airliners must be bought).
- **No-lock, auto-tracking air-to-air missiles** — press F and the missile picks a target by itself (preferring enemies inside a forward 60° cone, otherwise the nearest one), flies a proportional-navigation lead pursuit, re-acquires another live enemy mid-flight if its target is destroyed or lost, and carries a proximity fuse for a wider hit radius.
- **Every aircraft can land on the runway in every mode** — not just airliners: any fighter / transport / bomber in any mode that returns and touches down gently on Runway 36 is credited with a safe landing, graded S / A / B / C from the same 0–100 landing score with a **+100 to +500 point** landing bonus, and can throttle up and take off again.
- **Ray-traced-style visuals** — real-time planar sea reflections, soft shadows, HDR + 4× MSAA, two-stage bloom, ACES tone mapping, procedural HDR sky and volumetric clouds.
- **Zero external assets** — no image, model or font files: aircraft meshes are an embedded Blender binary asset, and everything else is generated procedurally at startup.

### Highlights

- Custom WGSL render pipeline: shadows → planar reflection → HDR scene → bloom → tone mapping / grading → 2D UI overlay.
- Bank-to-turn flight: `A` / `D` rolls into a bank (up to ~57°) and turns coordinately, levelling out automatically on release; disable flight assist for free rolling.
- Complete air-combat loop: cannon, **auto-tracking air-to-air missiles that need no lock** (you may still pre-lock a target), incoming-missile warning (RWR), flare decoys, enemy AI (patrol / pursue / evade), two enemy waves, S/A/B/C/D rating.
- Infinite ammo — cannon, missiles and flares only need cooldown, counts never drop.
- **Cash rewards per kill / per ring** — Air Superiority pays ￥5,000 for every enemy shot down and Time Attack pays ￥5,000 for every ring passed; **on the author tiers (author code 7878 tier 1 / 2) every kill or ring pays ￥1,000,000**; the money is credited to the airline funds on the very frame of the event and saved immediately (kept even if you quit early); the kill / ring toast, the HUD status line ("奖金 ￥xx") and the gold reward strip on the result screen all show the running total (flat amounts, not multiplied by tech bonuses).
- **Money → tech point exchange** — the gold "金币兑换科技点 · CASH → TECH POINTS" panel at the bottom of the Tech Tree tab converts airline funds into tech points in one click: `￥500 → 10`, `￥2,500 → 55 (+10%)`, `￥10,000 → 250 (+25%)`, base rate ￥50 = 1 tech point; points are credited instantly to the available / earned / lifetime totals and auto-saved; a tier you cannot afford is greyed out and clicking it reports "无法兑换科技点：资金不足" without charging anything; the exchange rate is fixed and unaffected by Cabin Service / Business multipliers; the full-width gold "★ 一键兑换科技点" button below the tiers exchanges all of your money in one click by greedily picking the best tiers — ￥10,000 → 250 first, then ￥2,500 → 55, then ￥500 → 10, and finally the base rate ￥50 → 1 point for the rest, leaving any remainder under ￥50 in your wallet; the label previews "￥spent → +gain (change ￥left)" live, is greyed out below ￥50 ("资金不足（至少 ￥50 = 1 科技点）"), reports "无法一键兑换科技点：资金不足" without charging, and on success credits available / earned / lifetime tech points and auto-saves instantly;
- **Double afterburner thrust + halved weapon cooldowns** — above 93% throttle the afterburner bonus went from +30% to +60% of rated thrust, so full-afterburner level speed is now ~1.26× listed vmax (was 1.14×); the cannon interval is halved and the missile launch cooldown drops from 1.05 s to 0.52 s.
- **Author code `7878` cycles three tiers** — Standard → "Author Mode" (**infinite cannon + thrust 129 + ￥1,000,000 per kill / ring**) → "Overdrive" (**a buff for all 46 aircraft + ￥1,000,000 per kill / ring**) → Standard.
- **Airline Ops + Airline company panel** — press `L` in the hangar (or click "航空公司" in the top bar) to open the full-screen panel with four tabs: Overview / Route Orders / Fleet / Tech Tree — accept orders, buy airliners, upgrade a single item / max out one category / global one-click upgrade (cheapest first). **10 city-loop orders (￥2,600 – ￥52,000)**, **6 airliners (C919 owned by default, A320neo ￥16,800, 787-9 ￥68,000, C929 ￥120,000, A380-800 ￥220,000, Skyforge S-1 ￥360,000)** and 10 categories × 100 = 1,000 tech points, plus the **money → tech point exchange** panel at the bottom of the Tech Tree tab (￥500 → 10 / ￥2,500 → 55 / ￥10,000 → 250 + a full-width "★ 一键兑换科技点" exchange-all button).
- **Blender modelling pipeline** — scripts under `tools/blender/` build all 46 aircraft (40 combat / special-mission aircraft + 6 airliners, plus 4 Red Falcon enemy liveries) in Blender 5.3, producing an editable `.blend` source and `skyforge_models.bin` (SFM1), which is compiled into both the exe and the apk via `include_bytes!`.
- **Android touch build** — floating virtual stick + 6-button touch HUD, an "航空公司" (Airline) button in the top bar for the management panel, and an "Author code 7878" button on the pause screen so the three tiers work without a keyboard.
- Procedurally synthesized audio (muted by default on Windows, one-key toggle; the Android build runs silent).
- Draggable 3D hangar turntable whose platform scales with the aircraft's size.

### Running

Just double-click `SkyforgeRT.exe`; the hangar menu is ready within a few seconds (uploading the 50 embedded Blender models takes about 2 seconds).

- OS: Windows 10 / 11 x64 with a Vulkan- or DX12-capable GPU (developed and tested on an RX 580 at 1920×1080).
- The window starts at 1600×900; press `F11` or click "全屏" (Fullscreen) to toggle borderless fullscreen.
- **Starts muted** (no music, no sound effects). Press `M` or click "音效" (Sound) to enable.
- On first launch a `skyforge_rt.log` file is created next to the executable (startup, mission start, key presses, errors); the airline save `skyforge_airline.txt` lives in the same folder (written after the first flight settlement, purchase or upgrade).

#### Android build (APK)

Download and install `SkyforgeRT.apk` (requires Android 8.0+, arm64-v8a device with a Vulkan or OpenGL ES 3.0 driver).

- Launches in landscape straight into the hangar: drag with one finger in the 3D view to rotate it, tap to pick aircraft / mode / map, then tap "开始飞行" (Start) to sortie; the "航空公司" button in the top bar opens the management panel (accept orders / buy airliners / tech tree, all by tapping).
- In flight the HUD is touch-driven: press anywhere on the left half of the screen to summon a **floating virtual stick** (left / right = roll and bank-to-turn, up / down = pitch); six round buttons sit at the bottom right (cannon, missile, flares, afterburner, decelerate, camera); the pause button is at the top left (in Airline Ops the aircraft brakes automatically after touchdown — no manual braking needed).
- The pause screen has an "作者码 7878" button at the bottom left; each tap cycles one tier (Standard → Author Mode → Overdrive) and the label changes to "作者码 · 低难度" / "作者码 · 超推狂暴" accordingly.
- The Android build runs **silent** (the audio module is disabled on Android).
- **Known limitation**: the APK has been cross-compiled, signed (v2 + v3) and verified for 16 KB page alignment, but the development environment had no Android device or emulator, so **it has not been run on real hardware yet** — please open an issue if it fails to start.

### Controls

#### Hangar menu

| Action | Keys |
| --- | --- |
| Select aircraft (46) | `↑` / `↓` or `W` / `S`, or click the left-hand list (10 rows visible, auto-scrolls, scrollbar on the right; unowned aircraft carry a "未购买 · ￥price" tag, airliners carry a `PAX` badge) |
| Buy the selected aircraft | `B` (or press `Enter` / click "购买解锁 ￥xx" while it is unowned: enough funds → buys and unlocks it immediately, press Enter / click again to sortie; not enough funds → a banner shows the shortfall) |
| Switch mode (4) | `←` / `→` or `A` / `D`, or click the mode cards at the bottom |
| Switch theatre map (5) | `Tab` cycles, `1`–`5` selects directly, or click the map strip at the bottom-left (Airline Ops is fixed to Neon Harbor City) |
| Airline company panel | `L` (or the "航空公司" button in the top bar): Overview / Route Orders / Fleet / Tech Tree; while open, `1`–`4` switch tabs and `Esc` or `L` closes it; buttons are clickable; on the Tech Tree tab the bottom exchange panel offers three tier buttons plus a full-width "★ 一键兑换科技点" button that converts all funds at once |
| Start mission | `Enter` / `Space`, or click the start button ("执飞航班" — Fly Flight — in Airline Ops); an unowned aircraft goes through the purchase flow first |
| Rotate the hangar view | Click and drag inside the 3D view |
| Help / Fullscreen / Sound | Top-bar buttons "航空公司 / 帮助 / 全屏 / 音效", or `L` / `H` / `F11` / `M` |

#### In flight

| Action | Keys |
| --- | --- |
| Pitch | `S` / `↓` nose up, `W` / `↑` nose down |
| Turn (bank) | `A` / `D` or `←` / `→` — with flight assist on, banks and turns coordinately, auto-levels on release; with assist off, raw roll |
| Rudder | `Q` / `E` |
| Throttle | `Shift` afterburner / `Ctrl` decelerate |
| Airbrake | `X` |
| Cannon | `Space` (hold to fire) |
| Air-to-air missile | `F` (**no lock needed** — launches an auto-tracking missile that picks an enemy in the airspace; keeping the reticle on an enemy pre-locks that target as the priority) |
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
| Select aircraft / mode / map / start | Tap the corresponding buttons (the list and map strip are tappable too) |
| Airline company panel | The "航空公司" button in the top bar; tap inside the panel to accept orders / buy airliners / upgrade / switch tabs |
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
| **02 Air Superiority** | Two waves of "Red Falcon" enemies. They enter the airspace and launch missiles (the HUD shows an incoming-missile warning and range); evade with `C` flares and press `F` to launch an auto-tracking missile (no lock needed) to shoot them down. Clear both waves to win; being shot down fails the mission. **Each enemy shot down pays ￥5,000 instantly** (￥25,000 for all 5 across both waves; **￥1,000,000 per kill on the author tiers**, ￥5,000,000 for all 5), credited and saved the moment of the kill. Any aircraft may also return to the runway for a graded landing (+100 to +500 bonus points) and take off again. |
| **03 Time Attack** | 95 seconds on the clock — pass as many waypoints as possible. The countdown starts at lift-off (and pauses while you are safely stopped on the ground); each crash costs 6 seconds; remaining time is converted into bonus score. **Each ring passed pays ￥5,000 instantly** (￥40,000 for all 8; **￥1,000,000 per ring on the author tiers**), credited and saved the moment you fly through it. |
| **04 Airline Ops** | Fly an **owned airliner** (C919 / A320neo / 787-9 / C929 / A380-800 / S-1) on the accepted order over Neon Harbor City: after take-off pass 8 city waypoints in sequence (skyline → north bay → Cloud Peak → east bay) → return along the southern final-approach line and 6 green glide-slope rings, line up with Runway 36 and touch down smoothly → auto-brake rollout to a stop and settle **money and tech points** from the **landing score** and **punctuality**. |

> On Dawn Archipelago the three combat modes use three times of day: Cruise = dawn, Air Superiority = dusk, Time Attack = noon. The other theatres (Frostfall / Ember / Nocturne / Neon Harbor City) each have their own fixed lighting and sky palette. Airline Ops is fixed to Neon Harbor City and automatically switches to map 5 plus an owned airliner when selected.

**Infinite ammo**: cannons, missiles and flares are unlimited (HUD counts stay full); only launch cooldowns apply.

**Cash rewards per kill / per ring**: Air Superiority pays **+￥5,000** for every "Red Falcon" enemy shot down; Time Attack pays **+￥5,000** for every ring passed — and **on the author tiers (author code 7878 tier 1 "Author Mode" or tier 2 "Overdrive") each kill / ring pays ￥1,000,000 instead**. The money does not wait for the settlement screen — it is credited to the airline funds on the very frame of the kill / ring pass and written to `skyforge_airline.txt` immediately (so quitting early, failing the mission or retrying never loses it). The kill toast shows "击落 赤隼-XX +1900 · +￥5,000" (plus "（作者模式）" on the author tiers), the ring toast shows "穿环 01/08 通过 +250 · +￥5,000", the HUD status line shows the running "奖金 ￥xx", and the result screen adds a "击落奖金 / 穿环奖金" stat cell plus a gold reward strip ("击落 5 架敌机 × ￥5,000 · 现金奖励 +￥25,000 已入账 · 资金结余 ￥xx"; × ￥1,000,000 on the author tiers). The rewards are flat amounts unaffected by Cabin Service / Business tech multipliers; Cruise Training and Airline Ops do not trigger them (Airline Ops settles by order).

### Airline Ops & airline management

Open the full-screen management panel with "航空公司" in the hangar top bar (or `L`). Four tabs:

| Tab | Contents |
| --- | --- |
| **Overview** | Money / tech points / flights completed / hangar ownership (x / 46) / fleet size (x / 6) / tech-tree progress, the accepted order and a how-to-earn walkthrough (airline orders + ￥5,000 per kill in Air Superiority + ￥5,000 per ring in Time Attack + ￥1,000,000 per kill / ring on author-code tier 1 / 2 + the money → tech exchange tiers + one-click exchange-all) |
| **Route Orders** | **10 city-loop orders** (￥2,600 – ￥52,000) with an Accept button ("★ 已接单" when active), showing base pay, tech points, target on-time duration and aircraft requirement (any airliner / needs A320neo or better / needs a 787-9, C929, A380 or S-1 wide-body) |
| **Fleet** | 6 airliners (2 × 3 cards): COMAC C919 (owned by default), Airbus A320neo (￥16,800), Boeing 787-9 Dreamliner (￥68,000), COMAC C929 (￥120,000), Airbus A380-800 (￥220,000) and Skyforge S-1 Supersonic (￥360,000); purchases are permanent and saved, and each card shows the aircraft's dossier |
| **Tech Tree** | 10 categories × 100 items = **1,000 tech points**: pick a category → upgrade one level / "Max this category" / "Global one-click upgrade (cheapest first)"; a gold **money → tech point exchange** panel sits at the bottom (￥500 → 10 / ￥2,500 → 55 / ￥10,000 → 250) with a full-width gold "★ 一键兑换科技点" button (exchange all funds by greedy best tiers: ￥10,000 → 250 → ￥2,500 → 55 → ￥500 → 10 → base ￥50 → 1, keeping any remainder under ￥50 as cash) |

**The 10 tech categories (100 levels each, levels 0–100 stack)**:

| Category | Effect per level | Category | Effect per level |
| --- | --- | --- | --- |
| Propulsion | Afterburner thrust +0.4% | Business | Tech-point income +0.8% |
| Aerodynamics | Agility +0.3% / top speed +0.1% | Fuel Economy | Top speed +0.15% |
| Structure | Hull strength +0.5% | Weapons | Cannon / missile damage +0.6% |
| Avionics | Lock speed +0.8% | Armor | Damage taken −0.35% (floor 55%) |
| Cabin Service | Flight income +0.8% | Landing Ops | Landing tolerance & score bonus (+0.006 per level, cap 0.6) |

- Each category's 100 items are named from 10 tier names (微调 / 校准 / 强化 / 增压 / 超频 / 矢量 / 磁流 / 离子 / 聚变 / 曲率) × Roman numerals I–X. Upgrade cost grows with the level (`10 + 4×current level + 20×(current level÷10)` tech points); maxing one category costs 29,800 points in total.
- Tech bonuses apply to **every mode and every aircraft**: thrust, agility, top speed, hull strength, lock speed, weapon damage and damage reduction feed the flight / combat model; income and tech multipliers feed the settlement; Landing Ops widens the touchdown tolerances (higher allowed sink rate / bank), adds to the landing score and repairs a little hull on touchdown.
- **How an Airline Ops flight works**: pick "民航航线" in the hangar → the game switches to Neon Harbor City + an owned airliner → the clock starts at lift-off → pass 8 city waypoints (the HUD shows waypoint distance, elapsed time and an order status line; the radar marks the next waypoint) → after waypoint 6 the route swings onto a **final-approach line south of the city** (waypoint 7 `(420,150,3500)` → waypoint 8 `(0,105,3150)`, lined up with Runway 36 centreline and already at ~3° glide-slope height) → once the last ring is passed the approach phase begins: descend along 6 **green glide-slope rings** (z = 3450 → 3000 → 2550 → 2100 → 1650 → 1200 m, 450 m apart, ~3° slope) toward the green beacon column at the touchdown zone; the HUD shows distance to the touchdown zone, centreline offset, height above the runway, sink rate and heading error, and turns red when the sink rate limit is exceeded → touching down **anywhere on the full Runway 36 surface (ends included)** counts (wheels within 1.2 m of the surface) as long as pitch is between −37° and +20°, sink rate ≤ 30 m/s (up to +18 with maxed Landing Ops → 48 m/s), bank ≤ 32° (up to +9.6° → 41.6°) and speed ≥ 55% of stall speed; only exceeding those limits (steep dive into the ground / excessive bank / stall) is treated as a crash (flight lost, no payout for this order, retry allowed) → a good touchdown enters the auto-brake rollout, and coming to a stop ends the flight and settles the order.
- **Early-touchdown protection**: if you set the airliner down safely on the runway before all 8 city waypoints are flown (before the approach phase), it is **no longer a crash** — the landing simply scores nothing and does not settle the order, all passed waypoints are kept, a toast "尚未飞完 8 个城市航点 · 落地不计成绩" appears, and you can throttle up, take off again and finish the route; a genuine steep dive into the ground / excessive bank / stall still crashes.
- **Take-off & landing gear**: hold Shift to spool up and, once past the **rotation speed (0.82 × rated take-off speed, ≈85 m/s for the C919)**, hold S / ↓ to pull the nose up and lift off right away (the HUD speed block shows "rotation speed / current speed"); the gear retracts automatically once 40 m above the runway during climb-out (toast "起落架已收起"), **extends automatically** when the 8th waypoint starts the approach phase (HUD shows "进近着陆 · 起落架放下") and is always down during the ground roll / auto-brake rollout; after an early touchdown, throttle up and pull to take off again — passed waypoints are kept. (v9.2 fix: in v9.1 the touchdown check re-captured the aircraft on the very frame it lifted off, gluing it to the runway — lift-off frames and the climb-out are now excluded from touchdown capture.)
- **Landing in every mode and with every aircraft (v9.5)**: landing is no longer limited to Airline Ops — in Cruise Training, Air Superiority and Time Attack any of the 46 aircraft that approaches the runway drops its gear automatically (toast "起落架已放下 · 对准跑道轻接地即可降落") and a gentle touchdown (wheels within 1.2 m of the surface, pitch −37°…+20°, sink rate ≤ 30 m/s, bank ≤ 32°, speed ≥ 55% of stall speed) counts as a **successful landing**: the same 0–100 landing score gives an S / A / B / C grade and a **+100 to +500 point** bonus (score × 5), the aircraft settles on the ground with the throttle at idle and a little HP repaired, and you can hold Shift to roll and hold S / ↓ past rotation speed to take off again. A steep dive into the ground / excessive bank / stall still crashes.
- **Landing score (0–100)**: starts at 100 and deducts sink rate × 2.4, centreline offset × (24 / 22 m), bank × 1.15 and excess touchdown speed × 0.22 (max 18), plus the Landing Ops bonus (up to +10), floored at 20. Grades: **Perfect S ≥ 92 / Smooth A ≥ 80 / Pass B ≥ 65 / Bumpy C**.
- **Settlement formulas**: money = order pay × (0.55 + 0.45 × landing score / 100) × Cabin Service multiplier, × 0.85 if late (elapsed > target + 10 s), rounded to the nearest 10 with a ￥10 floor; tech points = order tech × (0.60 + 0.40 × landing score / 100) × Business multiplier, minimum 1. Starting funds are ￥5,000 with 0 tech points; all progress is auto-saved to `skyforge_airline.txt`.
- **Money → tech points**: the gold "金币兑换科技点 · CASH → TECH POINTS" panel at the bottom of the Tech Tree tab (it also shows your current funds and available tech points) buys tech points with airline funds in three fixed tiers — `￥500 → 10`, `￥2,500 → 55` (+10%), `￥10,000 → 250` (+25%); base rate ￥50 = 1 tech point and the bonus on larger tiers is a flat amount not multiplied by tech bonuses. Points land immediately in the available tech points and the earned / lifetime counters and are written to `skyforge_airline.txt` right away; an unaffordable tier is greyed out, and clicking it reports "无法兑换科技点：资金不足（需 ￥xx，当前 ￥yy）" without charging anything.
- **One-click exchange all**: the full-width gold "★ 一键兑换科技点" button at the very bottom of the same panel converts all of your current money at the best tier combination in one click — greedy order ￥10,000 → 250 → ￥2,500 → 55 → ￥500 → 10 → base ￥50 → 1 point, with the remainder under ￥50 (￥0–￥49) kept as cash; the label previews "￥spent → +gain (change ￥left)" live, turns grey below ￥50 ("资金不足（至少 ￥50 = 1 科技点）") and clicking it reports "无法一键兑换科技点：资金不足（至少需要 ￥50 = 1 科技点，当前 ￥xx）" without charging anything; on success the gain lands immediately in the available / earned / lifetime tech points and is written to `skyforge_airline.txt` (the toast and log record the amount spent, points gained, change kept and resulting balances).
- **The 10 orders**: Morning Commute · City Loop (￥2,600 / 40 tech / 240 s / any airliner) → Neon Sightseeing · Skyline (￥3,600 / 60 / 230 s / any) → Harbor Night Flight · East Port Corridor (￥5,200 / 90 / 220 s / any) → Cross-Bay Business Express (￥6,800 / 120 / 210 s / needs A320neo or better) → Cloud Peak Scenic Flight (￥8,600 / 160 / 220 s / needs A320neo or better) → City VIP Loop (￥11,000 / 200 / 210 s / needs A320neo or better) → Dreamliner Wide-body Showcase (￥18,000 / 320 / 200 s / needs a wide-body) → Skyforge One · Flagship Transoceanic (￥26,000 / 480 / 200 s / needs a wide-body) → **C929 · Intercontinental Express (￥36,000 / 620 / 190 s / needs a wide-body)** → **Skyforge S-1 · Supersonic Flagship Flight (￥52,000 / 950 / 165 s / needs a wide-body)**. Wide-body airliners are the 787-9, C929, A380-800 and S-1.
- Combat jets cannot fly airline orders; unowned aircraft carry a "未购买" (not owned) / "未购买 ￥price" tag in the hangar list. Airliners can be bought on the Fleet tab or straight from the hangar; combat aircraft are bought in the hangar with `B` / `Enter`.
- **Buying every aircraft with money & the SFAL2 save**: a fresh save only owns **04 J-10C** and **41 C919** for free; the other 44 aircraft (39 combat / special-mission aircraft + 5 airliners) cost money — select an unowned aircraft in the hangar and press `B` or `Enter` (or click "购买解锁 ￥xx") to pay and unlock it, saved automatically; if funds are short a banner shows the price and your current balance. The save format is now **SFAL2** (a 46-bit ownership bitmap); reading a v9.4 **SFAL1** save automatically keeps all 40 original combat aircraft owned and keeps your purchased airliners, then rewrites the file as SFAL2.
- **Any aircraft can land in any mode**: in Cruise / Air Superiority / Time Attack the landing gear extends automatically near the runway (toast "起落架已放下 · 对准跑道轻接地即可降落"), and a gentle touchdown anywhere on Runway 36 is graded S/A/B/C with the same 0–100 score and pays a **+100 to +500 point** bonus; throttle up with Shift, then hold S / ↓ past rotation speed to take off again. In Time Attack the countdown pauses while stopped on the ground.

### Author code 7878 (three-tier cycle)

Type `7` `8` `7` `8` (top row or numpad) in the **hangar menu** or on the **pause screen**; each entry cycles one step:

| Tier | Top-bar badge | What it does |
| --- | --- | --- |
| 0 · Standard | — | Default difficulty |
| 1 · Author Mode (infinite cannon + thrust 129 + ￥1,000,000 per kill / ring) | green "作者模式 · 无限机炮 · 每次 ￥1,000,000" badge (pause-panel badge reads "作者模式 · 无限机炮 · 推力129 · 每次 ￥1,000,000") | Easier enemies + infinite cannon + thrust 129 on every airframe + ￥1,000,000 per kill / ring (below) |
| 2 · Overdrive (all 46 aircraft buffed + ￥1,000,000 per kill / ring) | orange "超推狂暴 · 46 架全机增益 · 每次 ￥1,000,000" badge | Buffs every one of the 46 aircraft and pays ￥1,000,000 per kill / ring (below) |

The active tier is shown immediately in the hangar top bar, the HUD top strip ("作者模式 · 无限机炮 · 每次 ￥1,000,000" / "超推狂暴 · 每次 ￥1,000,000") and the pause-panel badge. Toggling mid-flight from the pause screen re-bases the hull HP to the new maximum while keeping the current damage percentage.

**① Author Mode (infinite cannon + thrust 129)**
- **Infinite cannon** — the gun cooldown is wiped: hold the trigger for continuous twin-barrel fire (60 bursts ≈ 120 rounds per second, frame-rate independent); the HUD weapon card reads "无限连射" and no cooldown ever applies.
- **Thrust 129** — rated thrust is pinned to 129 on every airframe (the stock maximum is now the Skyforge X-900's 56), so take-off rolls and acceleration are near-instant (top speed still obeys the 1.28× vmax clamp).
- Enemy HP −30%, slower speed and turn rate; enemy missile salvos capped at 1 with roughly double the launch interval, slower and shorter-lived missiles.
- Enemy cannon range is shorter, firing windows narrower, spread doubled, bursts shorter and cooldowns longer.
- Damage taken by the player from missiles / cannon / collisions drops to 45%.
- Crash penalties are reduced: Cruise −50 points (from −200), Time Attack −2.5 s (from −6 s), respawn delay down to 1.2 s.
- Missile lock speed +50%.
- **￥1,000,000 per kill / per ring** — every enemy shot down in Air Superiority and every ring passed in Time Attack credits ￥1,000,000 on the spot and saves it (the kill toast appends "（作者模式）"; the HUD "奖金" line and the result-screen reward strip both show ￥1,000,000 per event).

**② Overdrive (all 46 aircraft, from the An-225 and the six airliners to the Skyforge X-900)**
- Thrust ×1.60 and top-speed cap ×1.25: full-afterburner level speed reaches ~1.58× listed vmax (e.g. the J-20 goes from 1.26× to 1.58×, roughly 560 → 885 m/s), and take-off rolls get much shorter.
- Agility ×1.35: pitch / roll / yaw rates and banked turns.
- Hull HP ×1.50 and incoming missile / cannon / collision damage ×0.70.
- Cannon interval ×0.70 with ×1.30 damage per round; missile cooldown ×0.75 (0.52 → 0.39 s) with faster, more agile and harder-hitting (×1.25) missiles.
- Missile lock speed ×1.6.
- Visual feedback: longer, brighter afterburner plumes, wider camera FOV under afterburner, and the throttle bar reads "加力 · 狂暴".
- **￥1,000,000 per kill / per ring** — same as Author Mode: every enemy shot down in Air Superiority and every ring passed in Time Attack credits ￥1,000,000 instantly and saves it (Overdrive + million-yen rewards stack).

### 46 aircraft (40 combat / special-mission aircraft + 6 airliners)

| # | Aircraft | Role | # | Aircraft | Role |
| --- | --- | --- | --- | --- | --- |
| 01 | An-225 Mriya `HEAVY` | Six-engine ultra-heavy strategic airlifter | 24 | F-16V Fighting Falcon | Light multirole fighter |
| 02 | J-20 Chengdu | Heavy stealth air-superiority fighter | 25 | F/A-18E Super Hornet | Carrier-based multirole fighter |
| 03 | J-16 | Twin-seat, twin-engine heavy multirole fighter | 26 | F-117A Nighthawk | Stealth attack aircraft |
| 04 | J-10C | Single-engine light multirole fighter (free starter) | 27 | A-10C Thunderbolt II | Close air support attack aircraft |
| 05 | J-35A | Medium twin-engine stealth multirole fighter | 28 | B-2A Spirit `HEAVY` | Stealth flying-wing strategic bomber |
| 06 | F-22A Raptor | 5th-gen heavy stealth air-superiority fighter | 29 | Y-20B Kunpeng `HEAVY` | Four-engine heavy strategic airlifter |
| 07 | F-35A Lightning II | 5th-gen single-engine stealth multirole fighter | 30 | Tu-160M White Swan `HEAVY` | Supersonic strategic bomber |
| 08 | Su-57 Felon | Russian 5th-gen heavy stealth fighter | 31 | MiG-25PD Foxbat `HYPER` | Twin-engine turbojet brute-force interceptor |
| 09 | Eurofighter Typhoon | Twin-engine canard-delta multirole fighter | 32 | SR-71A Blackbird `HYPER` | Ultimate-speed high-altitude recon interceptor |
| 10 | Dassault Rafale | Twin-engine canard multirole fighter | 33 | Su-47 Berkut `HYPER` | Forward-swept-wing super-agility demonstrator |
| 11 | J-11B | Heavy air-superiority fighter | 34 | J-36 `HYPER` | Tri-engine tailless 6th-gen heavy fighter |
| 12 | J-15T Flying Shark | Carrier-based heavy multirole fighter | 35 | X-15A-2 `HYPER` | Rocket-powered hypersonic testbed |
| 13 | J-8F Finback | High-altitude high-speed interceptor | 36 | F-14D Super Tomcat `HYPER` | Carrier-based heavy fleet defender |
| 14 | J-16D Growler | Electronic-warfare fighter | 37 | J-50 XuanNiao `HYPER` | 6th-gen tailless carrier-based heavy fighter |
| 15 | JL-10 Falcon | Advanced trainer / light attack aircraft | 38 | MiG-41 Foxhound II `HYPER` | Hypersonic long-range interceptor |
| 16 | Su-27 Flanker | Heavy air-superiority fighter | 39 | F-47 NGAD `HYPER` | 6th-gen manned / unmanned teaming air-dominance fighter |
| 17 | Su-35S Super Flanker | Super-maneuverable heavy fighter | 40 | Skyforge X-900 Flagship `HYPER` | Skyforge Project ultimate hypersonic demonstrator (strongest fighter in the game) |
| 18 | MiG-29 Fulcrum | Frontline air-superiority fighter | 41 | COMAC C919 `PAX` | Domestic trunk-line airliner (free starter) |
| 19 | MiG-31BM Foxhound | High-altitude high-speed interceptor | 42 | Airbus A320neo `PAX` | Fuel-saving single-aisle trunk-line airliner |
| 20 | Su-34 Fullback | Fighter-bomber | 43 | Boeing 787-9 Dreamliner `PAX` | Wide-body long-haul airliner |
| 21 | Mirage 2000-5 | Single-engine delta-wing fighter | 44 | COMAC C929 `PAX` | Domestic wide-body long-haul airliner |
| 22 | JAS-39E Gripen | Light multirole fighter | 45 | Airbus A380-800 `PAX` | Quad-engine double-deck ultra-large long-haul airliner |
| 23 | F-15EX Eagle II | Heavy air-superiority fighter | 46 | Skyforge S-1 Supersonic `PAX` | Supersonic flagship trunk-line airliner (strongest airliner in the game) |

- **All 46 aircraft are bought with money**: a fresh save owns `04 J-10C` and `41 C919` for free, while the other 44 are unlocked at their listed price (select one in the hangar and press `B` / `Enter` or click "购买解锁 ￥xx"; airliners can also be bought on the Fleet tab). Stronger aircraft cost more — the four new fighters and the three new airliners sit at the top of the price list.
- **All 46 aircraft are modelled in Blender**: the Blender Python scripts under `tools/blender/` build mesh objects in Blender 5.3 (two objects per aircraft — airframe + landing gear — sharing a vertex-attribute PBR material, with custom normals), save `assets/models/skyforge_models.blend` and export `assets/models/skyforge_models.bin` (SFM1). Aircraft 01–10 and the B-2A are hand-modelled (`sf_hc.py`); 11–46 come from the **parametric spec table** (`AirSpec` → `air_specs.json` + `sf_spec.py`, 36 specs): blended fuselage lofts, 5 canopy styles (bubble / tandem / side-by-side / transport window band / stealth hump), box / side-box / DSI intakes, wings (anhedral/dihedral, wingtip pods, forward-swept wings, canards), single / twin / canted twin / V-tail / T-tail / twin-boom / **tailless** tails, single / paired / wide-spaced twin / podded 2–4 engine layouts / **triple engines (two flanking + one dorsal centre)**, single / dual / four-wheel bogie landing gear and dedicated liveries; the six airliners add an airliner window-band canopy, under-wing high-bypass twin / quad engine pods, a fin accent band and wide-track dual-wheel main gear.
- The B-2A Spirit is a separately hand-modelled flying wing with a sawtooth trailing edge (4 exhausts + small cockpit hump).
- The four heavies (An-225, B-2A, Y-20B, Tu-160M) carry an orange `HEAVY` badge in the list.
- The ten "HYPER" aircraft (31–40: MiG-25PD, SR-71A, Su-47, J-36, X-15A-2, F-14D plus the new J-50, MiG-41, F-47 and Skyforge X-900) carry a red `HYPER` badge in the list.
- The six airliners (41–46) carry a cyan `PAX` badge in the list, replaced by a grey "未购买" (not owned) tag until purchased.
- Every aircraft has its own dossier: dimensions, weight, crew, powerplant, weapons, six stat bars and a quote.

#### Four "super" new fighters (37–40 · v9.5 · strongest stats in the game right now)

| # | Aircraft | Role | Top speed | Thrust | Price | What makes it fun |
| --- | --- | --- | --- | --- | --- | --- |
| 37 | J-50 XuanNiao | 6th-gen tailless carrier-based heavy fighter | 700 m/s | 46 | ￥150,000 | Tailless lambda wing with all-moving wingtips and 2-D stealth nozzles; HP 150, 10 missiles, 8 flares; stats 100 / 100 / 99 / 98 / 97 / 94 |
| 38 | MiG-41 Foxhound II | Hypersonic long-range interceptor | 780 m/s | 50 | ￥130,000 | Two scramjet / turbofan combined-cycle engines — fastest fighter in the game (780 m/s); HP 140, 8 missiles, 6 flares; pure straight-line interception brute force |
| 39 | F-47 NGAD | 6th-gen manned / unmanned teaming air-dominance fighter | 730 m/s | 48 | ￥160,000 | Flat wide-body tailless layout with under-wing stealth intakes and adaptive-cycle engines; HP 155, 10 missiles, 8 flares, cannon 0.040 s / 8.5 dmg — second only to the X-900 overall |
| 40 | Skyforge X-900 Flagship | Skyforge Project ultimate hypersonic demonstrator | 820 m/s | 56 | ￥260,000 | **Strongest fighter in the game**: three combined-cycle engines and six perfect 100 stats; HP 180, 12 missiles, 10 flares, cannon 0.036 s / 10 dmg; #1 in both top speed (820 m/s) and thrust (56) |

> Top speed and thrust are in-game values (speed in m/s; Mach = speed ÷ 340). All four newcomers are built by the Blender parametric script (`sf_spec.py`).

#### Six airliners "PAX" (41–46 · the stars of Airline Ops)

| # | Aircraft | Role | Top speed | Thrust | Price | Highlights |
| --- | --- | --- | --- | --- | --- | --- |
| 41 | COMAC C919 | Domestic trunk-line airliner | 262 m/s | 13.5 | ￥0 (starter fleet) | LEAP-1C under-wing high-bypass twin engines + winglets, white fuselage with China-blue cheatline; HP 165, 2 missiles, 6 flares; gentle handling — ideal for new captains |
| 42 | Airbus A320neo | Fuel-saving single-aisle trunk-line airliner | 268 m/s | 14.5 | ￥16,800 | New-generation high-bypass engines + sharklets; best thrust-to-weight among the single-aisle airliners; HP 160, 2 missiles, 6 flares; unlocks the "needs A320neo or better" business express and mid/high-paying orders |
| 43 | Boeing 787-9 Dreamliner | Wide-body long-haul airliner | 290 m/s | 22.0 | ￥68,000 | 62.8 m long, 60.1 m span, 17 m tall; HP 215, 2 missiles, 8 flares; unlocks every wide-body order ("Dreamliner Wide-body Showcase", "Skyforge One · Flagship Transoceanic", etc.) |
| 44 | COMAC C929 | Domestic wide-body long-haul airliner | 296 m/s | 25.0 | ￥120,000 | 63.7 m long, 61.0 m span, HP 240, 2 missiles, 10 flares; twin CJ-2000-class high-bypass turbofans give it first-class airliner acceleration and climb — clears every wide-body order |
| 45 | Airbus A380-800 | Quad-engine double-deck ultra-large long-haul airliner | 286 m/s | 32.0 | ￥220,000 | 72.7 m long, 79.8 m span — the biggest airliner in the game; four engines, HP 300 (toughest airliner), 4 missiles, 12 flares |
| 46 | Skyforge S-1 Supersonic | Supersonic flagship trunk-line airliner | 460 m/s | 36.0 | ￥360,000 | **Strongest airliner in the game**: four afterburning turbofans + delta wing with all-moving canards; 460 m/s top speed, thrust 36, HP 260, 4 missiles, 12 flares; #1 among airliners in speed, thrust, protection and handling; flies the most lucrative "Skyforge S-1 · Supersonic Flagship Flight" (￥52,000) |

> All six carry the `PAX` airliner tag (cyan badge in the list): they can be flown in any mode (and can land in any mode too), but only an owned airliner may fly an Airline Ops order, and in Airline Ops they never need to fire (the HUD weapon card reads "机炮 / 民航客机 / —"). Parameters: rotation speed vto 104 / 102 / 108 / 110 / 118 / 112 m/s, stall speed vstall 62 / 60 / 64 / 63 / 66 / 62 m/s.

<details>
<summary><b>Full price list — all 46 aircraft (￥ · free on a fresh save: 04 J-10C and 41 C919)</b></summary>

| # | Aircraft | Price | # | Aircraft | Price |
| --- | --- | --- | --- | --- | --- |
| 01 | An-225 Mriya | ￥88,000 | 24 | F-16V Fighting Falcon | ￥11,000 |
| 02 | J-20 Chengdu | ￥36,000 | 25 | F/A-18E Super Hornet | ￥21,000 |
| 03 | J-16 | ￥26,000 | 26 | F-117A Nighthawk | ￥18,000 |
| 04 | J-10C | ￥0 (free starter) | 27 | A-10C Thunderbolt II | ￥6,000 |
| 05 | J-35A | ￥30,000 | 28 | B-2A Spirit | ￥52,000 |
| 06 | F-22A Raptor | ￥38,000 | 29 | Y-20B Kunpeng | ￥16,000 |
| 07 | F-35A Lightning II | ￥28,000 | 30 | Tu-160M White Swan | ￥58,000 |
| 08 | Su-57 Felon | ￥34,000 | 31 | MiG-25PD Foxbat | ￥10,000 |
| 09 | Eurofighter Typhoon | ￥22,000 | 32 | SR-71A Blackbird | ￥66,000 |
| 10 | Dassault Rafale | ￥22,000 | 33 | Su-47 Berkut | ￥27,000 |
| 11 | J-11B | ￥14,000 | 34 | J-36 | ￥48,000 |
| 12 | J-15T Flying Shark | ￥17,000 | 35 | X-15A-2 | ￥56,000 |
| 13 | J-8F Finback | ￥7,000 | 36 | F-14D Super Tomcat | ￥23,000 |
| 14 | J-16D Growler | ￥20,000 | 37 | J-50 XuanNiao | ￥150,000 |
| 15 | JL-10 Falcon | ￥4,000 | 38 | MiG-41 Foxhound II | ￥130,000 |
| 16 | Su-27 Flanker | ￥12,000 | 39 | F-47 NGAD | ￥160,000 |
| 17 | Su-35S Super Flanker | ￥19,000 | 40 | Skyforge X-900 Flagship | ￥260,000 |
| 18 | MiG-29 Fulcrum | ￥8,000 | 41 | COMAC C919 | ￥0 (free starter) |
| 19 | MiG-31BM Foxhound | ￥11,000 | 42 | Airbus A320neo | ￥16,800 |
| 20 | Su-34 Fullback | ￥15,000 | 43 | Boeing 787-9 Dreamliner | ￥68,000 |
| 21 | Mirage 2000-5 | ￥13,000 | 44 | COMAC C929 | ￥120,000 |
| 22 | JAS-39E Gripen | ￥9,000 | 45 | Airbus A380-800 | ￥220,000 |
| 23 | F-15EX Eagle II | ￥24,000 | 46 | Skyforge S-1 Supersonic | ￥360,000 |

</details>

### Five theatre maps

Pick a map on the "战区地图" (theatre) strip at the bottom of the left panel in the hangar (`Tab` to cycle, `1`–`5` for direct selection, or click). The HUD shows the current theatre badge at the left of the top bar, and the radar draws the real island outlines of that theatre.

| # | Theatre | Terrain & lighting | Islands |
| --- | --- | --- | --- |
| 1 | **Dawn Archipelago** | Mixed tropical isles — green islands, snow peaks, red rock and mist; lighting follows the mode: dawn / dusk / noon | Dawn Island, Emerald Atoll, Sky Pillar, Red Rock Island, Mistveil Island (5 mixed) |
| 2 | **Frostfall Reach** | Five year-round snow peaks piercing a lead-blue sea, crisp air and very high visibility (Frost Clear Sky) | Frostfang, Ice Dome Peak, White Whale Reef, Rift Ice Gorge, Permafrost Plain (5 snow peaks) |
| 3 | **Ember Mesa** | Terraced mesas and wind-eroded pillar forests dyed ochre-red; the sunset turns the sea copper and dust haze lowers visibility (Ember Sunset) | Ember Mesa, Danxia Island, Flame Mountain, Wind Pillars (4 red-rock) + Crescent Oasis (atoll) |
| 4 | **Nocturne Sea** | Deep-blue moonlit night with a cold moon; moonlight paints the mist-island ridges and atolls silver-blue and lays a glitter path across the sea (Polar Night Moon) | Shadow Isle, Eclipse Peak, Mist Island (3 mist) + Star Ring Atoll, Phosphor Atoll (2 atolls) |
| 5 | **Neon Harbor City** | A waterfront metropolis at dusk: skyscrapers light up along the skyline, neon light bands and a landmark tower shimmer in the bay, warm orange horizon under a blue-hour sky (Blue-Hour Neon); **a general-purpose theatre and the dedicated airspace of Airline Ops** | Skyforge Main City, East Port Peninsula, West Bay District (3 city plateaus covered with skyscraper clusters / neon bands / the Skyforge Tower / East Port Twin Towers) + Cloud Peak (snow peak) + Lighthouse Reef (atoll) |

- Every map has its own 8 waypoints, terrain mesh, cloud distribution and altitude band (different seeds, cluster counts and altitude ranges) and its own palette; the 8 city waypoints of Neon Harbor City loop around the city (skyline → north bay → Cloud Peak → east bay); the last two (`(420,150,3500)` → `(0,105,3150)`) form a final-approach line straight onto Runway 36, followed by 6 green glide-slope rings down to the touchdown zone.
- Switching a map immediately swaps terrain, clouds and sky for both the hangar and the sortie; enemy AI, radar, terrain-crash checks and round logic all follow the active map.
- The three combat modes (Cruise Training / Air Superiority / Time Attack) work on all 5 maps (15 combinations); Airline Ops is fixed to Neon Harbor City.

### Graphics & tech

- **Custom render pipeline (wgpu 26 / WGSL)**: HDR (RGBA16F) × 4× MSAA scene → bloom chain (bright-pass + two-stage Gaussian blur) → ACES tone mapping & grading (contrast / saturation / vignette / film grain / chromatic aberration) → 2D UI overlay.
- **Ray-traced-style effects**:
  - Real-time **planar sea reflection** (half-resolution mirror pass with sky / islands / aircraft reflections and sun glitter); toggle with `G`.
  - 2048² soft shadows (PCF sampling).
  - Procedural HDR sky: sun disc + atmospheric glow + cirrus; 3 time-of-day palettes for Dawn Archipelago plus Frost Clear Sky / Ember Sunset / Polar Night Moon / Blue-Hour Neon (7 palettes in total).
  - Volumetric billboard clouds, exhaust and afterburner plumes, flares, tracers, missile smoke trails, splash and debris FX.
  - Hangar scene: glowing circular platform, light masts, rotating turntable and aircraft-switch swing animation (platform size adapts to the aircraft).
  - Neon Harbor City skyline: procedural skyscraper clusters (glass curtain walls + lit windows), neon light bands, the Skyforge Tower and East Port Twin Towers on the city plateaus, plus waypoint light pillars and a return-approach guidance ring in Airline Ops.
- **Multi-map rendering**: 113 static mesh slots plus 1 ocean slot (114 mesh slots in total) — 5 terrain meshes + 46 player airframe / gear sets + 4 enemy airframe / gear sets + base / radar / waypoint rings / hangar / missiles / city skyline; every aircraft mesh comes from the Blender-exported asset (`skyforge_models.bin`, 50 entries, ~9.2 MB), falling back to the legacy procedural builder if an entry is missing.
- **Cross-platform**: the same shared crate `lib.rs` compiles to a native Windows exe (`main.rs` → `desktop_main`) and to the Android native library `libskyforge.so` (`android_main`, exported `#[no_mangle]` for NativeActivity); on Android wgpu uses the Vulkan backend with automatic OpenGL ES fallback.
- **Flight model**: lift / drag / thrust / stall, landing gear and ground roll, runway constraints, afterburner thrust (+60% above 93% throttle), G-load and overload cues, terrain / sea crash detection, mid-air respawn, bank-to-turn coordination.
- **Combat**: cannon (fire rate / spread / hit statistics), **no-lock auto-tracking air-to-air missiles** (press F to fire; auto target pick with forward-60°-cone priority, mid-flight re-acquisition, proportional-navigation lead, proximity fuse; the lock ring / target box / lock tone remain as an optional pre-lock aid), RWR incoming-missile warning, flare decoys, enemy AI (patrol / pursue / evade), wave spawning, scoring and S/A/B/C/D rating with remarks, runway touchdown with a landing bonus in every mode and for every aircraft.
- **UI**: vector HUD rendered with an embedded Chinese/English glyph font (speed / Mach / altitude / vertical speed / G / throttle / afterburner bar / heading compass / weapon cards / radar / reticle / lock ring / warning banners / toasts / hints / mission progress / Airline Ops order status line and waypoint radar). The main menu (scrollable aircraft list + scrollbar + theatre strip + money/tech/order wallet strip), the **Airline company full-screen panel** (Overview / Route Orders / Fleet / Tech Tree), pause, help and result overlays are all drawn procedurally.

### Blender modelling pipeline

- **Scripts in `skyforge-rt/tools/blender/`**:
  - `build_skyforge_models.py` — entry point, run headless via `blender -b --factory-startup --python …`;
  - `sf_core.py` — vectors / matrices, material roles and the mesh builder (lofted fuselages, wings, fins, boxes, cylinders, ellipsoids, …);
  - `sf_hc.py` — 10 hand-modelled aircraft (An-225, J-20, J-16, J-10C, J-35A, F-22A, F-35A, Su-57, Typhoon, Rafale) + B-2A;
  - `sf_spec.py` + `air_specs.json` — the 11–46 parametric aircraft (36 specs: combat aircraft 11–40 plus airliners 41–46; the spec table is dumped from `data.rs` by `cargo test dump_air_specs_and_stats`, so it stays in sync with the aircraft data).
- **Outputs**:
  - `assets/models/skyforge_models.blend` — Blender source file with 50 airframe objects (46 player aircraft + 4 enemy liveries; each split into airframe + landing-gear objects sharing the vertex-attribute PBR material `Skyforge_PBR`), editable in Blender;
  - `assets/models/skyforge_models.bin` — SFM1 binary asset (50 entries: 46 player + 4 Red Falcon enemy liveries, 9,233,392 bytes) embedded into both exe and apk via `include_bytes!`.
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
│  ├─ models/skyforge_models.blend   Blender source file (50 airframe objects)
│  └─ simhei.ttf                     embedded CJK font
├─ tools/blender/                    Blender modelling scripts & parametric spec table (see previous section)
├─ android/
│  ├─ AndroidManifest.xml
│  ├─ res/mipmap-xxxhdpi/ic_launcher.png  app icon
│  └─ build_apk.ps1                  APK packaging/signing script (aapt2 + zipalign -P 16 + apksigner)
└─ src/
   ├─ lib.rs         shared crate root: state machine, input (keyboard/mouse + touch), camera, scene/FX assembly, airline-panel interaction, save-file I/O, per-frame rendering, android_main
   ├─ main.rs        Windows entry point (calls desktop_main)
   ├─ screens.rs     menu / HUD / pause / help / result / touch HUD / Airline company panel (Overview / Route Orders / Fleet / Tech Tree) 2D screens (incl. scrolling list window & theatre strip)
   ├─ ui.rs          2D vertex batching + glyph atlas (ab_glyph)
   ├─ flight.rs      flight dynamics & controls (takes the tech bonus)
   ├─ combat.rs      mission logic: weapons, no-lock auto-tracking missiles, enemy AI, waves, scoring, rating, touchdown check for every aircraft / auto-brake rollout / Airline Ops order settlement
   ├─ airline.rs     airline management: money, tech points, 10 × 100 tech tree (1,000 items), 6-airliner fleet, 10 orders, prices for all 46 aircraft, money purchases, SFAL2 save (+ SFAL1 migration), settlement formulas and the skyforge_airline.txt local save
   ├─ data.rs        46 aircraft definitions (40 combat / special-mission aircraft + 6 airliners), 4 modes, 5 theatre maps (islands/waypoints/palettes/cloud params), env palettes
   ├─ models.rs      procedural aircraft modelling (fallback when the Blender asset is missing; also dumps the parametric spec)
   ├─ world.rs       multi-map terrain/city skyline/clouds/base runway/ocean/waypoint rings/hangar platform (ACTIVE_MAP)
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
cargo test --release       # 35 unit tests: flight model / airline economy (all-aircraft purchase with money, SFAL1 → SFAL2 save migration, the three money → tech exchange tiers ￥500→10 / ￥2,500→55 / ￥10,000→250 with an insufficient-funds guard, one-click exchange-all greedy best-tier breakdown / change kept under ￥50 / below-￥50 guard / save round-trip) / landing & take-off simulation (autopilot onto Runway 36, threshold touchdown, early-touchdown protection, steep dive still crashes, normal airline take-off is not re-captured on the runway, re-takeoff after an early touchdown) / +￥5,000 per Dogfight kill and +￥5,000 per Time Attack ring / ￥1,000,000 per kill and per ring on the author tiers / no-lock auto-tracking missiles / any aircraft landing in Air Superiority and taking off again + Blender asset parsing (46 player aircraft + 4 enemy = 50 entries) / procedural-parity tests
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
> - `SkyforgeRT.exe` (26,166,272 bytes): `4143AD871BA3809F43D104739A2CCA7A4D2C931003B4FE084DC92D5858E777D0`
> - `SkyforgeRT.apk` (25,006,583 bytes): `82330A6F5EECEA9DBBC5B4D6BF81D51C20B4C2382357AC980F39351FD623D283`

### Notes & known limitations

- The game **starts muted** (press `M` on Windows to enable synthesized SFX: engine roar, afterburner, lock tone, warnings, cannon and UI sounds); **the Android build has no audio output** and runs silent.
- **The Android build has not been tested on a real device or emulator**: cross-compilation, the APK structure, ELF 16 KB page alignment and v2/v3 signature verification all pass, but touch feel and GPU driver compatibility across vendors (Vulkan / GLES 3.0) are unverified on hardware.
- The Blender-exported meshes match the original procedural geometry vertex-for-vertex (max error < 3e-4), so the visuals are identical to the procedural version; edit the scripts in `tools/blender/` and re-export to change a shape.
- The cockpit view is a simplified nose view (no separate cockpit interior model).
- In Air Superiority, any crash is reported as "aircraft shot down".
- The hangar turntable spins slowly; very heavy aircraft (An-225 / B-2A / Y-20B / Tu-160M) look large when their nose faces the camera — normal perspective; drag the mouse to rotate the view away.
- The three "mode time-of-day" palettes only apply to Dawn Archipelago; Frostfall / Ember / Nocturne / Neon Harbor City each have their own fixed sky and lighting.
- **Airline Ops is restricted to Neon Harbor City**: selecting the mode switches the map to #5 and requires an owned airliner (combat jets cannot fly orders); the first time the mode is selected an owned airliner is picked automatically (C919 by default).
- **All 46 aircraft are bought with money**: a fresh save only owns the J-10C and the C919 for free; reading an older SFAL1 save keeps all 40 original combat aircraft owned (plus the airliners already bought) and rewrites the file as SFAL2, while the four new fighters and the C929 / A380-800 / S-1 still have to be bought.
- **Author-tier ￥1,000,000 rewards** only apply on author-code tier 1 (Author Mode) and tier 2 (Overdrive); on the standard tier kills / rings still pay ￥5,000.
- **Landing on the runway works in every mode and for every aircraft**: in Cruise / Air Superiority / Time Attack any fighter, transport, bomber or airliner that touches down gently on Runway 36 gets a graded landing and a +100 to +500 point bonus and may take off again; a steep dive / excessive bank / stall still crashes.
- In Airline Ops, failing to touch down inside the runway with a valid attitude (steep dive / excessive bank / stall / hitting a tower or the sea, etc.) counts as a lost flight: no money or tech points for the order, and you may retry from the result screen; after a good touchdown the aircraft brakes automatically — no manual braking. The whole runway (ends included) can be used for touchdown, and touching down early before the route is finished is not a crash — you can take off again and continue.
- The save `skyforge_airline.txt` lives next to the log (Windows: beside the exe; Android: the app's internal `files/` folder, alongside `skyforge_rt.log`). Delete that file to reset money, owned aircraft (jets and airliners) and tech-tree progress.
- If something goes wrong, check `skyforge_rt.log` next to the executable (key events and panic messages); on Android the log lives in the app's internal storage at `/data/data/io.github.gw6767.skyforge/files/skyforge_rt.log`.

### Disclaimer

- This is a personal, hobbyist fictional game. Aircraft names, dimensions and performance figures are artistically simplified; all models are stylised approximations modelled by Blender scripts and are not affiliated with any manufacturer, military or organisation, nor do they describe real equipment performance.
- The game performs no networking, contains no in-app purchases and collects no data.
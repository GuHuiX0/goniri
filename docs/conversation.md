# Go Niri-like Windows Tiling WM — Session Notes

## User (2026-12-31T03:29:51Z)

我想问下能不能用 Go 做一个 Niri 这样的平铺式桌面？我在 Windows。然后因为 Windows 部署机的原因，我们只能就是说把源码写好，然后本地构建。同时它有什么 package 我不能保证，但是如果你想用的话可以问我，然后我去手动查一下。

---

## Assistant (2026-12-31T03:29:51Z)

**可以做**，而且针对你“源码本地构建、依赖包不确定”的 Windows 环境，**Go 反而是非常合适的语言**。

下面把可行性、和原生 Niri 的差异/局限、以及需要你在 Windows 机器上确认的事项一次说清楚。

---

### 1. 先说好消息：可以做到「零第三方依赖」纯 Go 构建

在 Windows 上做窗口管理器，核心依赖的是系统自带的 Win32 DLL（`user32.dll`、`dwmapi.dll`、`shcore.dll`、`kernel32.dll`）。

- **不需要 CGO，不需要 MSVC/GCC**，只要部署机装了 Go 编译器，直接 `go build` 就能打出单文件 `.exe`。
- **不需要任何第三方 package 也能写完整版**：Go 标准库里的 `syscall`（`NewLazyDLL`、`NewProc`、`NewCallback`）+ `unsafe` + `encoding/json` 已经覆盖了全部底层能力。
- 如果机器上是纯离线/内网环境，直接 `go.mod` 里 **零外部依赖** 是最稳的方案。

---

### 2. 能做到 Niri 的哪些体验？哪些是 Windows 的硬限制？

Linux 上的 Niri 是一个 **Wayland 合成器（Compositor）**，直接掌控 GPU 渲染；而在 Windows 上，Go 写的程序本质上是跑在 `explorer.exe` 之上的 **平铺窗口管理器（TWM，架构类似 GlazeWM / Komorebi）**，通过 Win32 API 实时编排窗口位置与可见性。

#### 能很好地复刻的核心体验（约 80%–90%）
1. **横向无限滚动条（Scrollable Strip）**：维护每个工作区的列列表 `[]Column` 和虚拟视角偏移 `scrollX`。新开窗口不会把已有窗口挤变形，而是新增一列并滚动视角（支持居中聚焦或最小滚动）。
2. **列宽预设与列内堆叠**：支持列宽循环切换（如 `1/3`、`1/2`、`2/3`、`100%`）、窗口并入/移出当前列（Consume / Expel）、最大化列、浮动层切换。
3. **纵向动态工作区**：按 Niri 逻辑在底部始终保留一个空工作区，切换时隐藏/显示对应工作区窗口。
4. **原生窗口自动接管与对齐**：
   - `SetWinEventHook`（无需 DLL 注入）监听窗口创建、销毁、聚焦、最小化。
   - `WH_KEYBOARD_LL` / `RegisterHotKey` 实现全局快捷键（包括拦截 `Win + ...`）。
   - Per-Monitor DPI 感知 + `DWMWA_EXTENDED_FRAME_BOUNDS` 补偿 Win10/11 约 7px 的隐形阴影边框，做到间隙精确对齐。
5. **相对顺滑的滚动动画**：因为 Niri 滚动时**只平移窗口不改尺寸**（`DeferWindowPos` + `SWP_NOSIZE`），避免了应用重排，在 Windows DWM 上比传统平铺器更流畅。

#### Windows 平台的硬限制与常见坑（提前有心理预期）
1. **最核心的差异——屏幕边缘“半截窗口”裁剪问题**：
   - Niri 可以把滚出屏幕一半的窗口干净地裁掉；Windows 无法无副作用地裁切其他进程的现代窗口（`SetWindowRgn` 会破坏圆角/阴影/Chromium 渲染）。
   - **单显示器**下，把窗口推到屏幕左右外侧基本能工作（超出屏幕边界自然不可见，但少数应用会自己限制不能移出屏幕）。
   - **多显示器并排**时，把窗口推到屏幕 1 右边缘外侧会**溢出到屏幕 2 上**。通用解法是：完全滚出视口的列直接隐藏；多屏场景下让视口按“整列对齐显示”，避免跨屏露出半截。
2. **没有真正的 GPU 缩放 Overview**：不能像 Niri 那样把所有工作区实时缩小成可交互缩略图（后续如果想要类似的“总览视图”，可以用 DWM 的 `DwmRegisterThumbnail` 做一个只读预览浮层来近似实现）。
3. **特权窗口（UIPI 限制）**：普通权限运行的 WM 无法移动管理员权限窗口（如管理员终端、任务管理器）；如果希望也能管理它们，WM 需要以管理员权限运行。
4. **窗口过滤与防丢失保底**：Windows 上有大量隐形 UWP 挂起窗口、弹窗、工具栏、游戏全屏窗口，需要精细的窗口过滤规则；同时因为切工作区/滚出屏幕会隐藏窗口，程序必须带退出恢复钩子 + 一键 `--restore` 命令，防止异常崩溃后窗口找不回来。

---

### 3. 建议你在 Windows 机器上帮我查一下这些信息

如果你打算开始做，可以先手动查一下下面几项，再告诉我你想要的范围：

1. **Go 环境与依赖情况**：
   - `go version` 是多少？
   - 这台机器是完全离线，还是能下载包？如果离线，本地模块缓存（`go env GOMODCACHE`）里有没有 `golang.org/x/sys`？（**没有也没关系**，纯标准库就能写；如果有的话 Win32 封装会更清爽一点。配置文件同样默认用标准库 JSON，不需要额外包。）
2. **系统与使用环境**：
   - **Windows 10 还是 Windows 11**？（Win11 可直接用 DWM API 给当前聚焦窗口上彩色边框；Win10 若要高亮边框需单独画透明浮层）
   - **单显示器还是多显示器**？（决定滚动条边界策略）
   - **能不能以管理员权限运行**？（或无所谓，管理员窗口默认浮动即可）
3. **第一版（MVP）你想先做到什么程度**？
   - 比如先做一个**零依赖可运行的最小版本**：横向滚动列 + 列宽切换 + 列内堆叠 + 纵向工作区 + 快捷键 + 浮动开关 + 崩溃恢复命令；跑顺了再加平滑动画、配置文件热重载、聚焦边框、应用规则等。

你查完环境后直接告诉我，我们就可以定设计并开始写代码。

---

## User (2026-12-31T03:36:14Z)

win32有的，其他你想用的我可以帮你查有没有，另外我记得有挺多rust的类似实现

---

## Assistant (2026-12-31T03:36:39Z)

确实，Windows 上的平铺窗口管理器这几年 **Rust 生态非常活跃**，而且专门往 Niri 方向靠的项目也已经有了。结合你“只能写源码后在部署机本地构建、依赖包受限”的前提，我帮你把 **Rust 现有方案 vs 自写 Go 方案** 以及 **你需要查的包** 梳理一下：

---

### 1. Rust 的类似实现有哪些？（可以直接借鉴思路，甚至评估要不要直接用）

* **Komorebi**（`LGUG2Z/komorebi`，Rust）：目前最成熟的 Windows 平铺 WM 之一，已经原生支持 **`scrolling` 布局**（社区常拿它配出接近 Niri 的横向滚动工作流）。
* **wiri**（`jolionlands/wiri`，Rust）与 **OpenNiri-Windows**（`AdEx-Partners-DE/OpenNiri-Windows`，Rust）：直接照着 Niri 的横向无限列条 + 纵向动态工作区思路写的 Windows 原生 TWM。
* **GlazeWM**（`glzr-io/glazewm`，v3 已用 Rust 重写）：体验很顺滑，但目前主打 i3 风格的切分平铺，滚动布局主要是社区呼声很高的特性。

**在你部署机场景下，Go vs Rust 的现实取舍：**
* **如果选 Rust**：上述成熟项目（哪怕是精简版）通常依赖几十到上百个 crates（`windows`/`windows-sys`、`serde`、`tokio`、`tracing` 等），且 Windows 上编译一般需要装好 **MSVC Build Tools**；如果你本地没法联网拉 crates 或提前 `cargo vendor`，自己从零用 Rust 写也会因为缺 `serde`/CLI 等常用 crate 变得比较繁琐。
* **如果选 Go**：标准库自带 JSON、并发、信号、日志、CLI 参数、IPC（Socket/Pipe），且**不需要 MSVC/GCC**，编译只要一两秒。**我们可以直接吸收 Niri + Komorebi/GlazeWM 的架构与避坑经验，用 Go 写出一个干净、零（或极少）依赖、完全可控的版本。**

---

### 2. 如果用 Go 写，需要你帮我查哪些包？

其实**核心结论是：哪怕除了标准库什么包都没有，也能完整写出来**。你可以帮我确认下面几项（顺便确认你说的 `win32` 具体是哪一个）：

1. **你说的 `win32` 具体是哪个包/环境？**
   * 是 Go 的 `golang.org/x/sys`（里面有 `golang.org/x/sys/windows`），还是类似 `github.com/lxn/win` / `github.com/gonutz/w32` / `github.com/zzl/go-win32api`？
   * （或者你部署机上其实是 Rust 环境里有 `windows`/`winapi` crate？）
2. **可选的 1~2 个辅助包（全都是非必需，没有就用标准库替代）**：
   * **配置文件解析**（仅当你不想写 JSON 配置时）：查一下有没有 `github.com/BurntSushi/toml` 或 `gopkg.in/yaml.v3`。
     * *如果没有*：用标准库 `encoding/json`（甚至加 15 行代码支持 `//` 注释）或手写极简 `key = value` / 类 KDL 子集解析器，零依赖。
   * **其他功能都不需要外部包**：
     * 配置热重载：定时 `os.Stat` 检查修改时间就行（10 行标准库，还避开 Windows 文件锁问题）。
     * 全局快捷键 / 窗口事件钩子 / DWM 边框 / 托盘图标：直接调 `user32.dll` / `dwmapi.dll` / `shell32.dll`，不用引入带 CGO 的第三方库。
3. **顺便确认下基础环境**（决定一些默认策略）：
   * 最终决定用 **Go** 还是 **Rust**？版本是多少（比如 `go version`）？
   * 目标机器是 **Windows 10 还是 Windows 11**？**单屏还是多屏**？

你查完把包名和环境告诉我，如果确定用 Go 动手，我们可以先定好按键习惯、布局交互和项目结构，直接开始写。

---

## User (2026-12-31T03:45:14Z)

1golang.org/x/sys
2.用不了rust你以为我不想么
3. 单屏
先别动手，先plan

---

## Assistant (2026-12-31T03:45:14Z)

收到——**纯 Go + 仅依赖 `golang.org/x/sys` + 单屏 Windows**，这反而是一个非常舒服的约束组合。

尤其是**单屏**是一个巨大优势：Windows 上做 Niri 最大痛点是“半截露出屏幕边缘的列会溢出到隔壁显示器”；单屏场景下，把窗口推到屏幕左右边界外会被自然裁切，**你可以获得接近原生 Niri 的“边缘露出前后列 + 横向丝滑滚动”体验**。

下面是完整的架构与分阶段计划，你看完确认细节后我们再动手。

---

### 一、技术栈与构建约束

* **语言与依赖**：纯 Go（按 Go 1.20+ 语法编写，兼容主流版本），**零 CGO、无需 MSVC/GCC**。
* **外部包**：仅用 **`golang.org/x/sys`**（`golang.org/x/sys/windows`），其他全部用 Go 标准库：
  * 配置文件：标准库 `encoding/json` + ~15 行 `//` 注释剥离（支持 JSONC，带注释可读性好、零依赖）。
  * 热重载：标准库定时检查文件 `ModTime`（避开 Windows 文件锁问题，无需 `fsnotify`）。
  * IPC：标准库 + Windows Named Pipe / 本地回环 TCP，同一可执行文件同时支持守护进程和 CLI 命令（类似 `niri msg`）。
* **可测试性**：把纯逻辑（Niri 布局引擎、滚动相机、工作区状态机、动画插值、配置解析）与 Win32 系统调用彻底解耦——核心逻辑可以跑完整的 `go test` 单元测试，无需依赖真实窗口环境。

---

### 二、核心架构设计

#### 1. 数据模型（严格对齐 Niri 语义）
* **Workspace（纵向动态工作区）**：
  * 始终在底部自动维持一个空工作区；向最后一个空工作区放窗口时自动追加新的空工作区，离开中间变空的工作区时自动回收。
  * 每个工作区维护自己的横向列条 `Columns []*Column`、当前列索引 `ActiveCol`、相机位置 `ScrollX` 与目标位置 `TargetScrollX`。
* **Column（横向列 + 列内纵向堆叠）**：
  * 列内支持单窗口或多窗口垂直堆叠（`Consume` 并入列 / `Expel` 移出为独立列）。
  * 列宽支持预设比例循环（如 `1/3`、`1/2`、`2/3`、`100%`）、步进增减、以及临时最大化切换（恢复时保留原比例）。
* **Floating 层**：支持任意窗口切换浮动，脱离滚动条布局（弹窗/对话框默认浮动）。

#### 2. 单屏视口与滚动策略（核心亮点）
* **世界坐标 -> 屏幕坐标**：
  * 列按顺序排在逻辑横轴上：`col[i].worldX = prev.worldX + prev.width + innerGap`，屏幕坐标 `screenX = workArea.X + outerGap + (worldX - scrollX)`。
  * **视口内及半截露出的列**：直接按真实 `screenX` 放置，单屏边界自然裁切；同时按每个窗口的 `DWMWA_EXTENDED_FRAME_BOUNDS` 补偿 Win10/11 约 7px 的隐形阴影边框，做到间隙精确对齐。
  * **完全滚出屏幕的列（当前工作区）**：停放在屏幕外安全区（距离左右边界至少 `64px`，防止 DWM 阴影探头；坐标钳制在安全范围内防止 16 位坐标溢出）。**好处**：滚回视口时零闪烁、无重绘卡顿、任务栏和 Alt+Tab 点击可自动滚动定位过去。
* **三种 Niri 居中模式（可配置）**：
  * `always`：聚焦列始终居中，左右邻居列在边缘各露出一截。
  * `never`（Niri 默认）：最小滚动，仅当聚焦列不完全在屏幕内时才滚。
  * `on-overflow`：聚焦列和相邻列放不下时自动居中。
* **丝滑滚动优化**：
  * 使用 `BeginDeferWindowPos` / `DeferWindowPos` / `EndDeferWindowPos` 单帧批量原子更新窗口位置（若单批因某个失效/提权窗口失败，自动降级逐窗口 `SetWindowPos` 并剔除异常窗口）。
  * 滚动动画帧只改变坐标、不改变窗口大小，带上 `SWP_NOSIZE` 标志，避免 Electron/Chrome/VSCode 重排卡顿；静止时停止定时器，**空闲 0% CPU**。

#### 3. 并发与 Win32 线程模型（避坑关键）
* **专用 OS 锁线程（`runtime.LockOSThread`）**：
  * 独占运行 Win32 消息循环（`GetMessageW`），承载 `WH_KEYBOARD_LL` 全局键盘钩子、`SetWinEventHook`（`WINEVENT_OUTOFCONTEXT`，无需 DLL 注入）以及隐藏消息窗口。
  * **铁律**：键盘钩子回调只查原子快照热键表，命中则非阻塞发 channel 并立刻返回，绝不在钩子线程里做布局或 `SetWindowPos`（避免触发 Windows 钩子超时导致键盘卡死或钩子被卸载）。
  * 拦截 `Win + <Key>` 时注入一个无害虚拟键，防止松开 `Win` 键后误弹开始菜单。
* **单 Goroutine 核心引擎（Actor 模式）**：
  * 独占所有可变状态，无锁竞争，统一 `select` 处理：热键事件、窗口事件、IPC 命令、动画帧 Tick、配置重载、退出信号。
  * **防重入机制**：区分“自己 `SetWindowPos`/`ShowWindow` 触发的事件”和“用户/应用外部操作触发的事件”，避免误把切工作区隐藏当成窗口关闭。
* **DPI 与窗口过滤**：
  * 启动即设置 `PER_MONITOR_AWARE_V2`。
  * 精准过滤隐形窗口：必须检查 `DWMWA_CLOAKED == 0`（过滤挂起的 UWP 幽灵窗口）、排除 `WS_CHILD` / `WS_EX_TOOLWINDOW` / `WS_EX_NOACTIVATE` / 拥有父窗口的弹窗 / 任务栏与系统壳层 / 独占全屏游戏，同时支持用户自定义 `window_rules`（按进程名/类名/标题正则匹配强制浮动、忽略或指定默认列宽）。
  * 对管理员权限窗口（UIPI 拒绝操作）优雅降级跳过，不报错崩溃。

#### 4. 防丢窗口与崩溃兜底（必须做在 Phase 1）
* 正常退出（快捷键退出 / `Ctrl+C` / 注销关机 `WM_ENDSESSION`）与 `defer recover()` 捕获 panic 时，自动把所有被隐藏或停在屏幕外的窗口恢复到屏幕可视区。
* 维护一份本地轻量状态记录文件，并提供 **`goniri.exe --restore`** 应急恢复命令，万一进程被任务管理器强杀，执行一次即可一键找回所有窗口。

---

### 三、目录规划

```text
goniri/
├── go.mod                      # 仅 require golang.org/x/sys
├── cmd/goniri/main.go          # 入口：守护进程 / --restore / msg <action> / --debug
├── config.example.jsonc        # 带中文/英文注释的默认配置模板
└── internal/
    ├── model/types.go          # Rect, Workspace, Column, ManagedWindow, WidthSpec
    ├── config/
    │   ├── config.go           # JSONC 解析、默认值与校验
    │   └── watcher.go          # ModTime 轮询热重载
    ├── filter/filter.go        # 内置 Win10/11 过滤规则 + 用户 window_rules
    ├── layout/
    │   ├── engine.go           # 纯逻辑 Niri 布局与相机计算
    │   └── engine_test.go      # 完整单元测试（列滚动、堆叠、动态工作区、边界条件）
    ├── anim/spring.go          # 缓动 / 临界阻尼弹簧插值
    ├── win32/                  # 全部基于 golang.org/x/sys/windows
    │   ├── dpi.go              # Per-Monitor DPI v2
    │   ├── user32.go           # 枚举、DeferWindowPos、焦点切换、工作区获取
    │   ├── dwmapi.go           # 隐形边框、Cloak 检测、Win11 原生边框色
    │   ├── process.go          # 进程名获取、UIPI 权限检测
    │   ├── keyboard.go         # WH_KEYBOARD_LL + Win 键防弹开始菜单
    │   ├── winevent.go         # SetWinEventHook（创建/销毁/聚焦/最小化/移动结束/Cloak）
    │   └── tray.go             # (Phase 2) Shell_NotifyIconW 极简托盘
    ├── daemon/
    │   ├── daemon.go           # 核心单线程事件循环 + 防重入 + 优雅退出
    │   ├── applier.go          # 批量应用布局、边框补偿、工作区隐藏/恢复
    │   └── ipc.go              # Named Pipe IPC，供 `goniri msg` 调用
    └── recovery/restore.go     # 窗口状态落盘与 --restore 一键恢复
```

---

### 四、分阶段实施路线

* **Phase 1：可用 MVP（先跑通核心 Niri 循环）**
  * Win32 底层封装（DPI、DWM 边框补偿、过滤、`DeferWindowPos`、`SetWinEventHook`、`WH_KEYBOARD_LL`）
  * 核心布局引擎 + 完整单测：横向滚动条、列宽预设循环、列内堆叠（Consume/Expel）、列/窗口移动、纵向动态工作区、浮动开关、关闭窗口
  * JSONC 配置读取 + 退出恢复 + `--restore` 应急命令
  * *验证方式*：本地 `go test ./...` 全部通过；你在 Windows 上 `go build` 后带 `--debug` 跑起来，实测打开多个窗口（终端/浏览器/编辑器）切换焦点、改列宽、切工作区和强退恢复。

* **Phase 2：手感与实用性打磨**
  * 平滑滚动动画（`SWP_NOSIZE` 纯平移优化）
  * 聚焦窗口高亮边框（Win11 原生 `DWMWA_BORDER_COLOR`）
  * 配置热重载 + `goniri msg` IPC CLI + 自定义 `window_rules`
  * 鼠标协同（点击半露窗口自动滚入聚焦、拖拽结束后按释放位置重排/回弹、可选 `Mod + 滚轮` 横向滚动）
  * 极简系统托盘（显示当前工作区、重载、暂停/恢复平铺、恢复窗口、退出）

* **Phase 3：按需扩展**
  * 垂直工作区切换动画、触摸板/手势支持、基于 `DwmRegisterThumbnail` 的只读 Overview 预览浮层等。

---

### 五、动手前需要你拍板的 4 个小问题

1. **系统与 Go 版本**：你是 **Windows 10 还是 Windows 11**？`go version` 是多少？（Win11 可直接原生给聚焦窗口染色边框；Win10 先跳过或后期做浮层边框）
2. **非当前工作区窗口的隐藏方式（默认值）**：
   * **A（推荐，更像 Niri）**：`SW_HIDE` 隐藏，任务栏和 Alt+Tab 只显示当前工作区窗口（配自动恢复 + `--restore` 保底）。
   * **B（最保守防丢）**：停放到屏幕外，任务栏保留全部窗口，点任务栏图标直接切过去。
   * *(两种都会做成配置项，选一个做默认即可)*
3. **默认主修饰键（Mod）偏好**：
   * 注意 Windows 下 **`Win + L` 被系统内核锁屏占用无法拦截**。
   * 你更习惯默认用 **`Alt`**（`Alt + H/J/K/L`，不和锁屏冲突），还是 **`Win` + 方向键**（或 `Win + Alt + H/J/K/L`）？（配置文件里随时可改）
4. **单屏默认居中策略**：
   * 默认用 **`never`**（Niri 默认，最小滚动，不乱晃）还是 **`always`**（当前列永远居中，左右边缘露出相邻列）？

你确认一下这几点，或者对计划有增删要求，告诉我后我们就按 Phase 1 开始实现。

---

## User (2026-12-31T03:53:21Z)

我需要切换到Windows么，现在linux是不是不太方便你调试

---

## Assistant (2026-12-31T03:53:45Z)

**强烈建议切到 Windows**（如果你那边能直接跑我的话），原因有两个非常现实的点：

1. **你当前这台 Linux 上没有装 `go`**（我刚查了一下 `go: command not found`），在这里写代码相当于纯盲写——连最基本的编译检查和单元测试都跑不了。
2. **窗口管理器 80% 的调试都在 Windows 真机行为上**：
   * 你日常用的软件（浏览器、终端、IDE、UWP/Electron 应用等）各自有哪些怪异的窗口样式、最小尺寸、隐形边框和 `DWMWA_CLOAKED` 状态；
   * `WH_KEYBOARD_LL` 快捷键拦截（含 `Win` 键防弹开始菜单）是否冲突；
   * `SetWinEventHook` 的事件时序与防重入、`SetForegroundWindow` 抢焦点、`DeferWindowPos` 滚出屏幕边缘的实际手感。
   
   这些在 Linux 上完全没法测；切到 Windows 上之后，改完代码 `go build` 只要 1 秒，配个 `--debug` 日志立刻能看到每个窗口的真实事件和坐标，迭代效率会高很多。

---

**不过也看你 Windows 那边的条件：**
* **如果 Windows 机可以直接运行我**：直接切过去开干是最优解，把刚才计划里那 4 个偏好（Win10/11、工作区隐藏方式、Mod 键、默认居中模式）一起带过去就行。
* **如果 Windows 机是隔离部署机、没法直接运行我（只能在 Linux 写好源码拷过去构建）**：那也行——你在这台 Linux 上装个 Go（配好 `GOOS=windows GOARCH=amd64` 交叉编译检查语法 + 跑布局引擎单测；如果不想折腾离线拉 `x/sys`，甚至可以全程只用 Go 标准库 `syscall` 实现零外部依赖），写好后你拷去 Windows 构建并把 `--debug` 日志发我调。

你那边 Windows 是可以直接切过去用的，还是只能拷源码过去的？

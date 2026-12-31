# goniri

基于 Go 的 Windows 单屏 Niri 风格横向滚动平铺窗口管理器（规划中）。

- **语言与构建**：纯 Go，零 CGO，无需 MSVC/GCC
- **外部依赖**：仅 `golang.org/x/sys`（`golang.org/x/sys/windows`），其余全部使用 Go 标准库
- **目标场景**：Windows 10 / 11 单显示器

## 文档

- 完整讨论记录与架构方案：[docs/conversation.md](docs/conversation.md)

## Phase 1 动手前待确认事项

1. **系统与 Go 版本**：Windows 10 还是 Windows 11？`go version` 是多少？
2. **非当前工作区窗口的隐藏方式（默认）**：
   - `hide`（`SW_HIDE`，更像 Niri，配自动恢复 + `--restore` 保底）
   - `offscreen`（停放到屏幕外，任务栏保留全部窗口）
3. **默认主修饰键（Mod）**：`Alt`（推荐，避开 `Win + L` 锁屏冲突）还是 `Win + 方向键` / `Win + Alt + H/J/K/L`？
4. **单屏默认居中策略**：`never`（最小滚动，Niri 默认）还是 `always`（聚焦列始终居中）？

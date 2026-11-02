# CRT 自绘前端 —— 立项计划（v3）

> 状态：**v3 草案，待用户过目**
> 日期：2026-11-02
> 目标仓库：`CRT-terminal`（fork 自 `microsoft/terminal`，`main` = `703ef7f`）
> 修订：v1 → v2（首轮评审）→ v3（二轮复核 + 用户性能政策）

---

## 0. 修订记录

| 版本 | 依据 | 关键变化 |
|---|---|---|
| v1 | 初稿 | 自绘全栈、2 周美术 spike |
| v2 | 首轮评审 | 加 P0 管线证明、改用 `ControlCore::InitializeWithHwnd` |
| v3 | 二轮复核 | P0 路线改为**渲染到纹理**；拆"编通 2 天 + 管线 3 天"；**首轮不设性能门槛** |

### 用户政策（2026-11-02 定）

**首轮以效果优先**：性能只记录、不设门槛。只要视觉成立，性能再差也接受，
后续由愿意接手的人优化。P0/M0/M1 均不以帧率/GPU 时间为通过条件。

---

## 1. 目标

把 Windows Terminal 前端换成自绘，做出 CRT 显示器**正面**观感：

- 厚边框（黑/深灰）、屏幕边缘内凹、玻璃反光、四角圆润
- 屏幕曲面：透视弯曲、暗角、荧光粉遮罩、滚动扫描线、辉光、轻色差
- 侧边栏在屏幕内部，与终端内容同一块曲面
- 交互不降级：标签、键盘、IME、选中复制、设置可用

---

## 2. 范围

### 复用（二轮复核后的准确口径）

| 模块 | 能省掉什么 | 仍需做什么 |
|---|---|---|
| `HwndTerminal` + `InitializeWithHwnd` | Win32 窗口类、TSF（`HwndTerminal.cpp:349-352`）、UIA peer（`:274-276,667-689`）、指针/滚轮/触摸路由（`:283-342`）、ControlInteractivity | **ConPTY**（现在只有 `CallbackBasedConnection`，`:390`）、剪贴板（`:396` 有 TODO）、chrome、DComp 合成与曲面、标签、设置 |
| `TerminalCore` | 缓冲区、VT 解析、选区 | 直接链 |
| `AtlasEngine` | 字形图集、D3D 文本渲染 | 加"外部目标纹理"模式（见 §4） |
| `TerminalSettingsModel` | 设置 schema | 依赖 XAML 枚举，首轮用轻量读取器 |

**注意**：`HwndTerminal` 与 `TermControl.xaml` 同处 `TerminalControlLib.vcxproj:63,114`，
只能做到"运行时不用 XAML"，编译仍要过 XAML 编译。

### 自建

- 窗口与合成：Win32 + DirectComposition + D3D11
- 3D 外壳：曲面网格 + 后处理 shader
- 标签、侧边栏、设置、命令面板、对话框
- 高 DPI、多屏

### 不做

- 不改上游、不提 PR；不做跨平台；不动 `magi-terminal`

---

## 3. 技术选型

| 层 | 选择 |
|---|---|
| 语言 | C++/WinRT |
| 窗口 | Win32 自管 WndProc |
| 合成 | DirectComposition |
| 渲染 | D3D11 + D2D + DirectWrite |
| 输入 | Win32 + TSF |

不选 Rust/wgpu（多一层胶水）、WinUI 3/Avalonia（无 3D、窗口仍矩形）、WPF（3D 老、airspace）。

---

## 4. 架构与关键改造（P0 的核心）

### 4.1 路线：渲染到纹理，不是换 swapchain

`AtlasEngine.r.cpp:362-377` 现有两路：HWND / `DCompositionCreateSurfaceHandle`（只服务 XAML 的
`ISwapChainPanelNative2`）。P0 走**第三种**：engine 不建链，输出到外部纹理。

需要改的点（二轮复核给出）：

| 位置 | 改动 |
|---|---|
| `common.h:325-332` `TargetSettings` | 加"外部目标纹理" |
| `AtlasEngine.r.cpp:329-377` | 有外部纹理时跳过建链 |
| `BackendD3D.cpp:256,2315`、`BackendD2D.cpp:90,1006` | 四处 `swapChain->GetBuffer(0)` 改取外部纹理 |
| `r.cpp:480-538` | 跳过 `Present1` |
| `r.cpp:429` | resize 不走 `ResizeBuffers`，外部纹理自建重建 |
| `r.cpp:437-443` | `SetMatrixTransform` 是 SwapChainPanel 专用，跳过 |

### 4.2 隐藏 coupling（必须处理）

1. swapchain 归 engine 所有（`common.h:521`），`ControlCore.cpp:2029-2057` 只把结果复制成
   `HANDLE`，外壳拿不到 `IDXGISwapChain` —— 渲染到纹理可在源头绕开。
2. engine 自建 `D3D11CreateDevice`（`r.cpp:219`），外壳必须**同 device 或共享纹理**，
   现在无访问器 → 需加访问器或改共享纹理。
3. `ControlCore` 的 `SetPixelShaderPath`（`ControlCore.cpp:452`）会与外壳后处理**叠两层**，
   需先定顺序或关掉其一。

### 4.3 整体

```
CRTFront.exe（Win32 无 XAML）
├─ Shell：DComp visual tree + 外壳 mesh + 后处理 shader
├─ Terminal Host：ControlCore::InitializeWithHwnd + ConPTY + AtlasEngine(外部纹理)
└─ Settings：轻量读取器（首轮）
```

---

## 5. 阶段

### P0｜管线证明（5 天 = 编通 2 天 + 管线 3 天）

**Day 1–2｜编通**
- 补 ATL，编出原版 `CascadiaPackage`，记录基线（画面 + 帧率，仅记录不设门槛）

**Day 3–5｜管线**
- `TargetSettings` 外部纹理 + 跳过建链/Present
- 外壳用同 device（或共享纹理）采样，单 pass 做曲面位移
- 用假连接跑 `HwndTerminal` 那套

**通过条件（只看效果，不看性能）**
- 截图：终端内容出现在曲面网格上，变形正确、可读
- 帧率与 GPU 时间**只记录**
- 不通 → 止损

### M0｜外壳美术（2 周，时间盒）

厚边框正面 CRT：边框、内凹、玻璃反光、圆角、暗角、扫描线、轻色差。
A/B 曲率路线对比，用户选。**到点看效果，不续期，不设性能门槛。**

### M1｜终端接入（4 周）

ConPTY 跑通、回显、光标、滚动、缩放。

### M2｜输入（4–6 周）

键盘、TSF/IME、鼠标选区、复制（复用 HwndTerminal 的 TSF/UIA 先例）。

### M3｜标签与侧边栏（6–8 周）

### M4｜设置与命令（8–10 周）

### M5｜打磨（6–8 周）

**总计粗估**：9–12 个月（不含性能优化）。

---

## 6. 开工前置

1. **fork 编通**：`C:\Users\XuZhunzhi\terminal` 现在一行未编、ATL 未装；
   `TerminalControlLib.vcxproj:52-105` 绑 `TermControl.xaml/.idl`，编它要先过 XAML 编译。
2. **reg-free 激活**：`ConptyConnection` 是 WinRT 类，`TerminalConnection` 是 DLL
   （`TerminalConnection.vcxproj` ConfigurationType=DynamicLibrary）；未打包需免注册清单，
   写法抄 `src/cascadia/ut_app/TerminalApp.Unit.Tests.AppxManifest.xml:51-72`。
3. **device 策略**：同 device 还是共享纹理，P0 前定死。
4. **双 shader 顺序**：`SetPixelShaderPath`（`ControlCore.cpp:452`）与外壳后处理二选一或定序。

---

## 7. 与交接文档的取舍

`docs/wt-fork-crt.md` §4.3 定"侧边栏 = 终端 pane（TUI）+ `wt focus-tab`"。
二轮复核指出：整窗合成后"白送 shader"的优势确实消失，但**推不出必须自绘**——
TUI 方案省掉列表/滚动/焦点/拖拽整套控件，M0–M1 就能用；自绘要到 M3。
**建议改为 TUI + IPC 过渡**（待用户定，见 §8）。

设置模型：`TerminalSettingsModel` 10.9k 行且依赖 XAML 枚举（`AppearanceConfig.cpp:15`、
`EnumMappings.cpp:33-51`），首轮用轻量读取器直读 `settings.json`。

---

## 8. 已定（2026-11-02 用户确认）

| 项 | 决定 |
|---|---|
| device | **共享纹理**：engine 保留自己的 device，导出 DXGI shared handle |
| 侧边栏 | **TUI + IPC 过渡**；但**最终形态必须是 CRT 界面内的侧边栏**（用户原话） |
| 曲率 | M0 出 A/B 对比后由用户选 |
| 打包 | P0 用**未打包 + reg-free 激活**；发布再上 MSIX |
| shader 顺序 | **关掉 pane 级 `SetPixelShaderPath`**，统一由外壳后处理 |

> 侧边栏的终态要求：标签列表与终端内容在同一块曲面屏幕内，视觉连续；
> TUI 只是过渡，不能当作最终交付。

---

## 9. 风险

| 风险 | 级别 | 缓解 |
|---|---|---|
| 外部纹理路径打不通（engine 自建 device 的耦合） | **阻断** | P0 Day 3–5 验证，不通止损 |
| 曲面导致文本发虚 | **阻断** | A/B 路线，用户选 |
| 双 shader 叠两层 | 高 | §8 第 5 条先定 |
| 无 GPU 环境（RDP/VM） | 高 | 平面模式回退 |
| 功耗/PSR（全屏扫描线废掉 dirty-rect） | 中 | 首轮不优化，记录已知问题 |
| device removed/休眠 | 中 | 设备丢失重建路径 |
| 异 DPI 多屏、HDR、ClearType | 中 | 实测；HDR 暂不支持（B8G8R8A8_UNORM） |
| 自绘 chrome 丢 Snap/阴影/UIA | 中 | DWM 属性 + 自建 UIA provider |
| 上游漂移 | 中 | pin `703ef7f`，季度 rebase |
| 工期膨胀 | 高 | 阶段时间盒，到点看效果 |
| 许可/合规 | 低 | MIT + 非公开本地实验 |

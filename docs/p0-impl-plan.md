# P0 实施计划（Day 3–5）：整窗合成管线证明（v2，评审后修订）

> 状态：**v2 草案**
> 日期：2026-11-02
> 前置：Day 1–2 已完成（ATL、原版 `CascadiaPackage` 编通、loose 注册可运行）
> 分支：`crt-frontend`（从 `main`@`703ef7f` 切出，`main` 永不改动）

---

## 0. 评审后的关键修正（v1 → v2）

1. **API 名错了**：`IDCompositionDevice::CreateSurface` 是"新建纹理"（`dcomp.h:277-283`），
   handle 版是 **`CreateSurfaceFromHandle(HANDLE, IUnknown**)`**（`dcomp.h:296-299`），返回 `IUnknown` 直接 `SetContent`。
2. **DComp 没有 displacement map**：`dcomp.h:1647-1693` 的效果清单里没有，
   2D 变换只有仿射。→ **桶形畸变不能靠 DComp 内建效果**。
   现成替代：`experimental.pixelShaderPath` → `AtlasEngine::SetPixelShaderPath`（`api.cpp:396`）→
   全屏 post-process（`BackendD3D.cpp:2324` 起），自带 `custom_shader_ps.hlsl` 已含扫描线/模糊，
   feature 恒开。**曲面 = 一个 HLSL + 0 行 C++**。
3. **无 HWND 有暗雷**：`AtlasEngine.r.cpp:435-443` 在无 hwnd 时套 96/dpi 矩阵（为 SwapChainPanel 补偿）。
   ~~必须传 compositionScale = 1.0~~ → **实测相反**：要传 `Initialize(dipW, dipH, dpi/96)`，
   让 engine 渲染物理像素并由该矩阵缩回 DIP；传 1.0 + 物理像素会被裁掉右侧 1/3（见 §6 D2 发现 2）。
4. **前置顺序硬约束**：`SwapChainChanged`（`ControlCore.h:300`）必须**先订阅再 `Initialize`**
   （`ControlCore.cpp:436-449`）；dispatcher 要用 `CalloutBasedDispatcherQueue`（`HwndTerminal.cpp:770`）。
5. **Host 代码量**：settings / connection / dispatcher 都是 `HwndTerminal.cpp` 的文件内 struct
   （`:83/:132/:770`），无导出 → 直接抄约 300 行；或给 HwndTerminal 加 2 处小改动
   （导出 `SwapChainHandle` 访问器 + 跳过 `SetHwnd` 入口）。
6. **TerminalControlLib 是 StaticLibrary**（`TerminalControlLib.vcxproj:9`），CRTFront 可直接静态链接，
   不需要 XAML。

---

## 1. 要证明的事

1. **纹理接管**：`ControlCore::SwapChainHandle()` 的 composition surface 能被外壳
   `CreateSurfaceFromHandle` 接进自己的 visual tree（这是自绘前端的命门）。
2. **曲面上限**：用 HLSL post-process 做出桶形畸变 + 扫描线 + 暗角，截图确认。

两条互不阻塞：1 是架构问题，2 是美术问题。

---

## 2. 三条工作线

### W1｜纹理接管（0.5–1 天）

- 外壳：`IDCompositionDevice::CreateSurfaceFromHandle(handle, &surface)` → `visual->SetContent(surface)`
- 监听 `SwapChainChanged`：**每次事件丢弃旧 surface、重建、Commit**；handle 归 `ControlCore` 所有，
  外壳**不要 CloseHandle**（`ControlCore.cpp:2041` 自己 Duplicate 了）
- 初始化顺序（照 `HwndTerminal.cpp:368-397`）：
  settings（`:132`）→ `CallbackBasedConnection`（`:83`）→ `ControlInteractivity(settings, nullptr, conn, dispatcher)`
  → `Core()` → **先订阅 `SwapChainChanged`** → `Initialize(w, h, 1.0)`（不调 `SetHwnd`）→ `ApplyAppearance` → `EnablePainting`

### W2｜曲面（同一时间窗，0.5 天）

- 用 `experimental.pixelShaderPath` 挂 `cool-retro-frame-lite.hlsl`（从 `magi-terminal/shaders/` 拷改）
- 直接在现有 `WindowsTerminalDev` 里截图验证，**零 C++**
- 结论：曲面只作用于终端矩形；整窗曲面要等 W1 的接管完成后由外壳统一做

### W3｜外壳框体（1 天）

- DComp visual tree：外壳边框（厚、内凹、玻璃反光）画在终端 surface 之外
- 与 W2 的曲面在边缘对齐

---

## 3. 进度分配（3 天）

| 天 | 内容 | 产出 |
|---|---|---|
| D1 | 骨架窗口（进行中）+ W1 接管证明 | 终端文字出现在自绘窗口里 |
| D1 下 | W2：pixelShaderPath 曲面截图 | "曲的 CRT"截图 |
| D2 | W3：外壳框体、与曲面边缘对齐 | 完整观感截图 |
| D3 | 缓冲 / 共享 handle 生命周期压力测试 | 结论 |

---

## 4. 验证方式（不依赖 computer use）

- Win32 `PrintWindow`/`BitBlt` 抓窗口 → PNG
- 判据：终端文字可见、可读、位于外壳内；W2 截图能看到曲面/扫描线
- 性能只记录，**不作门槛**

---

## 5. 回退与安全

- 全部在 `crt-frontend` 分支；`main` 不动
- W2 零 C++，失败无成本
- W1 失败 = 自绘路线退回到"WT + shader"（即现状）
- 不碰 `magi-terminal` 仓库

---

## 6. 结果记录

| 项 | 结果 | 证据 |
|---|---|---|
| D1 骨架窗口 | ✅ 2026-11-02 21:00，`CRTFront.exe` 编译运行、厚边框雏形 | `images/d1-window.png` |
| W2 曲面（零 C++） | ✅ 2026-11-02 21:20，`cool-retro-frame-lite.hlsl` 原样可用：曲率/扫描线/琥珀/暗角/圆角内框全生效 | `images/w2-curve.png` |
| W2 限制 | 曲率只作用于终端 pane，标签栏/标题栏仍是 XAML → **整窗 CRT 必须自绘外壳** | 同上截图 |
| W2 设置还原 | ✅ settings.json 字节级还原（哈希一致） | `.p0/w2-settings.original.json` |
| D2 纹理接管 | ✅ 2026-11-02 21:34，`CRTFront.exe` 窗口内出现真实 AtlasEngine 终端文字，纹理来自 `ControlCore::SwapChainHandle()` → `SetContent` | `images/d2-terminal.png` |
| D8 自绘标题栏 | ✅ 2026-11-03 01:17，`WS_POPUP` 无系统标题栏，标题+三键并入机壳，拖拽/最大化/缩放自管 | `.p0/d8-titlebar.png` |
| D9–D12 机壳打磨 | ✅ 2026-11-03 02:0x，硬朗小圆角（5 DIP）、低频斑驳代替噪点、内外切角、底部亮边、下巴散热孔、电源键+LED | `images/d12-cabinet.png` |

### D2 的三个关键发现（后续必须遵守）

1. **`CreateSurfaceFromHandle` 的返回值不能 QI**：本机 OS build 上，返回的 `IUnknown` 对
   `IDCompositionSurface` 返回 `E_NOINTERFACE`，但**直接喂 `SetContent` 是 S_OK 且内容正常**。
   代码里不要做 QI。
2. **DPI 必须按 DIP 传**：`Initialize(dipW, dipH, dpi/96)`（本机 150% → 920×580 DIP、`1.5`），
   AtlasEngine 自己渲染成 1380×870 px 并 `SetMatrixTransform(96/144)`，DComp 精确落位。
   **不要传物理像素 + compositionScale=1.0**（v2 计划里的建议是错的，会裁掉右侧 1/3）。
3. **DispatcherQueue**：WinRT 投影没有 `CreateOnCurrentThread`，用 C API
   `CreateDispatcherQueueController({THREAD_CURRENT, COM_STA})` + `CoreMessaging.lib`。

---

## 7. 风险

| 风险 | 缓解 |
|---|---|
| `compositionScale` 不当导致纹理缩放 | Initialize 传 1.0（`r.cpp:435-443`） |
| swapchain 重建时 surface 悬挂 | 监听 `SwapChainChanged`，重建 surface；不 CloseHandle |
| 无 HWND 初始化依赖 dispatcher | 照 `HwndTerminal.cpp:770-860` 的 `CalloutBasedDispatcherQueue` |
| 3 天不够 | 到点汇报，用户决定 |

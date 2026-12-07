# 更新日志 / Changelog

> 本文件自 `0.9.0-Alpha` 起建立，更早版本没有逐条留档。

## 0.10.0-Alpha

这一版没有新功能，全部是占用优化。引擎跑在系统界面进程里，改的都是它一直在白付的成本。

### 占用优化 / Performance

- **相机改为按需加载**。以前每次系统界面起来都会初始化相机：拉起相机服务、枚举全部前摄、逐个读 `CameraCharacteristics`（每次都是 binder 往返）。而相机只在人脸模式与标定下才有意义，半自动和跟随系统一行帧都不采。
  现在先判档位，用不到就整段跳过，日志写「相机暂不初始化」。模式从半自动切到人脸时另行补调，切回去不拆相机。
- **ML Kit 环境改为按需准备**。以前启动时无条件预载 8.6 MB native 库并初始化 `MlKitContext`。现在先读全局档位与逐应用点名，只要没有任何一档是人脸模式就整段跳过，日志写「跳过 ML Kit 环境准备」。
  判断必须在配置通道装好之后才能做（模式本身要先读得到），所以调用点从启动流程前段挪到了配置就位之后。
- **传感器回调迁出主线程**。`registerListener` 不传 Handler 时回调跑在调用方的 Looper 上，而本模块是在系统界面主线程调用的 —— 三路传感器（方向、陀螺、重力）的回调全部落在主线程，持续打断状态栏绘制、通知与手势处理。
  现在自建 `HandlerThread`，与分屏的折叠钩子同一套路。线程起不来时退回原行为，不让触发层整个不可用。
- **每次转动的日志开销**。以前每次转一下手机都要做三件事：新建一个 `SimpleDateFormat`、整份复制 61 个字段的界面状态、再建一个 List 取前 16 条。
  现在拆成两条路：高频事件只写 logcat；只有里程碑（启动、模式切换、旋转生效、出错）才更新界面列表。时间格式化改为按线程复用的 `ThreadLocal`。
- **省掉一次重复的系统读取**。接管自动旋转那段代码里，同一个自动旋转偏好在两处各读一次，两次都是 binder IPC。现在只读一次。

### 修复 / Fixed

- **转屏会打断其它手指正在做的操作**。转屏要写系统方向，会触发全局显示重配，所有窗口收到 `onConfigurationChanged`，进行中的触摸流被系统 CANCEL —— 如果另一根手指正在别处滑动、拖拽或玩游戏，那一串操作会被硬生生掐断。
  现在抬起时若仍有第二指在屏，直接放弃本次旋转，按钮保留，松手后再点即可。代价是双指时点这个按钮不生效，但这个按钮本来就是单指操作。
- **转屏写入原本跑在 `ACTION_UP` 的事件栈里**。写方向之前有两次系统设置读、一次写，全是 binder IPC，连本次 UP 事件都还没派发完就开始了。现在延后到本次输入事件收尾之后再执行。

### 其他 / Internal

- 新增正式签名配置：凭据从项目外的 `~/.gradle/gradle.properties` 读取，keystore 与密码不入库。没有凭据时自动退回 debug 签名并打警告，保证 clone 后仍可构建。

---

## 0.9.0-Alpha

### 新增 / Added

- **显示增强（Display boost）** —— 新增功能，入口在「功能」主页、紧跟在「分屏」之后。
  - 全局显示密度可调，范围 **370–440 dpi**，步进 5；数值越大，画面越小。
  - **内外屏同时生效**：逐块屏下发，不会再出现一块变了一块没变。
  - **确认制**：拖动滑条只改草稿，点「应用」才写入系统，点之前不生效、不需要重启。
  - 提供「恢复默认」，回到系统原值 440。
  - 下限 370 是硬限制——低于约 365 外屏会被系统误判成内屏。

### 修复 / Fixed

- **打开「显示增强」后整机卡死**（用户 10-18 报障）。
  根因：执行 root 命令时同步等待退出、却不读它的输出；命令输出超过约 64KB 就会把子进程堵死，主线程跟着一起卡住。改为边执行边读。
- **「轻折加分屏」折了彻底没反应**。
  根因：投递被系统拒绝（Looper 已退出）时返回失败，但执行闸没有释放，之后**每一次**折叠都被当成"上一次还没完成"丢掉，日志里只有一句看不出异常的话。现在接住返回值，失败当场释放闸。
- **分屏高温保护实际上从未真正生效**。
  根因：两条高温回调里，无参那条用反射读温度时读错了对象，恒取到 null 后一律放行——注释里写的「两条都要拦」只做到了一条。已修。
- **自动旋转的「接管 / 交还」在换屏瞬间记到了另一块屏上**。
  根因：换屏回调里读到的是旧屏形态，而记账是逐屏各存一份。现在按回调传进来的准确形态记账，并直接读该屏自己的自动旋转偏好；读不到时不再当成「锁定」，而是不写。
- **用户没动过温度设置时，模块不再改写系统行为**。没改过配置就一个字节都不动。
- **清理分屏「加一格」里的死代码**：一段准入条件恒为假，永远不会执行。
- **诊断报告漏收 3 个日志标签**（`HyperPlusSplitGeom` / `HyperPlusActiveDisplay` / `HyperPlusLiquidGlassBar`），导致复现之后导出的报告里看不到这些记录。

### 其他 / Internal

- 分屏触发器的关键节点（档位、hook 是否挂上、阈值取值）同时写入启动摘要——logcat 只保留约 10 分钟，而报障时最先消失的恰好是这几条。
- 新增诊断标签核对脚本 `tools/check_diag_tags.py`：扫源码核对「新增 TAG 必须同步进诊断白名单」，本地跑，不进构建。

---

## English

### Performance

- **Camera loads on demand.** Previously every SystemUI start initialised the camera: started the camera service, enumerated every front camera and read each `CameraCharacteristics` over binder. The camera only matters in Face mode and during calibration — Semi-auto and Follow-system never capture a single frame.
  Now the mode is checked first and the whole block is skipped when unused; the log says "camera not initialised". Switching from Semi-auto to Face triggers it separately, and switching back does not tear it down.
- **ML Kit is prepared on demand.** The 8.6 MB native library and `MlKitContext` used to be initialised unconditionally at startup. Now the global mode and per-app overrides are read first, and if no mode is Face the whole block is skipped; the log says "skipping ML Kit setup".
  The check has to happen after the config channel is up (the mode itself must be readable), so the call site moved from early startup to after the config is in place.
- **Sensor callbacks moved off the main thread.** Without a Handler, `registerListener` delivers callbacks on the caller's Looper — and this module registers from the SystemUI main thread, so all three sensors (orientation, gyro, gravity) were interrupting status bar drawing, notifications and gesture handling.
  Now they run on a dedicated `HandlerThread`, the same approach the split-screen fold hook already used. If the thread cannot start, the old behaviour is kept rather than disabling the trigger layer.
- **Per-rotation logging cost.** Every rotation used to allocate a `SimpleDateFormat`, copy the entire 61-field UI state and build a new list truncated to 16 entries.
  Now high-frequency events only go to logcat; only milestones (startup, mode change, rotation applied, errors) update the UI list. Timestamp formatting is a per-thread `ThreadLocal`.
- **One redundant system read removed.** The auto-rotate preference was read twice in the takeover path, each read a binder round trip. Now read once.

### Fixed

- **A rotation could cancel another finger's gesture.** Writing the system orientation triggers a global display reconfiguration, every window gets `onConfigurationChanged`, and in-progress touch streams are CANCELled — if a second finger was sliding, dragging or playing, that sequence was cut off mid-action.
  Now, if another finger is still down on lift, the rotation is skipped; the button stays and can be tapped again after release. The trade-off is that tapping it with two fingers does nothing, which is acceptable for a single-finger control.
- **The rotation write ran inside the `ACTION_UP` event stack.** Two settings reads and one write — all binder IPC — happened before the UP event had even finished dispatching. It is now deferred until the current input event has completed.

### Internal

- **Release signing config added**: credentials are read from `~/.gradle/gradle.properties`, outside the repository; the keystore and passwords are never committed. Without credentials the build falls back to debug signing with a warning, so a fresh clone still builds.

---

## 0.9.0-Alpha — English

### Added

- **Display boost** — new feature, entry on the main Functions page right after Split screen.
  - Global display density, **370–440 dpi** in steps of 5. Larger dpi means smaller content.
  - Applies to **both screens** by targeting each display individually.
  - **Confirm-based**: dragging the slider only edits a draft; nothing is written until you tap Apply. No reboot needed.
  - Includes "Reset to default" (440).
  - The 370 floor is a hard limit — below roughly 365 the outer screen is misdetected as the inner one.

### Fixed

- **Freeze after opening Display boost** (reported 2026-10-18).
  Cause: root commands were awaited without draining their output; anything over ~64KB deadlocked the child process and the main thread with it. Now read while running.
- **Light-fold split screen did nothing at all after one failure**.
  Cause: when the handler rejected the posted task, the in-flight gate was never released, so every later fold was dropped as "previous one still running". Now the return value is checked and the gate is released on failure.
- **The split-screen high-temperature guard never actually worked**.
  Cause: one of the two callbacks resolved the observer through the wrong receiver, always got null, and fell through to "allow". Both paths are now guarded as documented.
- **Auto-rotate takeover / hand-back was recorded against the wrong screen** right after a screen switch.
  Cause: the switch callback exposed the previous screen's form while bookkeeping is per-screen. Now it uses the accurate form passed in and reads that screen's own auto-rotate preference; "cannot read" no longer means "locked".
- **No system behaviour is modified when the user has not touched the temperature settings.**
- **Removed dead code** in the split "add one pane" path — an entry condition that was always false.
- **Three diagnostic tags were missing from the report** (`HyperPlusSplitGeom` / `HyperPlusActiveDisplay` / `HyperPlusLiquidGlassBar`).

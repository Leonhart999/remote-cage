# remote-cage

> 珍藏档案：**`remote-control-win-debug-v2.exe`** —— 把「游戏转向模式（相对位移）」做成物理级**鼠标牢笼**的传奇 Debug 版本。

[English Documentation (README.md)](README.md)

---

## 事故现场回顾

2026 年 12 月 5 日凌晨（日志时间 `2026-12-04T19:34Z` / 北京时间 `2026-12-05 03:34–03:46`），在测试 `remote-control-win-debug-v2.exe` 的 **「锁定游戏鼠标（自动生效中）」** 模式时，控制端的本地鼠标被直接隐藏并锁死在远程窗口内部：

- 开启游戏鼠标锁定（`relative mouse lock on`）后，客户端会进入 `relative mouse active (lock=true, host_hidden=false)`，调用 Win32 `ClipCursor` + `ShowCursor` 隐藏并限域本地指针，同时接管原始鼠标输入（Raw Input）。
- 在窗口失焦与重新激活时，系统一旦切回该窗口就会瞬间重新上锁（日志中甚至出现 `killfocus` 后 **4 毫秒** 内立刻重新激活锁定的情况：`[480.312] killfocus` → `[480.316] relative mouse active`），导致无法用鼠标点击顶部控制栏的断开或关闭按钮；如果不记得冷门快捷键 **`Ctrl+Alt+Shift+M`**，人就会被硬控在别人的电脑屏幕里出不来。
- 更离谱的连锁反应：**如果两台电脑互相远程控制，并且两边都开启这个游戏转向锁定模式**，双端的本地光标会被同时隐藏并锁死在彼此的窗口内，直接形成“双向死锁”，谁也点不到断开按钮。
- 在保留的这次事故日志中，控制端被一直关在里面直到 `759.144 秒`，最终靠**被控端手动点击「断开」**（`code 9: 对方点了断开`）才得以脱身。

---

## 归档构建信息

| 文件名 | 大小 | SHA-256 | 内嵌版本标识 |
| --- | --- | --- | --- |
| `remote-control-win-debug-v2.exe` | 76,473,344 字节 (~73 MiB) | `d91b858ed6da371bdc9792e5c5cb34397154be91b58418690c143ebd03cc934e` | `1.0.6`（Debug 构建，含 `apps\remote-control\src\window.rs` 等源码调试路径） |

> **提示**：本仓库仅作为历史 Bug 标本与事故复盘归档。若出于研究目的运行该程序并触发了游戏鼠标锁定，请使用 **`Ctrl+Alt+Shift+M`** 解除锁定，或通过 `Ctrl+Alt+Del` / 任务管理器强行脱困。

---

## 日志复盘

`logs/` 目录中保留了两份已脱敏的真实会话日志（隐藏了设备 ID、证书参数与私有中继域名）：

### 1. 被锁 12 分半的现场日志（`logs/session-lock-incident.log`）

- **0 – 59 秒**：正常连接（`1920x1080`，主机 `Intel QSV HEVC` 编码，控制端 `RTX 4090 Laptop GPU` 解码）。
- **`[59.379]`**：开启游戏鼠标锁定，牢笼闭合：
  ```text
  [  59.379] relative mouse lock on
  [  59.380] relative mouse active (lock=true, host_hidden=false)
  ```
- **59 秒 – 759 秒**：期间多次尝试切出窗口（触发 `deactivate` / `killfocus`），但只要焦点一回到窗口，立刻重新上锁；`[480.301]` 至 `[480.316]` 甚至出现失焦 4 ms 后秒回锁定的记录：
  ```text
  [ 480.301] relative mouse active (lock=true, host_hidden=false)
  [ 480.312] relative mouse inactive (killfocus)
  [ 480.316] relative mouse active (lock=true, host_hidden=false)
  ```
- **`[759.144]`**：被控端点击断开，会话关闭，鼠标终于获释：
  ```text
  [ 759.144] connection closed: closed by peer: disconnected on the host (code 9) (对方点了断开); last picture 0.02 s before
  @status closed	对方点了断开
  [ 761.160] relative mouse inactive (deactivate)
  ```

### 2. 早期 `host_hidden=true` 与 `PoisonError` 崩溃日志（`logs/session-host-hidden-panic.log`）

更早一次会话（`2026-12-04T18:24Z`）记录了当被控端隐藏光标时触发相对鼠标模式（`lock=false, host_hidden=true`），以及随后因标准输出管道关闭（`os error 232`）引发 `tracing-subscriber` 连续 panic、锁中毒（`PoisonError`），最终在 `window.rs:263` 与 `window.rs:995` 触发不可展开 panic 崩溃的过程：

```text
[  90.896] cursor hidden
[  90.896] relative mouse active (lock=false, host_hidden=true)
[  90.917] relative mouse inactive
...
thread 'render' panicked at apps\remote-control\src\window.rs:263:32:
called `Result::unwrap()` on an `Err` value: PoisonError { .. }
thread 'main' panicked at apps\remote-control\src\window.rs:995:32:
called `Result::unwrap()` on an `Err` value: PoisonError { .. }
thread caused non-unwinding panic. aborting.
```

---

## 二进制逆向字符串线索

从 `remote-control-win-debug-v2.exe` 中提取的相关 UI 文案与 Win32 API：

- **界面按钮与提示文案**：
  - `游戏鼠标（相对位移）` / `Game mouse (relative)`
  - `锁定游戏鼠标（自动生效中）` / `Lock game mouse (auto-active)`
  - `关闭游戏鼠标（已锁定）Ctrl+Alt+Shift+M` / `Disable game mouse (locked)Ctrl+Alt+Shift+M`
  - `键鼠已释放，点画面继续` / `Input released — click screen to resume`
- **相关 Win32 API**：`ClipCursor`、`GetClipCursor`、`ShowCursor`、`SetCursorPos`、`GetCursorInfo`、`CallNextHookEx`。

---

## 仓库内容

- `remote-control-win-debug-v2.exe` — 涉事 Debug 版 Windows 可执行文件（同时上传至 GitHub Release 方便直接下载）
- `logs/session-lock-incident.log` — 鼠标锁定事故的完整脱敏会话日志
- `logs/session-host-hidden-panic.log` — 早期 `host_hidden=true` 及 `PoisonError` 崩溃的脱敏会话日志
- `README.md` / `README.zh-CN.md` — 中英文事故记录与技术分析

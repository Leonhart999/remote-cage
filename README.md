# remote-cage

> A preserved build & post-mortem archive of the infamous **`remote-control-win-debug-v2.exe`** — the Windows remote desktop debug build that turned "Game Mouse (Relative)" into a literal **cursor cage**.

[中文说明 (README.zh-CN.md)](README.zh-CN.md)

---

## What Happened

On December 5, 2026 (session logs timestamped around `2026-12-04T19:34Z` / `2026-12-05 03:34–03:46 UTC+8`), testing the **"Lock game mouse (auto-active)"** (`锁定游戏鼠标（自动生效中）` / `relative mouse lock on`) mode in `remote-control-win-debug-v2.exe` trapped the controller's local mouse inside the remote viewer window for half an hour:

- Once **Game Mouse (Relative)** is locked (`relative mouse active (lock=true, host_hidden=false)`), the viewer hides/confines the local cursor (`ClipCursor` + `ShowCursor`) and intercepts raw mouse input (`WM_INPUT`).
- Because of the focus / activation loop and control-bar/overlay interaction, attempting to click out or recover without hitting the exact escape chord (`Ctrl+Alt+Shift+M`) leaves the local cursor trapped inside the remote desktop viewport—even `killfocus` / `deactivate` transitions immediately re-arm `relative mouse active (lock=true, host_hidden=false)` within milliseconds (`[480.312] relative mouse inactive (killfocus)` -> `[480.316] relative mouse active (lock=true, host_hidden=false)`).
- Even worse: **if two peers remotely control each other simultaneously and both turn on Game Mouse Lock**, both ends capture and hide each other's cursors in a mutual deadlock—neither side can move a cursor to click Disconnect.
- In the recorded incident (`logs/session-lock-incident.log`), the session stayed locked until the remote host finally clicked **Disconnect** at `759.144 s` (`connection closed: closed by peer: disconnected on the host (code 9)`).

---

## Preserved Binary

| File | Size | SHA-256 | Base Version String |
| --- | --- | --- | --- |
| `remote-control-win-debug-v2.exe` | 76,473,344 bytes (~73 MiB) | `d91b858ed6da371bdc9792e5c5cb34397154be91b58418690c143ebd03cc934e` | `1.0.6` (debug build, compiled from `apps\remote-control\src\window.rs` & `view.rs`) |

> **Warning**: This binary is archived strictly as a historical curiosity / bug specimen. If you run it and enable **Lock game mouse**, remember the escape shortcut (`Ctrl+Alt+Shift+M`) or keep Task Manager / another input device ready.

---

## Log Analysis

Two sanitized session logs from the incident are preserved under `logs/`:

### 1. The 12-minute Cursor Cage (`logs/session-lock-incident.log`)

- **0–59 s**: Normal connection over relay (`1920x1080`, `Intel QSV HEVC`, decoding on `RTX 4090 Laptop GPU`).
- **`[59.379]`**: User toggles **Lock game mouse**:
  ```text
  [  59.379] relative mouse lock on
  [  59.380] relative mouse active (lock=true, host_hidden=false)
  ```
- **59 s – 759 s**: Cursor stays trapped (`lock=true`). Notice how window deactivation/focus loss only momentarily pauses capture, and immediately re-locks as soon as the window receives focus again—including a 4 ms instant re-trap on `killfocus`:
  ```text
  [ 480.301] relative mouse active (lock=true, host_hidden=false)
  [ 480.312] relative mouse inactive (killfocus)
  [ 480.316] relative mouse active (lock=true, host_hidden=false)
  ```
- **`[759.144]`**: Escaped only because the remote side closed the session:
  ```text
  [ 759.144] connection closed: closed by peer: disconnected on the host (code 9) (对方点了断开); last picture 0.02 s before
  @status closed	对方点了断开
  [ 761.160] relative mouse inactive (deactivate)
  ```

### 2. Earlier Auto-Hidden Cursor & `PoisonError` Crash (`logs/session-host-hidden-panic.log`)

An earlier session (`2026-12-04T18:24Z`) also captured the non-locked (`lock=false, host_hidden=true`) game mouse probe followed by a stdout broken-pipe (`os error 232`) cascade that poisoned a mutex and aborted the process:

```text
[  90.896] cursor hidden
[  90.896] relative mouse active (lock=false, host_hidden=true)
[  90.917] relative mouse inactive
...
[ 113.176] cursor hidden
[ 113.176] relative mouse active (lock=false, host_hidden=true)
[ 118.144] relative mouse inactive
...
thread 'render' panicked at apps\remote-control\src\window.rs:263:32:
called `Result::unwrap()` on an `Err` value: PoisonError { .. }
thread 'main' panicked at apps\remote-control\src\window.rs:995:32:
called `Result::unwrap()` on an `Err` value: PoisonError { .. }
thread caused non-unwinding panic. aborting.
```

---

## Strings & Controls Found in the Binary

Inspecting `remote-control-win-debug-v2.exe` reveals the UI strings and Win32 APIs involved in the cursor cage:

- **Menu / Toggle labels**:
  - `Game mouse (relative)` / `游戏鼠标（相对位移）`
  - `Lock game mouse (auto-active)` / `锁定游戏鼠标（自动生效中）`
  - `Disable game mouse (locked)` / `关闭游戏鼠标（已锁定）` — shortcut **`Ctrl+Alt+Shift+M`**
  - `Input released — click screen to resume` / `键鼠已释放，点画面继续`
- **Win32 APIs imported**: `ClipCursor`, `GetClipCursor`, `ShowCursor`, `SetCursorPos`, `GetCursorInfo`, `CallNextHookEx`.
- **Viewer diagnostics**: `relative mouse active (lock=..., host_hidden=...)`, `relative mouse inactive (deactivate)`, `relative mouse inactive (killfocus)`.

---

## Repository Contents

- `remote-control-win-debug-v2.exe` — Original debug Windows executable (also attached to GitHub Release)
- `logs/session-lock-incident.log` — Sanitized session log of the `lock=true` cursor trap
- `logs/session-host-hidden-panic.log` — Sanitized session log of the `host_hidden=true` + `PoisonError` crash
- `README.md` / `README.zh-CN.md` — Incident write-up and technical notes

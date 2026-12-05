---
id: memos/6R5P7ugZhcQDavqpqAtC9k
created: 2026-12-05T06:54:34Z
updated: 2026-12-05T06:54:34Z
---

# macOS 防休眠工具 `caffeinate` 与 KeepingYouAwake 原理笔记

## 1. `caffeinate` 是什么？

`caffeinate` 是 macOS 内置的命令行工具（路径为 `/usr/bin/caffeinate`），用于**临时阻止 Mac 进入睡眠状态**，无需安装任何第三方软件。适合在下载大文件、运行编译任务、执行备份或跑长时间后台脚本时防止中断。

---

## 2. 常用命令与参数

### 常见参数控制

| 参数 | 作用说明 |
| :-- | :-- |
| **`-d`** | 防止**显示器**进入休眠（保持屏幕常亮） |
| **`-i`** | 防止**系统**进入空闲休眠（默认行为，允许熄屏但后台任务继续运行） |
| **`-m`** | 防止**磁盘**进入休眠 |
| **`-s`** | 仅在连接**交流电源**时防止系统休眠 |
| **`-u`** | 模拟用户活动，立即唤醒屏幕并防止空闲休眠（常与 `-t` 配合） |
| **`-t <秒>`** | 指定保持唤醒的时长，到期后自动退出并恢复默认电源策略 |
| **`-w <PID>`** | 绑定指定进程 ID，当该进程退出时，`caffeinate` 自动终止 |

### 高频使用场景

*   **无限期保持唤醒**（直到手动按 `Control + C` 终止）：
    ```bash
    caffeinate
    ```
*   **指定时间保持唤醒**（例如保持系统唤醒 1 小时 / 3600 秒）：
    ```bash
    caffeinate -i -t 3600
    ```
*   **跟随特定命令运行**（命令执行完毕后自动解除防休眠）：
    ```bash
    caffeinate -i brew upgrade
    ```
*   **接通电源时全唤醒 30 分钟**（屏幕、系统、磁盘均不休眠）：
    ```bash
    caffeinate -dimsu -t 1800
    ```

---

## 3. 后台脱离终端运行（macOS Zsh）

在 macOS 默认的 Zsh 环境下，使用 `disown` 或专属语法糖 `&!` 可以让任务脱离当前终端窗口在后台持续运行（关闭终端或断开 SSH 也不会中断）：

*   **标准两步写法**：
    ```bash
    caffeinate -i -t 3600 &
    disown
    ```
*   **Zsh 一步简写（推荐）**：
    ```bash
    caffeinate -i -t 3600 &!
    ```
*   **包装带日志输出的耗时脚本**：
    ```bash
    caffeinate -i ./your_script.sh > /tmp/task.log 2>&1 &!
    ```

### 后台进程管理

- **查看运行中的 `caffeinate`**：`pgrep -fl caffeinate`
- **手动结束防休眠**：`killall caffeinate`

---

## 4. 与 KeepingYouAwake 的底层关系

菜单栏应用 **KeepingYouAwake** 本质上是 `/usr/bin/caffeinate` 的轻量级图形界面包装器（GUI Wrapper），其核心防休眠能力完全依赖系统自带的 `caffeinate` 实现。

### 实际进程监控验证

通过进程监控工具（如 `htop` / `btop`）观察激活状态下的进程信息：

```text
│   98368 caffeinate       /usr/bin/caffeinate -di -w 688          2 hong        2.2M ⣀⣀⣀⣀⣀  0.0  │
│     688 KeepingYouAwake  /Applications/KeepingYouAwake.app/...   3 hong         50M ⣀⣀⣀⣀⣀  0.0  │
```

**进程解析：**

1. **主程序（PID `688`）**：`KeepingYouAwake` 驻留菜单栏，负责 UI 交互、状态触发和低电量检测。
2. **子进程（PID `98368`）**：点击激活后，主程序在后台拉起 `/usr/bin/caffeinate`，仅占用约 `2.2M` 内存和 `0.0%` CPU。
3. **参数含义（`-di -w 688`）**：
   - **`-di`**：同时阻止显示器休眠（`-d`）和系统空闲休眠（`-i`）。如果在设置中勾选“允许显示器睡眠”，该参数会自动变为 `-i`。
   - **`-w 688`**：将 `caffeinate` 的生命周期与 PID 为 `688` 的 `KeepingYouAwake` 主进程绑定。一旦退出 KeepingYouAwake，系统会自动回收 PID `98368` 的进程，避免后台残留。

### KeepingYouAwake 相比纯命令行的附加价值

- **安全保护**：支持设置电池电量低于指定阈值时自动断开 `caffeinate`，防止耗尽电量。
- **自动化触发**：支持在连接外接显示器、接通电源或特定时间段自动启停。
- **交互便捷**：无需记忆秒数或手动 `killall`，点击菜单栏图标即可切换状态或选择预设倒计时。

---

## 5. 注意事项

- **合盖休眠限制**：无论是直接运行 `caffeinate` 还是使用 KeepingYouAwake，都只能阻止**闲置自动休眠**。在未外接显示器的情况下直接合上 MacBook 盖子，系统仍会进入睡眠（除非通过 `sudo pmset -a disablesleep 1` 强制禁用全局睡眠，使用后需及时改回 `0`）。


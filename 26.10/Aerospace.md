# Aerospace 平铺窗口管理器

<!--toc:start-->
- [Aerospace 平铺窗口管理器](#aerospace-平铺窗口管理器)
  - [安装](#安装)
  - [使用](#使用)
    - [显示模式](#显示模式)
    - [Workspace 工作区](#workspace-工作区)
    - [Callbacks](#callbacks)
    - [其他概念](#其他概念)
    - [快捷键](#快捷键)
    - [快捷键启动应用](#快捷键启动应用)
    - [多显示器配置](#多显示器配置)
    - [mode](#mode)
    - [日志](#日志)
<!--toc:end-->

Tiling Window Manager（平铺式窗口管理器）是一种将屏幕空间自动划分为不重叠矩形区域、每个窗口都紧密排列、互不遮挡的窗口管理器类型。

## 安装

```bash
brew install --cask nikitabobko/tap/aerospace
```

拷贝默认配置

```bash
cp /Applications/AeroSpace.app/Contents/Resources/default-config.toml ~/.config/aerospace/aerospace.toml
```

## 使用

### 显示模式

- 平铺 tiles
- 堆叠 accordion
- 悬浮 floating

### Workspace 工作区

Workspace（工作区），类似 macOS 中的虚拟桌面，每个工作区都有自己独立的显示模式，窗口布局。通常会为不同的任务分配不同的工作区，比如一个用于编码，一个用于浏览器查资料，一个用于通讯工具。

### Callbacks

Callbacks 回调，AeroSpace 提供了非常多的回调函数，用户可以在这些回调函数中执行命令，比如 `on-window-detected` 回调，就会在检测新窗口时调用。可以使用如下的语法来配置自己的行为。

```toml
[[on-window-detected]]
    if.app-id = 'com.apple.systempreferences'
    if.app-name-regex-substring = 'settings'
    if.window-title-regex-substring = 'substring'
    if.workspace = 'workspace-name'
    if.during-aerospace-startup = true
    check-further-callbacks = true
    run = ['layout floating', 'move-node-to-workspace S']  # The callback itself
```

### 其他概念

- Container (容器)：在平铺模式下，窗口被组织在容器中。你可以改变容器的分割方式（水平/垂直）。
- Focus (焦点)：决定了哪个窗口是当前活动窗口，键盘输入会发送到这个窗口。

### 快捷键

| 功能                                  | 快捷键                          |
| ------------------------------------- | ------------------------------- |
| 修改为堆叠模式                        | Option-comma(逗号)              |
| 修改为平铺模式                        | Option-/                        |
| 当前焦点切换到左/下/上/右窗口         | Option-H/J/K/L                  |
| 将当前窗口向左/下/上/右移动           | Shift-Option-H/J/K/L            |
| 调整当前窗口的大小                    | Option + - / =                  |
| 切换到编号为 X 的工作区               | Option-x                        |
| 将当前窗口移动到编号 X 的工作区       | Shift-Option-x                  |
| 在最近两个工作区切换                  | Option-Tab                      |
| 将当前窗口移动到另外显示器            | Shift-Option-Tab                |
| 重置当前工作区布局为等分              | Shift-Option-; 然后按 r         |
| 当前窗口改为悬浮                      | Shift-Option-; 然后按 f         |
| 关闭所有其他窗口                      | Shift-Option-; 然后按 Backspace |
| 将当前窗口与其左/下/上/右窗口归为一组 | Shift-Option-; 然后按 H/J/K/L   |

### 快捷键启动应用

AeroSpace 设计了一个功能，可以利用 `exec-and-forget` 来定义快捷键直接启动应用

```toml
alt-enter = 'exec-and-forget open -n /Applications/Ghostty.app'
```

### 多显示器配置

每个显示器都可以有自己独立的工作区和布局。
使用 `workspace-to-monitor-force-assignment` 来配置将特定的 Workspace 强制分配到特定的显示器中。
利用 AeroSpace 的命令 **aerospace list-monitors** 来获取显示器名字。

```toml
# PHL24M1N5500Z 为显示器名称 
# Q 表示强制分配 Workspace Q 给 PHL24M1N5500Z 显示器
[workspace-to-monitor-force-assignment]
Q = 'PHL24M1N5500Z'
```

### mode

可以利用 mode 命令来定义组合快捷键。
alt-shift-semicolon = 'mode service' --> 设置 service 模式和进入该模式的快捷键  
esc = ['reload-config', 'mode main'] --> 进入 service 模式后按下 esc 键重载配置

```toml
# See: https://nikitabobko.github.io/AeroSpace/commands#mode
alt-shift-semicolon = 'mode service'

# 'service' binding mode declaration.
# See: https://nikitabobko.github.io/AeroSpace/guide#binding-modes
[mode.service.binding]
esc = ['reload-config', 'mode main']
 # reset layout
r = ['flatten-workspace-tree', 'mode main']
 # Toggle between floating and tiling layout
f = ['layout floating tiling', 'mode main']
backspace = ['close-all-windows-but-current', 'mode main']

# sticky is not yet supported https://github.com/nikitabobko/AeroSpace/issues/2
#s = ['layout sticky tiling', 'mode main']

alt-shift-h = ['join-with left', 'mode main']
alt-shift-j = ['join-with down', 'mode main']
alt-shift-k = ['join-with up', 'mode main']
alt-shift-l = ['join-with right', 'mode main']
```

### 日志

如果遇到问题，可以通过 `~/Library/Logs/aerospace.log` 查看。

或执行命令 **aerospace status-bar-menu enable** 后从状态栏菜单中找到。

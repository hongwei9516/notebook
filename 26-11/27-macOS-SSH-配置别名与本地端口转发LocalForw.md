---
id: memos/ShvJ5GJPhJ4XHVoxUG8uUF
created: 2026-11-27T12:32:13Z
updated: 2026-11-27T12:32:13Z
---

# macOS SSH 配置别名与本地端口转发（LocalForward）笔记

## 1. 核心作用

- **SSH 主机别名**：通过编辑 `~/.ssh/config`，将繁琐的 `ssh -p 22 -i ~/.ssh/id_ed25519 root@123.45.67.89` 简化为 `ssh vps`（同时可被 Rex 等终端复用器直接识别）。
- **本地端口转发（LocalForward）**：通过加密的 SSH 隧道，将远程 VPS 的本地回环端口（如 `127.0.0.1:5230`）映射到 Mac 本机端口，无需在 VPS 防火墙暴露公网端口即可安全访问 Web 服务（如 Memos、s-ui 等）。

---

## 2. 客户端配置（macOS 本地）

### 2.1 编辑配置文件

创建目录并编辑 `~/.ssh/config`：

```bash
mkdir -p ~/.ssh && chmod 700 ~/.ssh
nvim ~/.ssh/config
```

### 2.2 完整配置模板

```ssh-config
Host vps
    HostName 你的VPS_IP
    User root
    Port 22
    IdentityFile ~/.ssh/id_ed25519
    ServerAliveInterval 60
    ServerAliveCountMax 3
    # 将远程 VPS 的 5230 端口转发到 Mac 本地的 5230 端口
    LocalForward 5230 127.0.0.1:5230
    # 如需同时转发多个服务（如 s-ui 面板），直接追加行即可：
    # LocalForward 2095 127.0.0.1:2095
```

### 2.3 配置关键权限（必做）

SSH 对配置文件权限要求严格，权限过宽会导致配置被忽略：

```bash
chmod 600 ~/.ssh/config
chmod 600 ~/.ssh/id_ed25519
```

**常用参数说明：**

- `Host`：自定义主机别名（如 `vps`）。
- `HostName`：VPS 的公网 IP 或域名。
- `IdentityFile`：指定认证私钥路径。
- `ServerAliveInterval 60`：每 60 秒发送一次心跳包，防止长时间无操作导致连接断开。
- `LocalForward [本地端口] [目标地址]:[目标端口]`：建立本地端口转发隧道。

---

## 3. 服务端安全加固（VPS 端）

为防止公网直接扫描或未加密访问服务，建议在 VPS 上限制服务仅监听 `127.0.0.1`（以 Memos 为例）：

```bash
# 修改 systemd 服务启动参数，绑定 127.0.0.1
sed -i 's|--port 5230|--addr 127.0.0.1 --port 5230|' /etc/systemd/system/memos.service

# 重载并重启服务
systemctl daemon-reload
systemctl restart memos
```

---

## 4. 启动与使用方式

> **注意**：修改 `~/.ssh/config` 后，必须**重新建立一次 SSH 连接**才会触发新的端口转发。

### 方式 A：正常登录时自动打通

打开终端连接 VPS（或打开 Rex 的 `vps` 远程会话）：

```bash
ssh vps
```

连接保持期间，直接在 Mac 浏览器访问 `http://127.0.0.1:5230`。

### 方式 B：后台静默开启隧道（不占用终端窗口）

```bash
ssh -fN vps
```

- `-f`：SSH 在认证完成后转入后台运行。
- `-N`：不执行远程命令，仅用于端口转发。

---

## 5. 常见故障排查

### 5.1 浏览器提示 `ERR_CONNECTION_REFUSED`

1. **检查 Mac 本地端口是否已监听**：
   ```bash
   lsof -i :5230
   ```
   * 无输出：说明隧道未建立，执行 `ssh -fN vps` 启动。
   * 有 `ssh ... 127.0.0.1:5230 (LISTEN)`：说明本地隧道正常，问题出在 VPS 端。
2. **检查 VPS 端服务状态**：
   ```bash
   systemctl status memos
   ```

### 5.2 私钥报错 `Load key ".../id_ed25519": invalid format`

* 原因：私钥文件损坏、内容被截断或混入 Windows 换行符（CRLF）。
* 排查：运行 `head -n 2 ~/.ssh/id_ed25519`，确认第一行为 `-----BEGIN OPENSSH PRIVATE KEY-----`。
* 修复或重生成：
  ```bash
  ssh-keygen -t ed25519 -C "mac" -f ~/.ssh/id_ed25519
  ssh-copy-id -i ~/.ssh/id_ed25519.pub vps
  ```

### 5.3 关闭后台隧道进程

如果需要重启或关闭 `ssh -fN vps` 建立的后台隧道：

```bash
pkill -f "ssh -fN vps"
```


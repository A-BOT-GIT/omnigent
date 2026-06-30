# FlClash + Omnigent 开机启动

## FlClash 一次性设置

在 FlClash 的“设置 → 应用”中开启：

- **自动运行**：应用打开时自动启动代理核心和 `127.0.0.1:7890`。
- **系统代理**：让浏览器和桌面应用使用 FlClash。

FlClash 原有的桌面自启动文件已设为 `Hidden=true`，改由
`flclash.service` 启动，避免登录时出现两个 FlClash 进程。

## 自动启动流程

1. `flclash.service` 启动并监管 FlClash；崩溃后自动重启。
2. `flclash-omnigent.service` 等待 `127.0.0.1:7890`，最多 120 秒。
3. 清除 `ALL_PROXY/all_proxy`，避免 `socks://` 兼容性错误。
4. 设置 HTTP/HTTPS 代理并明确授权 Omnigent Runner 继承。
5. 把 `/home/zza/.npm-global/bin` 放进 `PATH`，让 `codex` 这类 npm 全局 CLI 在服务里也能被找到。
6. 以前台 Host 模式启动 Omnigent；Server 自动运行于
   `http://127.0.0.1:6767`。

## 常用命令

查看状态：

```bash
systemctl --user status flclash.service flclash-omnigent.service
```

重启：

```bash
systemctl --user restart flclash.service flclash-omnigent.service
```

停止：

```bash
systemctl --user stop flclash-omnigent.service flclash.service
```

重新启动：

```bash
systemctl --user start flclash.service flclash-omnigent.service
```

查看日志：

```bash
journalctl --user -u flclash.service -u flclash-omnigent.service -f
```

取消开机启动：

```bash
systemctl --user disable --now flclash-omnigent.service flclash.service
```

## 检查

```bash
ss -ltn | grep ':7890'
curl -I https://chatgpt.com
env -u ALL_PROXY -u all_proxy omnigent server status
env -u ALL_PROXY -u all_proxy omnigent host status
```

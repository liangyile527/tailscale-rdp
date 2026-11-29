# Tailscale RDP 云桌面（GitHub Actions）

按 https://www.aabhyun.com/archives/Tailscale 的思路搭的一台临时 Windows 云桌面：
GitHub Actions 的 windows-latest runner 装 Tailscale 组成虚拟局域网，开 RDP，保活 320 分钟后自动销毁。

## 连上去

1. 本机已装并登录 Tailscale（账号 liangyile527）。
2. 打开「远程桌面连接」(mstsc)，地址填当前 runner 的 Tailscale IP，例如 `100.78.77.19`。
3. 用户名 `runneradmin`，密码就是仓库里 `PASSWORD` 这个 Secret 的值。

IP 会变：每次重跑都是一个新 runner、新 IP。查当前 IP 的两种办法：

```powershell
# 本地 Tailscale 客户端就能看到，最快
& "C:\Program Files\Tailscale\tailscale.exe" status | Select-String rdp-windows
```

或看 run 日志里 "Show Tailscale IP" 那一步的输出。

## 重开一台

```powershell
cd tailscale-rdp
gh workflow run "Windows-RDP" --repo liangyile527/tailscale-rdp
# 等约 1 分钟后
& "C:\Program Files\Tailscale\tailscale.exe" status | Select-String rdp-windows
```

本目录的 `..\tmp\watch-run.ps1` 把「触发 + 盯节点 + 验 3389」串成了一条命令；`..\tmp\dispatch.ps1` 是带 secret 写入和日志抓取的版本。

## 硬限制（教程没写）

- **单次最长 6 小时**：GitHub Actions 单个 job 上限。脚本设 `timeout-minutes: 350`、保活 320 分钟，到期 job 结束、机器销毁，IP 作废。
- **不是永久机器**：每次都是全新的 runner，装在里面的东西不保留。
- **ephemeral key**：auth key 勾了「短暂的」，runner 掉线后节点自动从 tailnet 移除，不会堆积僵尸设备。
- **公开仓库**：为了让 Actions 分钟数不限额；密码和 key 只存在 Secrets 里，YAML 里只有 `${{ secrets.* }}`。

## 踩过的坑

| 现象 | 原因 | 处理 |
|---|---|---|
| `System error 1378`，exit 2 | runner 的 `runneradmin` 本来就在管理员组，重复 `net localgroup /add` 会失败 | 先 `findstr` 查再补，做成幂等 |
| 等 run 结束才抓日志 → 永远等不到 | 保活 320 分钟，run 不会「完成」 | 改成本机 `tailscale status` 盯节点上线 |
| 登录页自动化被 CDP 拒绝 | 密码管理器扩展插了 chrome-extension 子框架 | 由人手动登录一次 Tailscale 后台，之后建 key 可自动化 |

## Komari 监控接入

runner 启动后会下载 komari-agent 并以后台进程上报到 https://monitor.momolele.com。
配置全走环境变量（1.1.33+ 支持）：`AGENT_ENDPOINT` / `AGENT_TOKEN`（= Secret `KOMARI_TOKEN`）/ `AGENT_DISABLE_AUTO_UPDATE=true`；保活循环里每 60 秒检查一次进程，掉了自动拉起。

面板里的节点名是 `rdp-windows`（uuid `8c79a204-55e8-43f6-87e5-0ec09d3d6233`）。

**查它是否真在上报**，不要看 `/api/nodes` 的 `updated_at`（该字段不随心跳刷新），要看实时记录：

```powershell
$body = @{ jsonrpc="2.0"; method="common:getNodeRecentStatus"; params=@{uuid="8c79a204-55e8-43f6-87e5-0ec09d3d6233"}; id=1 } | ConvertTo-Json -Compress
(Invoke-RestMethod -Uri https://monitor.momolele.com/api/rpc2 -Method Post -ContentType application/json -Body $body).result.records[-1]
```

`time` 等于当前 UTC 时刻就说明在实时上报；runner 销毁后记录会停在最后一跳。


# 本地部署说明（loopback + Tailscale，无域名）

本目录是一份 **fork 出来的定点部署**（`Guislabert/nofx`，分支 `hardening/deploy`），
不是官方 `install.sh` 那条“从 main 拉 compose + `:latest` 镜像”的路径。

适用场景：单人在自己服务器上跑自动交易，**不开公网域名**，通过 SSH 隧道或 Tailscale 访问 UI。

---

## 1. 当前跑的是什么

| 组件 | 来源 | 说明 |
|---|---|---|
| `nofx-trading`（后端） | **本地源码构建** `nofx-backend:hardened` | 基于 commit `90c7c1ea` + 本分支的加固补丁 |
| `nofx-frontend`（前端） | `ghcr.io/nofxaios/nofx/nofx-frontend@sha256:73efad8e7eeb…` | **按 digest 固定**，不用 `:latest` |
| 端口 | `127.0.0.1:3000` / `127.0.0.1:8080` | 只绑回环，公网不可达 |
| 数据 | `./data/data.db` | 目录 700，属主 uid 10001 |
| 密钥 | `./.env`（600） | **不挂进容器**（官方 compose 会读写挂载，本部署去掉了） |

前端为什么不能一起从源码构建：`web/vendor/charting` 是私有 submodule
（`tinkle-community/charting_library`），没有权限就 `npm run build` 失败。所以前端用官方镜像按
digest 固定，官方镜像的 `dist/index.html` 里仍带 GTM（`GTM-TM429527`），由本部署的
`hardened/nginx.conf` 用 CSP 阻断（见第 4 节）。

---

## 2. 首次使用

1. 建 owner 账号需要一个一次性 setup token，写在 `.env` 里：
   ```bash
   grep '^NOFX_SETUP_TOKEN=' /opt/nofx/.env
   ```
   注册页把它填进 “setup token” 输入框。账号建成后可以删掉这一行或改成随机值（重启不生效，
   只在无账号时校验）。
2. 打开 UI（见第 3 节的隧道），依次配置：AI 模型 → 交易所（**只给交易权限 + IP 白名单 + 禁提现**）→
   策略 → 创建交易员 → Start。
3. 创建交易员时 `show_in_competition` 默认是 **false**（本分支改过）。不要为了“排行榜好看”打开它：
   一旦打开，`/api/equity-history`、`/api/traders` 等**免登录**路由会把净值曲线、余额、盈亏暴露给任何
   能访问到端口的人。

---

## 3. 访问方式

### 现在：SSH 隧道（不配域名）
```bash
ssh -N -L 3000:127.0.0.1:3000 user@服务器
# 本机浏览器打开 http://127.0.0.1:3000
```

### 之后：Tailscale
本机 tailnet 已在线，最简单的方式（证书由 Tailscale 自动签发，不需要域名）：
```bash
tailscale serve --bg 3000
# 然后访问 https://<主机名>.<tailnet>.ts.net
```
不要让 `NOFX_BIND_ADDRESS` 变成 `0.0.0.0`；`tailscale serve` 是从本机转发到 127.0.0.1:3000 的，
不需要放开任何端口。查看当前配置：`tailscale serve status`；关闭：`tailscale serve reset`。

### 不要做的事
- 不要把 `3000`/`8080` 改绑 `0.0.0.0`，除非你已经在前面放了带认证的 TLS 反代；
- 不要用 `docker-compose.https.yml`（它强制要求 `NOFX_DOMAIN`，且需要 80/443 对公网开放）。

---

## 4. 与安全审计对应的加固点

| 审计结论 | 本部署的处理 |
|---|---|
| 净值/盈亏默认公开（medium） | 代码层把 `show_in_competition` 默认改 false（模型、创建接口、一键 Autopilot 三处） |
| `.env` 0644，主密钥可被本地用户读（medium） | `.env` 600、`data/` 700；不使用 `install.sh`；该脚本本身也已在本分支补上 `umask 077` + `chmod 600` |
| GTM 与应用同源，可读 token / 导私钥（medium） | ① CSP 不含 `googletagmanager.com` 且无 `'unsafe-inline'`（内联 loader 直接被拦）；② 源码 `web/index.html` 已删除 GTM 段（等前端能自己构建时生效） |
| 安装器拉未校验 compose + `:latest`（medium） | 后端从本地源码构建；前端按 digest 固定；不再执行 `curl \| bash` |
| 日志半掩码泄露 passphrase（low） | `MaskSensitiveString` 对 <24 字节完全掩码 |
| 遥测默认开启（low） | `EXPERIENCE_IMPROVEMENT=false` |
| 后端 root + `.env` 读写挂载（low） | 非 root（uid 10001）、`read_only` rootfs、`cap_drop: ALL`、`no-new-privileges`、去掉 `.env` 挂载 |
| 匿名 submit-exchange 中继（low） | 加了独立限速（burst 4，之后 1 次/2 秒，实测第 5 次起 429、5 秒后恢复）。**没有**改成需登录：当前运行的官方前端在这个调用上根本不带 `Authorization` 头，而前端镜像无法在本机重建（私有 `web/vendor/charting` submodule），加认证会直接废掉 Hyperliquid 钱包连接流程。`web/src/lib/api/wallet.ts` 带 token 的版本已准备好，等前端能自己构建或上游合入后再把路由挪进 `protected`。 |
| SSRF IPv6 前缀缺口 | **已修**：IPv6 目标必须落在公网单播 `2000::/3` 内，并显式封掉 6to4、Teredo、`::/96`、`fec0::/10`、`100::/64`。新增单测覆盖 NAT64 字面量与 `::ffff:169.254.169.254`，均已拒绝，公网域名仍可用。 |

额外在代理层做的两件事：
- `X-Forwarded-For` 用 `$remote_addr` **覆盖**而不是追加，避免伪造头绕过按 IP 的登录限速
  （按账号的限速仍在，是主要控制）。
- 响应头加 CSP / `X-Frame-Options: DENY` / `nosniff` / `Referrer-Policy` / `Permissions-Policy`。

---

## 5. 运维

```bash
cd /opt/nofx
docker compose -f docker-compose.hardened.yml ps          # 状态
docker compose -f docker-compose.hardened.yml logs -f nofx # 后端日志
docker compose -f docker-compose.hardened.yml restart nofx
docker compose -f docker-compose.hardened.yml down        # 停（数据保留在 ./data）
```

### 备份（必须）
`.env` 丢了 = 数据库里的交易所密钥永久解不开（AES-GCM，无恢复路径）。两份一起备份、加密存放：
```bash
tar -czf ~/nofx-backup-$(date +%F).tgz -C /opt nofx/.env nofx/data
```
恢复时 `.env` 里的 `DATA_ENCRYPTION_KEY` **必须**和 `data/data.db` 配套。

### 升级上游
```bash
cd /opt/nofx
git fetch upstream && git rebase upstream/dev        # 冲突大概率在 handler_trader.go / utils.go
docker compose -f docker-compose.hardened.yml build nofx
docker compose -f docker-compose.hardened.yml up -d
```
升级后如果上游改了 `traders` 表或前端路由，重新核对本目录 `hardened/nginx.conf` 的 `/api/` 代理前缀和
`show_in_competition` 的默认值是否还在。

### 交易前的最低检查
- 交易所 API key：只开交易权限、绑服务器出口 IP、禁提现、小额；
- 先在 testnet 或极小仓位跑一轮 Start/Stop，确认止损止盈真的挂到交易所；
- 后端活着 = 交易在跑；`/api/health` 挂掉意味着交易停止（这比打开网页看更值得监控）。

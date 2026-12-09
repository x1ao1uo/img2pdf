# Security Policy

## 支持基线

以 `main` 分支最新提交为唯一支持版本，无长期维护分支。

| 版本 | 支持 |
| --- | --- |
| `main` | ✅ |
| 历史提交 / 其他分支 | ❌ |

## 上报漏洞

**请勿公开提 issue。** 请通过 GitHub Security Advisories 私密上报：

> <https://github.com/x1ao1uo/img2pdf/security/advisories/new>

请附：构建所用版本或 commit、最小复现步骤、影响面判断（本仓 / 上游依赖 / 部署环境）。

## 响应时限

- 7 天内确认收到。
- 30 天内给出定性结论与修复计划。

## 凭据与密钥

- 真实 token / 密码 / 私钥 / 设备密钥一律不入库，走环境变量或系统密钥库；`.env` 已在 `.gitignore`。
- 文档与示例里的 `demo-*`、占位口令仅用于演示，不是生产凭据。
- 提交前建议跑 `gitleaks detect --no-git --config .gitleaks.toml`（本仓已带配置文件）。
- 日志里不得打印凭据、完整请求头或含用户名的绝对路径。

## Windows 下收紧凭据目录 ACL

敏感配置目录（例如 `%LOCALAPPDATA%\<应用名>`）应去掉继承、只保留当前用户：

```powershell
icacls "$env:LOCALAPPDATA\<应用名>" /inheritance:r /grant:r "$env:USERNAME:(OI)(CI)F"
```

## 范围

在范围内：安全代码可触发的 panic / 越界、`unsafe` 误用、凭据泄露、未校验的路径或输入导致的资源耗尽。
不在范围内：上游依赖自身缺陷（请同时提给上游）、需要本机管理员权限才能利用的问题。

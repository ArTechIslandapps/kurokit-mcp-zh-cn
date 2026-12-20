# 安全

## 报告漏洞

发现安全问题请勿公开提交 issue。请发送 email 至 support@kurokit.com，并附上：

- 简要描述
- 复现步骤
- 受影响的网址或客户端
- 相关日志，并已移除 token 和个人数据

我们会尽快回复。

## Token 与密钥

KuroKit MCP 使用 Bearer token，请像对待密码一样对待它。

- 切勿向本仓库提交真实 token。
- 切勿把 token 粘贴到 AI 对话中。
- 在 https://kurokit.com/dashboard/mcp 创建和撤销 token。
- 示例中请使用占位符 `PASTE_TOKEN_FROM_DASHBOARD_MCP`。

## 数据流与凭据

- 网页（`css_scrape`）检查由用户的浏览器通过扩展程序执行，使用浏览器现有的登录 session。密码与站点 session cookie 留在浏览器，不会发送到 KuroKit；扩展程序会把监控区域的 HTML/文本与检查 metadata（来源 URL、hash、signature、诊断信息、设备信息）发送到 KuroKit。
- 网页检查需要浏览器保持运行、扩展程序保持连接并已 Allow 该站点。浏览器关闭/休眠或权限被撤销时会暂停网页检查；KuroKit 不会悄悄把网页来源切换成服务器端抓取。重新打开并保持扩展已连接、站点已允许后，下一次成功检查会将当前页面与最后保存的 baseline 比较，并报告期间的净变化；暂停期间的中间变化不会补回。RSS、official API 与 `user_api` 由服务器抓取，不受影响。
- RSS、official API 与 custom JSON（`user_api`）由 KuroKit 服务器抓取。`user_api` 只能在 Dashboard 设置（请求凭据不得通过对话或 MCP 传递）；请求凭据保存在服务器端的 `watched_source_api_keys`（仅 service-role 可读，没有 authenticated RLS/PostgREST 访问；未应用静态字段加密）。
- AI 语义/主题过滤、关键字同义词 AI（仅在字面关键字匹配未命中时使用）、手动 watchlist 摘要与定时 watchlist digest 摘要会把相关的变更文本/diff 与条件发送到 KuroKit 配置的 AI 供应商。数字检查与未开启同义词 AI 的关键字检查不会调用 LLM。MCP token 可以是完整权限（`mcp`／`mcp:write`）或只读（`mcp:read`）；只读 token 是账号级，会以结构化错误 `read_only_token` 阻止账号内写入工具，且无法限制为只读单个 watchlist 或通知分组；旧 token 没有 scope claim 时保持完整权限。MCP token 是 bearer 凭据，应按密码保管。
- KuroKit 保存事件、diff、hash、清理后的 baseline/状态摘要、来源配置（包含挑选时的 textAnchor）与 metadata；不保存完整页面 HTML 归档或截图图像。变更历史以事件为基础：`getHistoricalDiff` 返回单个 monitor 最多约 180 天，不保存每次未变更检查的一行，也没有逐事件 AI 摘要或 0–100 重要性分数。

## 付款

仅在 KuroKit 或 Stripe 页面上确认付款。不要在 AI 对话中发送卡号。

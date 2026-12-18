# 常见问题

## KuroKit 是什么？

KuroKit 监控网页、RSS 源或官方 API，并在符合你规则的内容发生变化时通知你的 AI 助手。你也可以在控制台中接收 email 或 Telegram 通知。

## 我需要写代码吗？

不需要。用自然语言描述你想监控的内容即可。助手可以创建监控项，你也可以直接使用控制台。

## 我需要下载 MCP server 吗？

不需要。KuroKit 已托管在 `https://mcp.kurokit.com/mcp`。

## 哪些 AI 应用可以连接？

Claude、Cursor、ChatGPT/Codex、Grok/Grok Bot 和 Meta Muse 都可以使用直接 MCP 配置（Meta Muse 在聊天中输入「connect this mcp server: https://mcp.kurokit.com/mcp」）。OpenAI dots 使用插件，目前尚未收录 KuroKit。参见[客户端支持矩阵](client-support.md)。

## 我需要浏览器扩展吗？

只有监控网页时才需要。RSS 和官方 API 监控不需要。

扩展负责为 KuroKit 打开网页，也让 KuroKit 能够使用你已经登录的浏览器会话。

## 免费方案会过期吗？

不会。免费方案限制是实时值；请见 https://kurokit.com/pricing 或调用 listPlans/getAccount。

## 我可以监控需要登录的页面吗？

可以，前提是已安装浏览器扩展（Chrome 或 Edge）、站点已被允许，并且你已登录。KuroKit 使用你的浏览器会话；你的 AI 应用不会收到你的密码或 cookie。

## 我可以监控大量使用 JavaScript 的页面吗？

可以，只要该页面在你的浏览器中打开。请保持浏览器运行。

## 在哪里获取 token？

打开 https://kurokit.com/dashboard/mcp，点击 **Create token** 或 **Create read-only token**。只读 token（scope `mcp:read`）可调用 `listMonitors`、`getEvents`、`getMonitorLogs`、`testMonitorConfig` 等只读工具，但不能创建、修改、立即检查、批量、定时或删除。请把 token 粘贴到 AI 应用的 MCP 设置中，而不是聊天框里。没有 scope claim 的旧 token 保持完整权限。

## MCP 是 KuroKit 独有的吗？

不是。Visualping、Distill.io、ChangeTower、PageCrawl.io、Wachete、changedetection.io 也公开记载 MCP 或 AI／API 集成；请按各供应商当前方案与范围确认。KuroKit 的重点是创建和管理自定义变更监控并拉取结构化事件，并非宣称 MCP 独家。

## MCP 有 prompts 与 resources 吗？

有。服务器通过标准 MCP prompts/resources 方法提供静态只读 prompts（company_watchlist、sec_filings、industry_announcements、watchlist_digest_schedule、on_demand_watchlist_summary、monitor_health_triage、rank_list_position、color_state_watch）与 resources（kurokit://docs/overview、kurokit://docs/quickstart、kurokit://docs/agent-playbook、kurokit://docs/tool-reference、kurokit://docs/security）。它们只提供流程与安全指引，不含账号数据，也不会改变监控或设置。

## 为什么单独打开 `https://kurokit.com/oauth/authorize` 不起作用？

该页面需要 MCP 应用附加的 `?client_id=` 值。手动打开时无法建立连接。请改用应用的连接器商店，或添加自定义远程 server。

## 我可以把变更发送到 n8n、Make 或 Zapier 吗？

可以。编辑监控项，勾选 **Webhook**，然后粘贴工作流的公开 HTTPS 网址。保存监控项后，把签名密钥复制到你的工作流中。KuroKit 会 POST 带签名的 JSON，并对失败的投递进行重试。参见 [Webhook 与工作流自动化](webhooks.md)。

MCP 的 `getEvents` 只支持拉取（pull），无需选择通道。

## 在哪里查看我的监控项？

打开 https://kurokit.com/dashboard。你也可以让助手调用 `listMonitors`。

## 如果网页改版了会怎样？

KuroKit 可能会在验证你的 monitor 规则后，尝试重新定位唯一匹配的监控区域。同一个候选必须连续两次检查都出现，才会接受新的 selector；接受后会静默重建 baseline，并记录一条不发送内容通知的“已自动修复”事件。若验证失败或匹配候选不明确，monitor 会走原本的 selector failed 流程，请你重新选取监控区域。`visual://` selector 不会自动救援。

## KuroKit 会把我的密码或 cookie 发送到服务器吗？

网页检查不会：扩展程序使用浏览器现有的登录 session，不会把站点密码或 session cookie 发送到 KuroKit。它会将监控区域的 HTML/文本与检查 metadata 发送到 KuroKit。RSS、official API 与 custom JSON（`user_api`）由 KuroKit 服务器抓取；`user_api` 只能在 Dashboard 设置，请求凭据保存在服务器端仅 service-role 可读的表（未做静态字段加密）。若你开启 AI 过滤／同义词 AI、生成手动摘要或收到定时 watchlist digest 摘要，相关的变更文本/diff 与条件会发送到 KuroKit 配置的 AI 供应商；数字检查与未开启同义词 AI 的关键字检查不会调用 LLM。

## 助手可以立即检查 monitor 或读取 logs 吗？

可以。`checkNow` 使用与 Dashboard Check now 相同的立即检查流程（网页检查排入扩展程序队列；服务器来源立即抓取）。`getMonitorLogs` 返回 monitor 健康状态、期间用量、最近 monitor_logs 与计数；KuroKit 不会为每次未变更的检查保存一行。`triageEvents` 可标记 seen／flagged／hidden，默认事件拉取排除 hidden，`includeHidden=true` 可包含。

## 可以定时 watchlist 报告吗？

可以，需选择启用。`scheduleWatchlistDigest` 为一个 watchlist 设置每日或每周 UTC 的 Email/Telegram 摘要；cron 按上次发送（或上次查看／7 天）后的事件生成摘要，并把历史保存在 `listWatchlistDigests`。它是 watchlist 报告，不是逐事件主题通知、通知分组或 webhook 分发；Dashboard 手动摘要仍另行操作。

## 可以通过 MCP 使用颜色 monitor 或 custom JSON 吗？

颜色/状态模式可通过 MCP 用于网页（`css_scrape`）monitor，但需要 selector 并设置 `pickMode: "color"` 或 `visual://` box（`visual://` 坐标仍以 Dashboard picker 最方便）。Custom JSON（`user_api`）只能在 Dashboard 设置，因为请求凭据不得通过对话或 MCP 传递；CSV export 也保持 Dashboard-only，agent 应自行用 `getEvents`／`getHistoricalDiff` 格式化。

## 在哪里可以获得帮助？

- 安装指南：https://kurokit.com/docs/mcp
- 故障排查：[故障排查](troubleshooting.md)
- 常见问题：https://kurokit.com/docs/faq
- Email：support@kurokit.com

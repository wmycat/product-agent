# 网站深度调研：PostPeer.dev

- **网址**：https://www.postpeer.dev/（`postpeer.dev` 308 跳转 `www`）
- **运营主体与创始人**：Jonathan Geiger D/B/A PostPeer（以色列个体运营，联创 Yoav Mendelson；Jonathan 曾打造并出售 LectureKit 与 CaptureKit），2026年4月上线
- **赛道与体量**：面向开发者与 AI Agent 的**统一社媒发布与管理 API**；8 个月零广告从 `$34 MRR` 飙升至 **`$8,675 MRR`**（200+ 活跃订阅，含年付/一次性包月流水 **`$12,000+`**，累计营收 **`$43,000+`**，TrustMRR 经 Polar API 验证）
- **核心标签**：`无限绑定账号降维打击` `订阅+永不过期PAYG双轨` `昂贵上游透明成本转嫁` `344页B2D精准SEO矩阵` `能力×平台二维pSEO` `官方API错误码排错页(/errors/*)` `MCP+Agent Skills CLI` `Zapier/Make/n8n/RapidAPI生态分发` `Polar+Endorsely 30%联盟` `零广告纯自然流`

---

## 一、产品与核心卖点

PostPeer 提供单一 REST API 端点（`https://api.postpeer.dev/v1`），帮 SaaS 开发者、代理商、自动化玩家和 AI Agent 一站式打通 **10 大主流社媒平台**（X/Twitter、Instagram、YouTube/Shorts、TikTok、LinkedIn、Facebook、Pinterest、Threads、Bluesky、Google Business Profile）的 OAuth 托管、发帖、排期、数据分析、评论管理、私信（IG/X）与 Comment-to-DM 自动化：

- **反行业潜规则杀手锏**：竞品（如 Ayrshare）按“绑定社媒账号/Profile 数”高价收费，PostPeer 全档直接给 **Unlimited Connected Accounts（无限绑定账号）**，只按调用积分计费。
- **全套开发者与 AI Agent 交付面**：
  - 官方 Node.js（`@postpeer/node`）与 Python（`postpeer`）SDK + Scalar OpenAPI 文档（`/docs/api`）+ Webhooks；
  - 原生 **Streamable HTTP MCP Server**（`mcp.postpeer.dev/mcp`）+ **Agent Skills CLI**（`npx skills add PostPeer-API/skills --all`），直通 Claude Code、Cursor、Codex、Windsurf、Grok；
  - 现成无代码连接器：**Make、Zapier、n8n、RapidAPI**；企业版免费提供 **BYOK 白标 OAuth**。

---

## 二、商业模式与变现逻辑

- **订阅（年付默认 -30%）+ 永不过期按量包（PAYG）双轨制**：
  - **Free（`$0`，免绑卡）**：注册送 **20 积分**，仅开放发帖 API（锁死分析、评论、IG 私信、自动化与实时客服）；
  - **Starter**：`$33/月`（年付 `$23.10/月`），2,000 积分/月，开放全 API + 实时客服；
  - **Standard [Most Popular]**：`$43/月`（年付 `$30/月`），**6,000 积分/月**（比 Starter 只贵 `$10` 但额度翻 3 倍，极强锚定！）；
  - **Pro**：`$120/月`（年付 `$84/月`），20,000 积分/月；
  - **PAYG 永不过期积分包**：`$30`（1K 积分）/ `$49`（3K 积分）/ `$249`（35K 积分）。
- **昂贵上游透明成本转嫁（保毛利神技）**：大部分平台 1 积分/次，但针对官方 API 极贵的 X（Twitter），透明标明**无链接 5 积分、带链接 50 积分**（直接解释对应 X 官方 `$0.015` vs `$0.200` 成本），避免被单一平台刷穿毛利。
- **收款与联盟**：采用 **Polar** 处理订阅与计费；接入 **Endorsely** 联盟（**前 12 个月 30% 循环分佣 + 一次性积分包同样给 30%**，`$50` 起提，30 天 Cookie）。

---

## 三、冷启动与增长路径（创始人公开复盘实证）

创始人 Jonathan 在 `r/SaaS` 与 `r/indiehackers` 公开复盘了从 `$34 → $400 → $1,300 → $2,000 → $8,675 MRR` 的完整路径——明确表示**付费广告（Google/Meta）和冷邮件几乎 0 ROI**，真正跑爆的是 5 股纯自然合力：

1. **Day-Zero SEO（344 页超精密开发者 SEO 矩阵）**：
   - **`/free-tools/*`（44 页）**：免登录查 ID/排期工具（如 Pinterest Board ID Finder、LinkedIn Company ID Finder、UTM Builder）；
   - **二维“能力 × 平台”程序化 API 页（39 页）**：`/social-media-{posting|scheduling|analytics|comments|messaging}-api/{platform}`；
   - **官方 API 报错码排错页（9 页，`/errors/instagram` ~ `/errors/threads`）**：精准截流被官方 API 报错折磨崩溃的开发者；
   - **竞品替代截流页（13 页，`/alternatives/ayrshare`、`/postiz`、`/outstand` 等）**；
   - **生态集成页（7 页）+ AI Agent 专属页（4 页：`/agent/codex`、`/claude`、`/cursor`、`/grok`）+ 54 篇实战博客 + 146 页 API 文档 + 13.7KB `/llms.txt`**。
2. **极早期押注 AI Agent / MCP + Agent Skills**：让 Claude Code / Cursor 开发者搜“让 Agent 发社媒”时直接撞到 PostPeer，顺手带走 ChatGPT / Perplexity 自然推荐。
3. **自动化市场分发**：上架 Zapier、Make、n8n、RapidAPI 吃现成生态搜索流。
4. **分钟级真人客服（Crisp）+ Trustpilot 4.5 分口碑**：用“几分钟内创始人亲自回消息”碾压大厂冷漠工单，口碑复购极强。
5. **TrustMRR 透明收入榜 + Build in Public**：在 Reddit 与 X 持续晒真实 Polar 增长曲线，反哺开发者信任与联盟客招募。

---

## 四、产品证明力 × 网站结构评估（8.0/10）

- **首屏结构位（0–3秒）**：左侧价值主张 + `Start Posting for Free` / `Continue with Google`（免卡）+ 浮动平台图标；右侧直接放 **深色 macOS 终端卡片（真实 `POST https://api.postpeer.dev/v1/posts` JSON + 3 张已发布/排期状态卡）**，开发者 3 秒看懂接入成本。
- **中段实证结构位（3–30秒）**：
  - 5 标签能力演示（Publish / Schedule / Analytics / Comments / Messaging 切换 JSON 与模拟 UI 卡片）；
  - **3 标签接入实证区**（AI Agents / Code / No-Code，带可复制的真实 `SKILL.md`、`fetch` JS/TS/Python、`npx skills add PostPeer-API/skills --all`、MCP JSON、`curl` 代码块）——**用可复制真实代码做过程实证，极契合开发者心智**。
- **定价前与结构断点（实测揪出 4 个可修复硬伤）**：
  1. `/pricing` 切到 **Monthly** 时，虽切换为 `$33 / $43 / $120`，下方小字仍错显 `"Billed $396 / $516 / $1,440 annually"`（明显前端 Bug）；
  2. `/free-tools/social-media-poster` 承诺“实时看 API 请求生成”，但未登录调接口直接返回 `401`，账号框为空、打字不生成 cURL、按钮灰掉，**承诺与体验断链**；
  3. 首页无定价区块、未嵌入 Trustpilot 4.5 分实证组件、底部评价跑马灯无原帖外链且被包在 `aria-hidden="true"` 中；
  4. `/agent` 写 51 个工具而 `/docs/ai-agents/mcp` 写 34 个工具，数字未同步。

---

## 五、技术栈与真正壁垒

- **极致省钱自建基建**（`/subprocessors` 透明公开）：**Next.js** 部署在 **Hostinger VPS（波士顿）**（而非昂贵 Vercel 流量计费！）+ **MongoDB Atlas** + **AWS S3** + **Upstash Redis** + **Polar**（计费）+ **Resend** + **Sentry** + **Crisp**（客服）+ **Endorsely**（联盟）+ **PostHog + Clarity + GA + Cloudflare Web Analytics**（**零广告像素**）。
- **真正壁垒**：10 大社媒平台各自奇葩且高频变动的 OAuth 审核、Token 刷新、视频转码上传、限流重试与接口适配（脏活累活护城河）+ 344 页先发 B2D SEO 矩阵 + 极速客服口碑。

---

## 六、总结与可借鉴点 / 避坑

- **最值得借鉴**：
  1. **B2D 顶级 SEO 蓝图**：`能力×平台二维 pSEO` + `官方 API 错误码词典（/errors/*）` + `查 ID/排期小工具（/free-tools/*）` + `竞品替代页` + `MCP/Agent Skills 落地页`，Day-Zero 开铺即可吃透 Google 与 AI 搜索；
  2. **定价三连招**：用“无限账号”打穿竞品按席位/账号收费痛点 + 中档只贵 `$10` 额度翻 3 倍强引导转化 + 昂贵上游 API 透明按倍率转嫁成本；
  3. **代码即证明**：面向开发者时，首屏真实终端 JSON + 中段一键复制的 SDK / MCP / Skills CLI 代码块比花哨插画更有说服力；
  4. **高毛利生态分发**：Zapier/Make/n8n/RapidAPI 上架 + Endorsely 30% 联盟（含一次性包）+ Crisp 分钟级创始人客服 + Hostinger VPS 省云账单。
- **避坑提醒**：
  1. 免费 Playground 工具（如 `social-media-poster`）未登录时必须给 **Mock 演示账号** 跑通实时 cURL 预览，绝不能报 `401` 让界面死掉；
  2. 切换 Monthly/Yearly 价格时务必联动检查下方年付提示文案，避免低级 UI Bug 劝退付费转化。

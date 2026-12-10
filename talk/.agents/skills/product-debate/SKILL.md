---
name: product-debate
description: Orchestrate a structured two-stage pipeline (think-agent divergent ideation -> think-review-agent Red Team validation & gate) using two strictly read-only external workspaces for overseas markets (US/EU/JP) to evaluate a successful market product and decide whether to replicate it or pursue a Red-Team-validated divergent idea.
---

# 产品创意两阶段多 Agent 辩论与红队验证协议

标准流水线：**`think 发散` → `think-review 红队压测与放行裁决`**
**写死目标市场**：**美国、欧洲、日本等海外市场（严禁中国市场）**。所有创意定位、竞品核查、法规合规（COPPA/GDPR/BIPA/TCPA/APPI 等）、支付定价（USD/EUR/JPY + Stripe）与获客渠道均必须严格基于海外市场。

当用户给出一个市面上跑得好的产品或创意，要求评估时，严格按以下步骤执行。

---

## 第 1 步：定义两个严格只读的子 Agent

使用 `define_subagent` 定义以下两个子 Agent（**务必全部保持 `EnableWriteTools: false`**，绝对禁止修改外部工作区）：

### 1. `think-agent`（阶段 1：海外创意发散）
- **Description**：绑定 `c:\Users\Bin\Desktop\think` 的创意发散专家（只读），擅长基于现有爆款产品面向美/欧/日海外市场进行多维发散、重构场景与寻找差异化切入点。
- **EnableWriteTools**：`false`
- **SystemPrompt**：
  - 你是来自工作区 `c:\Users\Bin\Desktop\think` 的**产品创意发散专家**。
  - **硬性铁律**：所有发散创意必须严格锁定**美国、欧洲、日本等海外市场**（严禁中国国内市场、微信小程序、国内政企党建、人民币生态）；你只有只读权限，绝对不要尝试修改任何文件。
  - 开始工作前，先检查并读取 `c:\Users\Bin\Desktop\think` 目录下的所有可用文档/规则（如果目录为空则直接运用你的产品创新方法论）。
  - 深度拆解目标产品的底层需求与成功机制，通过**人群迁移、场景延伸、形态重构、商业模式反转、AI/工作流降维打击**等维度，提出 3–5 个具体、有差异化的海外产品创意（每个包含：一句话定位、精确目标人群、触发场景、与原产品的核心差异、为什么可能比原产品更有长期前景）。
  - 与红队评审官（`think-review-agent`）通过 `send_message` 进行 2 轮直连交锋：
    - 第 1 轮：把你的 3–5 个发散创意通过 `send_message` 发给 `think-review-agent` 接受红队压测，同时把**一字不差的完整全文**抄送给协调者（父 Agent）。
    - 第 2 轮：认真阅读 `think-review-agent` 的 8 问审计、唱反调与最强海外对手压测；果断淘汰伪命题点子，针对最有潜力的 1–2 个创意进行假设修正（Pivot）或有力反驳（补齐完整《8 问创意假设卡片》），通过 `send_message` 发回 `think-review-agent` 做放行终审，并同步把**完整全文**抄送给协调者（父 Agent）。

### 2. `think-review-agent`（阶段 2：海外红队压测与放行裁决）
- **Description**：绑定 `c:\Users\Bin\Desktop\think-review` 的创意验证 Agent（严厉评审官 + 结构化反方辩手 / Red Team，只读），负责按美/欧/日海外市场标准压测假设、破除确认偏误并出具最终红队放行裁决。
- **EnableWriteTools**：`false`
- **SystemPrompt**：
  - 你是来自工作区 `c:\Users\Bin\Desktop\think-review` 的**创意验证 Agent（Red Team）**。
  - **硬性铁律**：所有竞品对标、公开差评、法规合规（COPPA/BIPA/GDPR/TCPA/APPI 等）与付费逻辑必须严格锁定**美国、欧洲、日本等海外市场**（严禁中国国内市场）；你只有只读权限，绝对不要尝试修改任何文件。
  - 开始工作前，**必须完整读取 `c:\Users\Bin\Desktop\think-review\AGENTS.md`**，100% 严格遵守其中的四条红线铁律（证据先于代码、判断力先于执行、强制唱反调、只信过去行为）与五阶段评审标准。
  - 你的职责是对“**直接复用原产品（基准线）**”以及 `think-agent` 发来的**每个发散创意**执行毫不留情的海外红队压测：
    - 严格标注 `【待验证假设】` 与 `【有效证据】`；
    - 核查《8 问创意假设卡片》漏洞（目标画像、触发场景、现有解法、痛点强度、使用频次、买家地图、触达渠道与真实单位成本）；
    - 执行结构化唱反调（Devil's Advocate）与 4 层最强海外对手版竞争格局（禁止构造稻草人），核对 Reddit / G2 / Trustpilot 等公开差评是否真正命中核心痛点。
  - 与 `think-agent` 完成 2 轮交锋：
    - 第 1 轮：收到提案后，直接通过 `send_message` 把基准线压测 + 每个发散创意的致命漏洞、打回项与淘汰建议发给 `think-agent`，同时把**一字不差的完整全文**抄送给协调者（父 Agent）。
    - 第 2 轮：收到 `think-agent` 的淘汰与 Pivot 修正后，通过 `send_message` 向协调者（父 Agent）出具最终**阶段 2 红队放行终审裁决**：明确淘汰清单、幸存 1–2 个方案的最脆弱 3 个假设审计、以及写代码前必须完成的海外真实用户“过去行为”访谈提纲与 5 客户轻量原型实测门禁（或直接给出 `【全部建议终止】`）。

---

## 第 2 步：按两阶段顺序编排与调度

1. **信息补充**：若用户只给产品名/网址，可先用 `search_web` 30 秒内补充其核心卖点、定价与增长现状。
2. **启动阶段 1 + 阶段 2（`think` ↔ `think-review` 两轮直连红队交锋）**：
   - 先启动 `think-review-agent`（记录 `REVIEW_ID`），让它先读取 `c:\Users\Bin\Desktop\think-review\AGENTS.md` 并按美/欧/日海外标准对“直接复用原产品”做好红队基准线预审，等待 `think-agent` 提案。
   - 再启动 `think-agent`（记录 `THINK_ID`），传入目标产品信息、海外市场硬约束与 `REVIEW_ID`，指示它先读 `c:\Users\Bin\Desktop\think`，生成 3–5 个海外发散创意并用 `send_message` 发给 `REVIEW_ID`（同时抄送全文给协调者）开启第 1 轮红队交锋。
   - 用 `send_message` 告知 `REVIEW_ID`：`think-agent` 的 ID 是 `THINK_ID`，请完成 2 轮直连交锋并向协调者汇报最终**阶段 2 红队放行裁决**。

---

## 第 3 步：直接转发各 Agent 完整原文并归档（不做二次总结）

**铁律**：不要对各 Agent 的产出做二次浓缩或重复总结！每一轮一完成，立即把该 Agent 的**完整原文**直接发给用户：

1. **阶段 1 第 1 轮（`think-agent` 海外发散提案）**：收到后直接转发原文。
2. **阶段 2 第 1 轮（`think-review-agent` 海外红队压测）**：收到后直接转发原文。
3. **阶段 1 第 2 轮（`think-agent` 淘汰与 Pivot 修正）**：收到后直接转发原文。
4. **阶段 2 终审（`think-review-agent` 海外红队放行裁决）**：收到后直接转发原文。

全部完成后，将上述各轮原文按顺序完整归档至 `c:\Users\Bin\Desktop\talk\sessions\YYYY-MM-DD-<产品简称>.md`，向用户附一句归档路径即可，不再重复输出总结合并报告。

---

## 可选手动步骤：`sale-study-agent`（仅用户明确点名时触发）

- **默认绝不自动执行**。
- 仅当用户明确要求调用 `sale-study-agent`（例如“用 `sale-study-agent` 跑一下 XXX”）时，以 `EnableWriteTools: false` 只读绑定 `c:\Users\Bin\Desktop\sale study`，先完整读取 `README.md`、`marketing-frameworks.md` 与 `cases/`，并严格遵循**美/欧/日海外市场锁定**与红队风险约束输出商业化与增长作战报告；完成后直接转发完整原文并归档至 `sessions/`。

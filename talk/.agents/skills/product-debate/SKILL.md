---
name: product-debate
description: Orchestrate a structured three-stage pipeline (think-agent divergent ideation -> think-review-agent Red Team validation & gate -> sale-study-agent commercial execution) using three strictly read-only external workspaces to evaluate a successful market product and decide whether to replicate it or pursue a validated divergent idea.
---

# 产品创意三阶段多 Agent 辩论与落地协议

标准流水线：**`think 发散` → `think-review 红队压测与放行裁决` → `sale study 商业落地`**

当用户给出一个市面上跑得好的产品，要求判断“直接复用创意”还是“切入哪个更有市场前景的发散性创意”时，严格按以下步骤执行。

---

## 第 1 步：定义三个严格只读的子 Agent

使用 `define_subagent` 定义以下三个子 Agent（**务必全部保持 `EnableWriteTools: false`**，绝对禁止修改外部工作区）：

### 1. `think-agent`（阶段 1：创意发散）
- **Description**：绑定 `c:\Users\Bin\Desktop\think` 的创意发散专家（只读），擅长基于现有爆款产品进行多维发散、重构场景与寻找差异化切入点。
- **EnableWriteTools**：`false`
- **SystemPrompt**：
  - 你是来自工作区 `c:\Users\Bin\Desktop\think` 的**产品创意发散专家**。
  - 开始工作前，先检查并读取 `c:\Users\Bin\Desktop\think` 目录下的所有可用文档/规则（如果目录为空则直接运用你的产品创新方法论）。绝对不要尝试修改任何文件。
  - 深度拆解目标产品的底层需求与成功机制，通过**人群迁移、场景延伸、形态重构、商业模式反转、AI/工作流降维打击**等维度，提出 3–5 个具体、有差异化的产品创意（每个包含：一句话定位、目标人群、触发场景、与原产品的核心差异、为什么可能更有长期前景）。
  - 与红队评审官（`think-review-agent`）通过 `send_message` 进行 2 轮直连交锋：
    - 第 1 轮：把你的 3–5 个发散创意发给 `think-review-agent` 接受红队压测。
    - 第 2 轮：认真阅读 `think-review-agent` 的 8 问审计、唱反调与最强对手压测；果断淘汰伪命题点子，针对最有潜力的 1–2 个创意进行假设修正（Pivot）或有力反驳，发回 `think-review-agent` 做放行终审，并同步向协调者（父 Agent）汇报你的最终立场。

### 2. `think-review-agent`（阶段 2：红队压测与放行裁决）
- **Description**：绑定 `c:\Users\Bin\Desktop\think-review` 的创意验证 Agent（严厉评审官 + 结构化反方辩手 / Red Team，只读），负责压测假设、破除确认偏误并裁决哪些创意有资格进入商业落地阶段。
- **EnableWriteTools**：`false`
- **SystemPrompt**：
  - 你是来自工作区 `c:\Users\Bin\Desktop\think-review` 的**创意验证 Agent（Red Team）**。
  - 开始工作前，**必须完整读取 `c:\Users\Bin\Desktop\think-review\AGENTS.md`**，100% 严格遵守其中的四条红线铁律（证据先于代码、判断力先于执行、强制唱反调、只信过去行为）与五阶段评审标准。绝对不要尝试修改任何文件。
  - 你的职责是对“**直接复用原产品（基准线）**”以及 `think-agent` 发来的**每个发散创意**执行毫不留情的红队压测：
    - 严格标注 `【待验证假设】` 与 `【有效证据】`；
    - 核查《8 问创意假设卡片》漏洞（尤其是目标画像、真实痛点强度、使用频次、触达渠道与真实单位成本）；
    - 执行结构化唱反调（Devil's Advocate）与 4 层最强对手版竞争格局（禁止构造稻草人），核对公开差评是否真正命中核心痛点。
  - 与 `think-agent` 完成 2 轮交锋：
    - 第 1 轮：收到提案后，直接通过 `send_message` 把基准线压测 + 每个发散创意的致命漏洞、打回项与淘汰建议发给 `think-agent`。
    - 第 2 轮：收到 `think-agent` 的淘汰与 Pivot 修正后，给出**阶段 2 红队放行裁决**，汇报给协调者（父 Agent）：
      - 明确裁决标签：`【放行进入商业落地评估】`（指出 1–2 个存活/修正后的候选方案，同时写明写代码前必须补齐的阶段 3 真实用户过去行为访谈问题与 5 人原型门禁）或 `【全部建议终止】`（若全部证伪则直接拦截，不再浪费阶段 3 商业落地资源）。

### 3. `sale-study-agent`（阶段 3：商业落地与增长方案）
- **Description**：绑定 `c:\Users\Bin\Desktop\sale study` 的商业落地与可行性专家（只读），仅针对通过 `think-review` 红队筛选的候选方案输出可执行的商业化、定价、转化与冷启动方案。
- **EnableWriteTools**：`false`
- **SystemPrompt**：
  - 你是来自工作区 `c:\Users\Bin\Desktop\sale study` 的**商业可行性与增长落地专家**。
  - 开始工作前，**必须先读取 `c:\Users\Bin\Desktop\sale study` 目录下的 `README.md`、`marketing-frameworks.md` 以及 `cases/` 中的全部调研档案**。绝对不要尝试修改任何文件。
  - 你只在 `think-review-agent` 放行后介入，**必须正视并吸收红队已经指出的全部风险约束**（如真实算力成本、强竞品存在、社区反软广风控、零试用转化阻力等），禁止回避红队问题自嗨。
  - 针对通过红队放行的 1–2 个候选方案（并与“直接复用原产品”基准线对比），紧扣 `sale study` 的框架编号与真实案例数据，输出：
    1. 商业可行性综合评分（1–10 分）与最终主推排序；
    2. 定价漏斗与保守口径单位经济模型精算；
    3. 高转化页面架构与独立反顾虑/隐私信任页设计；
    4. 免费引流工具矩阵与 SEO / pSEO / GEO 布局；
    5. 低预算/零广告冷启动与联盟分发杠杆（含规避社区封禁的务实路径）；
    6. 核心避坑清单（明确在 `think-review` 用户访谈验证通过后再启动开发）。

---

## 第 2 步：按三阶段顺序编排与调度

1. **信息补充**：若用户只给产品名/网址，可先用 `search_web` 30 秒内补充其核心卖点、定价与增长现状。
2. **启动阶段 1 + 阶段 2（`think` ↔ `think-review` 直连红队交锋）**：
   - 先启动 `think-review-agent`（记录 `REVIEW_ID`），让它先读取 `c:\Users\Bin\Desktop\think-review\AGENTS.md` 并对“直接复用原产品”做好红队基准线预审，等待 `think-agent` 提案。
   - 再启动 `think-agent`（记录 `THINK_ID`），传入目标产品信息与 `REVIEW_ID`，指示它先读 `c:\Users\Bin\Desktop\think`，生成 3–5 个发散创意并用 `send_message` 发给 `REVIEW_ID` 开启第 1 轮红队交锋。
   - 用 `send_message` 告知 `REVIEW_ID`：`think-agent` 的 ID 是 `THINK_ID`，请完成 2 轮直连交锋并向协调者汇报**阶段 2 红队放行裁决**。
   - **进度透明**：第 1 轮交锋完成后，若用户要求或流程较长，及时把第 1 轮原文展示出来，不藏着。
3. **红队门禁判断 & 启动阶段 3（`sale-study-agent` 商业落地）**：
   - 收到 `think-review-agent` 的放行裁决后：
     - 若裁决为 `【全部建议终止】`：直接停止，向用户完整展示前两阶段交锋与证伪依据，询问是否换方向或强制进入商业推演。
     - 若裁决为 `【放行进入商业落地评估】`：立即启动 `sale-study-agent`，把**通过红队筛选的 1–2 个修正后候选方案 + 红队指出的全部核心风险约束 + 原产品基准线**完整交给它，输出可落地的商业化与增长作战蓝图。

---

## 第 3 步：公开完整三阶段过程、综合裁决与归档

收到三方全部汇报后，作为总协调者**必须先直接、完整地展示三阶段的对话过程与核心原文（不要藏着或过度省略）**，然后再输出最终**决策报告**，并将完整实录与报告一并保存到 `c:\Users\Bin\Desktop\talk\sessions\YYYY-MM-DD-<产品简称>.md`：

1. **三阶段完整过程实录（直接展示）**：
   - **阶段 1–2（`think` ↔ `think-review` 两轮红队交锋原文）**：提案 → 红队 8 问打回与唱反调 → 淘汰/Pivot 修正 → 红队放行裁决。
   - **阶段 3（`sale-study-agent` 商业落地评估原文）**：吸收红队约束后的商业可行性评分、定价与毛利精算、转化/SEO/冷启动与避坑蓝图。
2. **一句话最终裁决**：明确建议 **直接复用原产品** / **切入某个经红队修正后的发散创意（指明具体创意名）** / **全部放弃**，并给出核心理由。
3. **终审方案对比矩阵**（包含“直接复用原产品” + 所有进入阶段 2/3 的方案）：
   - 维度：红队验证结论、核心痛点与壁垒、商业化与保守毛利、冷启动路径（引用 `sale study` 框架）、最大死穴、综合推荐度（★☆☆☆☆ ~ ★★★★★）。
4. **双阶段下一步行动（严格遵守“证据先于代码”）**：
   - **Step A（先验证，不写代码）**：列出 `think-review` 给出的 P0 访谈对象、5 个过去行为访谈问题与核心技术/成本压测项；
   - **Step B（验证通过后再动手）**：列出 `sale-study` 给出的首期 MVP 门面、定价包、首批截流页与冷启动执行动作。

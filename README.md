# Product Agent — 产品创意三阶段协作规则库

本仓库按 Agent 分目录存放一套完整的产品创意验证与商业落地多 Agent 规则体系，标准协作流水线为：

> **`talk` 总协调调度** → **`think` 需求挖掘与发散** → **`think-review` 红队压测与放行裁决** → **`sale-study` 商业落地与增长**

---

## 目录与 Agent 分工（共 4 个 Agent）

| 目录 | Agent 角色 | 核心职责 | 包含文件 |
| :--- | :--- | :--- | :--- |
| [`talk/`](./talk/) | **总协调者与最终决策官**（Talk Hub） | 接收参考产品，按三阶段流水线调度其余 3 个只读子 Agent 多轮对抗与推演，产出最终决策报告 | `AGENTS.md`、`README.md`、`.agents/skills/product-debate/SKILL.md` |
| [`think/`](./think/) | **阶段 1：创意发散与需求挖掘专家**（`think-agent`） | 拆解成熟产品底层需求，进行多维出海 SEO 需求挖掘、词汇拓展与差异化变体发散 | `出海SEO需求挖掘与词汇拓展Agent规则.md` |
| [`think-review/`](./think-review/) | **阶段 2：创意验证与红队把关官**（`think-review-agent`） | 执行 8 问假设卡片、结构化唱反调、4 层最强对手格局、访谈防偏误与出口放行裁决 | `AGENTS.md` |
| [`sale-study/`](./sale-study/) | **阶段 3：商业落地与增长专家**（`sale-study-agent`） | 基于营销框架与单站案例库，输出单位经济精算、定价漏斗、SEO/pSEO/GEO 与冷启动打法 | `README.md`、`marketing-frameworks.md`、`cases/*.md` |

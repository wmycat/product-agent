# Talk — 跨工作区多 Agent 产品创意辩论中枢

本工作区用于按两阶段流水线调度外部工作区的**严格只读** Agent 进行海外（美/欧/日）产品创意发散与红队压测，帮助你判断：**面对市面上跑得好的产品，应该直接复用创意，还是切入经得起红队压测的海外发散性创意。**

## 标准两阶段流水线

**`think 发散` → `think-review 红队压测与放行裁决`**

> **硬性市场锁定**：仅限**美国、欧洲、日本等海外市场**，严禁中国国内市场。

## 工作区角色分工

| 阶段 / 角色 | 对应目录 | 权限 | 职责 |
| :--- | :--- | :--- | :--- |
| **总协调者（主 Agent）** | `c:\Users\Bin\Desktop\talk` | 读写本目录 | 主持两阶段流转、直接转发各 Agent 完整原文（不做二次总结）并归档到 `sessions/` |
| **阶段 1：创意发散专家（`think-agent`）** | `c:\Users\Bin\Desktop\think` | **严格只读** | 拆解原产品底层机制，面向美/欧/日提出 3–5 个差异化创意并响应红队质疑做淘汰/Pivot |
| **阶段 2：红队验证把关官（`think-review-agent`）** | `c:\Users\Bin\Desktop\think-review` | **严格只读** | 执行 8 问假设审计、结构化唱反调、最强海外对手格局与差评核对，出具放行裁决与访谈门禁 |
| **按需手动触发：商业落地专家（`sale-study-agent`）** | `c:\Users\Bin\Desktop\sale study` | **严格只读** | **默认不自动跑**；仅在用户明确点名时启动，结合营销框架库与案例库输出海外商业落地与增长方案 |

> **安全保证**：所有外部子 Agent 均以 `EnableWriteTools: false` 只读模式运行，**绝不会修改** `think`、`think-review` 和 `sale study` 中的任何文件。

## 使用前检查（仅需设置一次）

在 Antigravity 的 **Settings** 中确认：
- **Non-Workspace File Access**：设为 `allow`（或 `ask`），以便本工作区的子 Agent 能只读访问外部三个工作区目录。

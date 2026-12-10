# Talk — 跨工作区多 Agent 产品创意辩论中枢

本工作区用于按三阶段流水线调度另外三个工作区的**严格只读** Agent 进行创意发散、红队压测与商业落地推演，帮助你判断：**面对市面上跑得好的产品，应该直接复用创意，还是切入更有市场前景且经得起压测的发散性创意。**

## 标准三阶段流水线

**`think 发散` → `think-review 红队压测与放行裁决` → `sale study 商业落地`**

## 工作区角色分工

| 阶段 / 角色 | 对应目录 | 权限 | 职责 |
| :--- | :--- | :--- | :--- |
| **总协调与最终裁决（主 Agent）** | `c:\Users\Bin\Desktop\talk` | 读写本目录 | 主持三阶段流转、完整公开对话过程、综合输出最终裁决并归档到 `sessions/` |
| **阶段 1：创意发散专家（`think-agent`）** | `c:\Users\Bin\Desktop\think` | **严格只读** | 拆解原产品底层机制，提出 3–5 个差异化创意并响应红队质疑做淘汰/Pivot |
| **阶段 2：红队验证把关官（`think-review-agent`）** | `c:\Users\Bin\Desktop\think-review` | **严格只读** | 执行 8 问假设审计、结构化唱反调、最强对手格局与差评核对，裁决放行或终止 |
| **阶段 3：商业落地专家（`sale-study-agent`）** | `c:\Users\Bin\Desktop\sale study` | **严格只读** | 仅针对红队放行方案，结合营销框架库与案例库输出定价、毛利、SEO 与冷启动蓝图 |

> **安全保证**：三个外部子 Agent 均以 `EnableWriteTools: false` 只读模式运行，**绝不会修改** `think`、`think-review` 和 `sale study` 中的任何文件；你在那三个工作区新增的任何文档、规则或案例，下次都会自动读取生效。

## 使用前检查（仅需设置一次）

在 Antigravity 的 **Settings** 中确认：
- **Non-Workspace File Access**：设为 `allow`（或 `ask`），以便本工作区的子 Agent 能只读访问 `Desktop\think`、`Desktop\think-review` 和 `Desktop\sale study`。

## 日常使用方式

1. 在 Antigravity 中打开工作区 `c:\Users\Bin\Desktop\talk`。
2. 直接发送一个市面上跑得好的产品（名字、网址或简介即可），例如：
   - “评估一下 `wowkeywords.com`，按三阶段流程跑一遍。”
   - “最近看到一个叫 XXX 的产品很火，主要做……，让 think、think-review 和 sale study 依次讨论一下。”
3. 主 Agent 会按 `think → think-review → sale study` 调度完成全部交锋与推演，**完整展示各阶段对话原文**，输出最终裁决报告并归档到 `sessions/` 目录。

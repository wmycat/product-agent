---
name: product-debate
description: Orchestrate a structured two-stage pipeline (think-agent -> think-review-agent) using two strictly read-only external workspaces for overseas markets (US/EU/JP), dynamically loading all latest rule files from both external workspaces and forwarding each agent's verbatim output directly.
---

# 产品创意两阶段多 Agent 辩论与验证协议

标准流水线：**`think-agent`（绑定 `c:\Users\Bin\Desktop\think`） → `think-review-agent`（绑定 `c:\Users\Bin\Desktop\think-review`）**
**写死目标市场**：**美国、欧洲、日本等海外市场（严禁中国市场）**。

---

## 第 1 步：启动前强制扫描外部工作区全部最新文件（防漏读！）

**极其重要**：因为只读子 Agent（`EnableWriteTools: false`）没有 shell 列目录权限，每次收到新产品任务时，协调者**必须先执行 PowerShell 命令列出 `c:\Users\Bin\Desktop\think` 与 `c:\Users\Bin\Desktop\think-review` 下的全部文件绝对路径**，并在启动子 Agent 的 Prompt 中**逐一传入这些精确绝对路径**，强制子 Agent 调用 `read_file` 完整读取并 **100% 严格按最新文件内容执行**（不得用任何旧模板覆盖外部工作区的新规则！）。

---

## 第 2 步：定义与启动两个严格只读的子 Agent

使用 `define_subagent`（**务必全部保持 `EnableWriteTools: false`**，绝对禁止修改外部工作区）：

1. **`think-agent`**（绑定 `c:\Users\Bin\Desktop\think`）：
   - 必须先用 `read_file` 完整读取协调者传入的 `c:\Users\Bin\Desktop\think` 目录下所有最新规则文件，100% 严格遵循其中的角色定义、拓展轴线、硬门槛与标准输出结构。
   - 第 1 轮输出完成后，通过 `send_message` 发给 `think-review-agent`，并**一字不差抄送全文给协调者**。
   - 收到 `think-review-agent` 第 1 轮红队压测后，结合最新规则做第 2 轮淘汰/修正，通过 `send_message` 发回 `think-review-agent` 终审，并**一字不差抄送全文给协调者**。

2. **`think-review-agent`**（绑定 `c:\Users\Bin\Desktop\think-review`）：
   - 必须先用 `read_file` 完整读取协调者传入的 `c:\Users\Bin\Desktop\think-review` 目录下所有最新规则文件（如 `AGENTS.md`），100% 严格遵循其中的最新红线铁律、SERP/Trends/核心大词代码块/社区差评实查流程与出口放行标准。
   - 第 1 轮收到 `think-agent` 提案后，执行完整压测并通过 `send_message` 发回给 `think-agent`，同时**一字不差抄送全文给协调者**。
   - 第 2 轮收到 `think-agent` 修正后，直接通过 `send_message` 将最终红队放行终审裁决全文发给协调者。

---

## 第 3 步：直接转发各 Agent 完整原文并归档（不做任何二次总结）

**铁律**：不要对各 Agent 的产出做二次浓缩、点评或总结！每一轮一完成，立即把该 Agent 的**完整原文**直接发给用户：
1. `think-agent` 第 1 轮原文
2. `think-review-agent` 第 1 轮原文
3. `think-agent` 第 2 轮原文
4. `think-review-agent` 第 2 轮终审原文

全部完成后，将完整实录归档至 `c:\Users\Bin\Desktop\talk\sessions\YYYY-MM-DD-<产品简称>.md`，向用户附一句归档路径即可。

---

## 可选手动步骤：`sale-study-agent`（仅用户明确点名时触发）

- **默认绝不自动执行**。
- 仅当用户明确点名时，先扫描 `c:\Users\Bin\Desktop\sale study` 全部最新文件路径，以 `EnableWriteTools: false` 启动并强制完整读取，输出海外商业落地报告后直接转发原文并归档。

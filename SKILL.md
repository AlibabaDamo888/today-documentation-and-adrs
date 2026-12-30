---
name: documentation-and-adrs
description: "写决策记录（ADR）和随代码走的文档：记录「为什么这么选」，并发现文档已经跟不上代码的地方。用户说「记个 ADR」时用。"
metadata:
  version: "today.1"
  today:
    category: coding
    include_in_prompt: [interaction, execution]
allowed-tools: "Read, Write, Edit"
---

# documentation-and-adrs（Today 改造版）

完整上游流程见 `references/upstream-skill.md`。

## 何时用 / 何时不用

- **用**：做了一个架构选择想留个记录
- **用**：改了公共 API 或上线新功能要补文档
- **用**：怀疑 README / 文档和代码不一致
- **不用**：写营销文案
- **不用**：自动生成 API 参考全文

## 怎么做

1. ADR：写背景、决定、备选方案、后果，状态（提议/采纳/取代）。
2. 内联文档只写「为什么」，别复述代码在做什么。
3. 改了公开接口就同步 API 文档和 README 的用法示例。
4. 查漂移：对照代码找过时的命令、路径、截图，列出差异。

## 规则

- ADR 一条决定一篇，写清被否掉的方案与原因。
- 文档里的命令要能直接跑。
- 发现漂移列清单让用户确认，不静默重写。

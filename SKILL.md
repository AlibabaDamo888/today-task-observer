---
name: task-observer
description: "任务观察员：把工作中的纠正、重复流程和判断，记成带出处的「观察条目」，攒够证据再提议改技能；改动先暂存待批。用户说「记一下这个纠正 / 把这条经验写成 skill 更新」时用。不用于直接改技能文件。"
metadata:
  version: "today.1"
  today:
    category: workflow
    include_in_prompt: [interaction, execution]
allowed-tools: "Read, Write, Bash"
---

# task-observer（任务观察员 · Today 改造版）

流程与字段读 `references/upstream-skill.md`，脚本在 `scripts/`。

## 何时用 / 何时不用

- **用**：用户在任务里纠正了做法、同一种活反复出现、出现值得沉淀的判断——记成一条观察。
- **不用**：直接改 SKILL.md / 改规则（先暂存，等批准）；记日记。

## 一条观察长什么样

- `id`（顺序编号）、`date`、`type`（correction / repetition / judgement）
- `title` 一句（≤ 40 字）
- `source`：发生在哪（对话、文件、任务）
- `evidence`：原话或原文片段（短引）
- `status`：open / parked / promoted / dropped
- `target`：可能影响哪个技能/文件

## 流程

1. 判断类型：纠正 vs 重复 vs 判断。
2. 查重：先扫一眼已有的 open 条目，别重复记。
3. 写：用 `bash scripts/new-observation.sh <slug> [workspace]` 建条目（会防空、防重复）。
4. 攒：同一 target 有 2–3 条且被重复实践 → 提议改成技能补丁，等用户点头再动。

## 规则

- 只记有出处的：没原话不记。
- 观察是证据，不是判决；别一条就改规则。
- 不记用户隐私（名字、账号、健康）进观察。

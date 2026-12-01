---
title: "Agent Harness"
slug: "agent-harness"
date: "2026-12-01"
updated: "2026-12-01"
category: "机器人学习"
tags: "Agent Harness, Robotics, Evaluation"
summary: "围绕执行、失败诊断、改进和回归验证，整理机器人 Agent 的系统设计与实验笔记。"
cover: "/legacy-assets/assets/images/background2.png"
top: false
published: true
---

# Agent Harness

这是一个持续更新的学习入口。当前先建立问题清单与记录结构；未完成的阅读和实验明确标为待做。

## 学习主线

围绕“执行 → 评估 → 失败诊断 → 提议改进 → 回归验证 → 保留或回滚”整理笔记。重点记录系统如何管理状态、调用技能、保存证据，以及如何判断改进是否有效。

## 准备问题

- 执行接口需要哪些观测、状态、动作定义和时间信息？
- 任务进行中、等待验证、恢复、完成和终止之间如何转移？
- 如何区分失败检测、原因假设与已被实验证实的根因？
- 哪些问题适合修正工具或调度，哪些需要数据和模型更新？
- 如何避免修改评价标准带来虚假的进步？
- 长任务恢复时，哪些历史状态可信，哪些需要重新观测？

## 实验记录模板

每次迭代记录：任务与初始条件、代码/模型版本、原始证据、原因假设、修改内容、对照组、预算、结果、回归影响、保留或回滚理由。

结果栏区分“未运行”“证据不足”“有效”“无效”；一次成功不直接代表跨任务泛化。

## 待读入口

- [ENPIRE：论文](https://arxiv.org/abs/2606.19980) · [作者代码](https://github.com/NVlabs/ENPIRE)
- [123 轮机器人自主改进的经验报告](https://arxiv.org/abs/2609.31760)
- [Anthropic：长任务 Harness 设计](https://www.anthropic.com/research/harness-design-long-running-apps)

以上为阅读入口，后续逐篇补充方法、证据和局限。

## 下一步

- [ ] 画出最小执行与评价闭环。
- [ ] 整理一个失败案例及可证伪的原因假设。
- [ ] 对比固定重试、规则恢复与 Agent 恢复。
- [ ] 写一份包含旧任务回归的改进报告。

## 已完成的原理文档

- [Agentic Robotics Harness：核心原理、系统设计与前沿工作](https://suhao07.github.io/#/articles/agentic-robotics-harness-principles)
- [Mobile Manipulation RSI：核心原理、相关工作与实验设计](https://suhao07.github.io/#/articles/robotics-rsi-related-work)

## 主题导航

- [Agent Harness](https://suhao07.github.io/#/articles/agent-harness)
- [VLA/WAM](https://suhao07.github.io/#/articles/vla-wam)
- [Mobile Manipulation](https://suhao07.github.io/#/articles/mobile-manipulation)
- [论文阅读](https://suhao07.github.io/#/articles/paper-reading)

## 编辑与同步

[Notion 对应笔记](https://app.notion.com/p/4280a24ea13e8183b2dbdaa3d1d0eee9?pvs=204)（需要访问权限）。首次内容同步于 2026-12-01；后续按指令核对差异后发布，未启用自动双向同步。

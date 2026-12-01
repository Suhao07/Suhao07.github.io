---
title: "论文阅读"
slug: "paper-reading"
date: "2026-12-01"
updated: "2026-12-01"
category: "机器人学习"
tags: "Paper Reading, Robotics, Research"
summary: "按问题、方法、证据、局限与复现实验整理机器人学习论文。"
cover: "/legacy-assets/assets/images/background2.png"
top: false
published: true
---

# 论文阅读

本页维护机器人学习与具身 Agent 的阅读队列。列入队列不代表已经精读或复现；每篇笔记需要显式记录阅读深度和证据来源。

## 阅读卡模板

- **论文信息：** 标题、作者、原始链接、版本日期；会议状态单独核实。
- **阅读状态：** 待读 / 摘要与图表 / 方法精读 / 代码检查 / 部分复现。
- **研究问题：** 具体要解决什么，为什么已有方法不够？
- **方法：** 输入输出、核心模块、训练目标、数据与执行接口。
- **证据：** 对照组、预算、数据划分、指标和消融是否支持结论？
- **局限：** 失败案例、任务范围、算力/真机成本及未公开部分。
- **自己的判断：** 区分作者结论、个人推测和实测结果。
- **下一步实验：** 一个可证伪假设、最小对照和验收标准。

## 初始阅读队列

| 工作 | 主要阅读问题 | 状态 |
| --- | --- | --- |
| [ENPIRE](https://arxiv.org/abs/2606.19980) | 怎样建立可重复的机器人改进实验？ | 待读 |
| [123 轮改进报告](https://arxiv.org/abs/2609.31760) | 为什么局部改进没有累计成任务成功？ | 待读 |
| [RECAP](https://arxiv.org/abs/2511.14759) | 部署经验与纠偏如何用于模型学习？ | 待读 |
| [AW-0](https://arxiv.org/abs/2610.30136) | 程序、预测与动作如何结合？ | 待读 |
| [LIBERO-RECOVER](https://arxiv.org/abs/2609.05178) | 如何独立测量失败恢复能力？ | 待读 |
| [RAFAIL](https://arxiv.org/abs/2609.18324) | 任务相关关系如何帮助检测失败？ | 待读 |
| [OpenVLA-OFT](https://arxiv.org/abs/2502.19645) | 动作表示与执行效率如何权衡？ | 待读 |
| [AG-WAM](https://arxiv.org/abs/2611.32722) | 注意力引导带来的收益如何验证？ | 待读 |

## 比较时统一记录

任务与初始分布、机器人本体、训练数据规模、预训练资源、推理硬件、交互/重试预算、成功定义、真实与仿真结果。

不把不同论文的单个成功率直接排榜；先检查这些条件是否可比。

## 下一步

- [ ] 完成 ENPIRE 与 123 轮报告的对照阅读卡。
- [ ] 为一篇论文核对代码、模型和数据的实际可用性。
- [ ] 选择一个能在现有资源上检验的小结论。
- [ ] 将读后问题链接回对应主题页。

## 已完成的原理文档

- [Agentic Robotics Harness：核心原理、系统设计与前沿工作](https://suhao07.github.io/#/articles/agentic-robotics-harness-principles)
- [Mobile Manipulation RSI：核心原理、相关工作与实验设计](https://suhao07.github.io/#/articles/robotics-rsi-related-work)

## 主题导航

- [Agent Harness](https://suhao07.github.io/#/articles/agent-harness)
- [VLA/WAM](https://suhao07.github.io/#/articles/vla-wam)
- [Mobile Manipulation](https://suhao07.github.io/#/articles/mobile-manipulation)
- [论文阅读](https://suhao07.github.io/#/articles/paper-reading)

## 编辑与同步

[Notion 对应笔记](https://app.notion.com/p/4280a24ea13e81868486ea338a8d8b39?pvs=204)（需要访问权限）。首次内容同步于 2026-12-01；后续按指令核对差异后发布，未启用自动双向同步。

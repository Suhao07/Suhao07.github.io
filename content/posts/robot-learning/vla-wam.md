---
title: "VLA/WAM"
slug: "vla-wam"
date: "2026-12-01"
updated: "2026-12-01"
category: "机器人学习"
tags: "VLA, WAM, Robot Learning"
summary: "整理视觉语言动作模型、世界动作模型的动作表示、训练、部署与反馈学习。"
cover: "/legacy-assets/assets/images/background2.png"
top: false
published: true
---

# VLA/WAM

这是 VLA/WAM 的持续学习入口，先整理研究问题与实验框架，后续补充论文阅读和可复现结果。

## 研究范围

围绕视觉、语言、本体状态与动作之间的接口组织笔记。本栏 WAM 指 World Action Model；阅读具体工作时单独记录其定义、预测对象及推理流程，避免把不同模型都归为同一种架构。

## 动作表示与执行

- 坐标系、单位、绝对或增量动作、夹爪通道如何定义？
- action chunk 的长度、执行步数和重新观察频率如何选择？
- 动作生成吞吐与机器人闭环响应延迟分别如何测量？
- Direct、回归、离散 token、Diffusion/Flow Matching 的对照如何保持公平？
- 训练中的未来信息是否泄漏到部署输入？

## 学习与数据

分别记录示范、自主 rollout、失败片段和人工纠偏的来源与用途。整理 BC、SFT、价值学习及 RL 的训练目标、数据需求和评价方式；不把所有失败动作当作正确示范。

模型更新实验需记录旧任务退化、新物体/场景泛化、计算成本与数据划分。

## WAM 阅读问题

- 预测的是图像、潜在状态、动作，还是它们的组合？
- 未来预测用于训练辅助、候选动作评分，还是部署时的直接规划？
- 预测误差如何影响接触任务和长时决策？
- 去掉预测分支后，任务成功率和推理开销如何变化？

## 待读入口

- [OpenVLA-OFT](https://arxiv.org/abs/2502.19645)
- [π*0.6 / RECAP](https://arxiv.org/abs/2511.14759)
- [Agentic World Action Models](https://arxiv.org/abs/2610.30136)
- [AG-WAM](https://arxiv.org/abs/2611.32722)
- [LeRobot 数据格式文档](https://huggingface.co/docs/lerobot/lerobot-dataset-v3)

## 下一步

- [ ] 画出一个模型从观测到动作的张量与时间流程。
- [ ] 检查一个 episode 的图像、状态和动作对齐。
- [ ] 比较两种动作表示或执行 chunk 设置。
- [ ] 写出失败数据进入训练的具体路径及评价标准。

## 主题导航

- [Agent Harness](https://suhao07.github.io/#/articles/agent-harness)
- [VLA/WAM](https://suhao07.github.io/#/articles/vla-wam)
- [Mobile Manipulation](https://suhao07.github.io/#/articles/mobile-manipulation)
- [论文阅读](https://suhao07.github.io/#/articles/paper-reading)

## 编辑与同步

[Notion 对应笔记](https://app.notion.com/p/4280a24ea13e813db805d43663b8982b?pvs=204)（需要访问权限）。首次内容同步于 2026-12-01；后续按指令核对差异后发布，未启用自动双向同步。

---
title: "Mobile Manipulation"
slug: "mobile-manipulation"
date: "2026-12-01"
updated: "2026-12-01"
category: "机器人学习"
tags: "Mobile Manipulation, Planning, ROS2"
summary: "从导航走向操作，整理移动底盘与机械臂协同、任务规划、接触与失败恢复。"
cover: "/legacy-assets/assets/images/background2.png"
top: false
published: true
---

# Mobile Manipulation

本栏围绕“移动到可操作位置，再完成抓取、搬运与放置”的任务链建立学习笔记。已有导航知识与需要补充的操作知识分开记录。

## 从导航到操作

- 如何判断底盘到达的位置对机械臂可达、可见且具有操作余量？
- 任务图如何连接导航、观察、接近、抓取、搬运与放置？
- 底盘与机械臂分阶段规划和联合规划分别需要什么证据支持？
- 场景变化后，应当重定位、重观测、重规划还是重抓？

## 基础知识清单

- 相机、底盘、机械臂基座、末端和物体坐标系及变换链。
- 运动学、逆运动学、可达性、碰撞检测与轨迹约束。
- 夹爪或吸盘状态、接触、滑落与物体稳定放置。
- ROS2 消息时间戳、TF、传感器同步与动作反馈。
- 模仿学习策略与传统规划/控制的接口。

## 失败案例记录

| 阶段 | 需要记录的证据 | 待验证问题 |
| --- | --- | --- |
| 导航接近 | 底盘位姿、目标位置、可达区域 | 到达目标是否同时满足操作需求？ |
| 目标观测 | 多视角图像、深度、时间戳 | 遮挡、误识别和标定偏差如何区分？ |
| 抓取抬升 | 末端轨迹、物体运动、可用接触反馈 | 是空抓、滑落还是抓取姿态错误？ |
| 搬运放置 | 物体最终位置、释放与稳定时间 | 末端到位是否等于任务完成？ |

表格是观察框架，不把没有传感器支持的判断当作测量事实。

## 最小实验计划

选定一个操作环境与可重复初始条件，先跑固定策略，再加入位置偏移、遮挡等扰动。分别评价首次成功、条件恢复成功、总任务成功、碰撞、耗时和干预次数。

先做单臂 pick-and-place，再逐步增加底盘移动与长任务链。实验状态：待执行。

## 待读入口

- [LIBERO-RECOVER](https://arxiv.org/abs/2609.05178)
- [RAFAIL：操作失败检测](https://arxiv.org/abs/2609.18324)
- [ENPIRE：真实机器人实验闭环](https://research.nvidia.com/labs/gear/enpire/)

## 下一步

- [ ] 画出坐标链与动作接口。
- [ ] 明确抓取和放置成功的可观察条件。
- [ ] 完成一个操作 baseline。
- [ ] 对比恢复策略，并检查整条任务链的退化。

## 已完成的原理文档

- [Agentic Robotics Harness：核心原理、系统设计与前沿工作](https://suhao07.github.io/#/articles/agentic-robotics-harness-principles)
- [Mobile Manipulation RSI：核心原理、相关工作与实验设计](https://suhao07.github.io/#/articles/robotics-rsi-related-work)

## 主题导航

- [Agent Harness](https://suhao07.github.io/#/articles/agent-harness)
- [VLA/WAM](https://suhao07.github.io/#/articles/vla-wam)
- [Mobile Manipulation](https://suhao07.github.io/#/articles/mobile-manipulation)
- [论文阅读](https://suhao07.github.io/#/articles/paper-reading)

## 编辑与同步

[Notion 对应笔记](https://app.notion.com/p/4280a24ea13e817a997ade83f793c3c0?pvs=204)（需要访问权限）。首次内容同步于 2026-12-01；后续按指令核对差异后发布，未启用自动双向同步。

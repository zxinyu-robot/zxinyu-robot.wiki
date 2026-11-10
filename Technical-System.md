# Technical System

## System Overview

真实环境中的自主机器人系统由以下层次组成：

1. 感知与状态估计
2. 空间状态与地图
3. 任务编排与运行时
4. 规划与控制
5. 安全监督与故障恢复
6. 多机器人协同与边云通信
7. 数据回流与具身学习

## Cross-Project Relationship

- Spatial state: [ForkSpatial-Runtime-Engine](https://github.com/zxinyu-robot/ForkSpatial-Runtime-Engine)
- Map foundation: [spatial-map-foundation](https://github.com/zxinyu-robot/spatial-map-foundation)
- Navigation: [quadruped-crossfloor-nav-ws](https://github.com/zxinyu-robot/quadruped-crossfloor-nav-ws)
- Recovery: [legged-navigation-runtime](https://github.com/zxinyu-robot/legged-navigation-runtime)
- Multi-robot systems: [swarm-adapter-foundation](https://github.com/zxinyu-robot/swarm-adapter-foundation)
- Embodied learning: [embodied-learning-baselines-](https://github.com/zxinyu-robot/embodied-learning-baselines-)

## Core Question

How can an autonomous system represent its state, organize behavior, recover from uncertainty, and coordinate with other agents in real environments?

## Design Boundary

High-level semantics may propose goals and actions, but execution remains constrained by metric planning, safety supervision, recovery policy, and the robot's final control layer.

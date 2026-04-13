# ClawOnDuty 介绍

英文版：[clawonduty-introduction.en.md](clawonduty-introduction.en.md)

ClawOnDuty 现在可以理解为一个面向单工作区的值守运行时，而不是一份单独的 skill 说明。

它当前主要解决的是这样一类场景：

- 一个工作区需要持续推进
- OpenClaw 需要承担操作员侧的控制与观察职责
- Codex 需要承担实际执行职责
- companion 需要在 visible duty 中帮助连接真实的 VS Code 工作区

从用户角度看，ClawOnDuty 更像是把一个项目切换到“值守模式”：

1. 选择目标工作区
2. 启动值守 runtime
3. 让 Codex 继续执行工作
4. 通过 OpenClaw 和 ClawOnDuty 观察、推进和控制整个过程

当前公开仓库只提供用户文档与正式发布产物，不提供源码。

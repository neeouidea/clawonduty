# ClawOnDuty 功能介绍

ClawOnDuty 是一个面向工作区值守场景的本地 runtime，用来协调 OpenClaw、Codex 和 VS Code companion。

它当前的核心职责包括：

- 启动和停止 detached workspace runtime
- 维护 runtime 与 round 状态
- 提供 pause、resume、redirect、stop 等操作员控制动作
- 向 OpenClaw 暴露 browser-chat 适配入口
- 协调 visible duty 与 background duty 两种工作模式

当前支持的工作模式：

- `visible_duty`
- `background_duty`

当前公开发布口径：

- 本仓库只公开提供用户文档
- 当前不在这里发布 runtime 或 companion 的二进制
- 二进制公开发布推迟到合规的闭源打包链路完成后
- 项目按闭源专有软件分发

建议继续阅读：

- [使用指南](usage-guide.zh-CN.md)
- [发布与安装指南](release-guide.zh-CN.md)
- [ClawOnDuty 介绍](clawonduty-introduction.md)

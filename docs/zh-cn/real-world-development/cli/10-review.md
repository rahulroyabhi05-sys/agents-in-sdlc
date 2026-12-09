---
title: "第 10 课 - 总结与后续步骤"
description: "回顾 Copilot CLI 工作流、两个拉取请求、可复用的自定义配置和更多资源。"
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

你已在 Tailspin Toys 的连续工作流中使用 GitHub Copilot CLI。你：

- 准备了 Codespace、安装 Copilot CLI、探索项目并找到预先创建的筛选议题。
- 为游戏添加星级评分，在转发的浏览器中检查结果，并手动合并了首个拉取请求（PR）。
- 从筛选议题开始，在 Plan 模式中确定方案、在 Autopilot 模式中构建，并在 Interactive 模式中审查。
- 使用自定义说明引导智能体，随后定制现有的 `quality-checks` 技能，并用它运行单元测试、lint 和类型检查。
- 添加 Playwright Model Context Protocol（MCP）服务器，在真实浏览器中检查筛选功能。
- 创建并选择质量保证（QA）自定义智能体，检查需求、覆盖范围、技能结果和浏览器证据。
- 审查完整的筛选更改，并授权 Agent Merge 处理筛选 PR。
- 探索用于管理上下文、模型、共享以及可选 cloud agent 委派的斜杠命令。

## 已交付的内容

本研讨会有两个 PR 阶段，各自从更新后的 `main` 分支创建独立分支：

1. **星级评分：**在游戏卡片中显示已有的 `starRating`，并明确显示未评分状态。
2. **筛选和质量工作流：**实现筛选、更新说明并将其应用于功能、定制 `quality-checks` 报告、创建 QA 配置，并加入相关测试。

从规划筛选功能到创建其 PR，你一直使用同一对话和分支。为简化研讨会，我们将这些工作合并到同一个 PR 中。

## 不同类型的验证

你通过自动化测试、亲自在浏览器中检查，以及使用 MCP 让 Copilot 在浏览器中探索，验证了代码。`quality-checks` 技能运行单元测试、lint 和类型检查，并按新格式报告结果。QA 智能体将这些结果与需求和测试覆盖范围审查结合起来，再用于 PR。

新增测试应解决实际缺口；QA 运行后不需要新增测试也可能是正确结果。授权合并前，应审查代码和证据；更改后应更新受影响的证据。

## 最佳实践

提供给 Copilot 的上下文和工具会影响它的工作。在本研讨会中，你更新了说明、自定义技能、创建 QA 配置并设置 MCP 服务器。可以在其他对话中复用这些自定义配置，并根据团队需求调整。说明用于设定规范，技能描述可重复执行的任务，自定义智能体定义专门职责，MCP 服务器连接外部工具。应审查实际更改和工具结果，而不能只看智能体摘要。

根据任务选择合适的**模式和模型**。使用 **Plan** 在构建前思考方案，使用 **Interactive** 跟进聚焦的小型更改，并用 **Autopilot** 处理范围明确的任务。常规编辑可选择响应更快的模型，复杂工作则选择能力更强的模型。

上下文仍与基础设施同等重要。清晰说明要构建**什么**、**为什么**构建以及**如何**构建，会显著影响输出结果。

## 继续探索

你已完成核心工作流。还可以了解一些 Copilot CLI 功能：

- `/review`：让代码审查智能体分析更改。
- `/rubber-duck`：讨论问题并获取另一种观点。
- `/fleet`：并行协调独立子任务。
- `/worktree`：隔离单独任务。
- `/delegate`：将任务发送给 Copilot cloud agent。

## 后续步骤

提升工具使用能力的最好方法就是持续使用它！可以用它处理生产代码、个人项目，或者那个想了很多年却一直没开始开发的小应用。与团队分享经验，并向团队学习。一如既往，还可以继续查阅文档。

如果想在终端中扩展 Tailspin Toys，可以继续学习可选的 [Foundry Backer Concierge 系列课程][foundry]。若想比较其他工作环境，可探索 [VS Code 研讨会][vscode]、[GitHub Copilot app 研讨会][app]或 [Copilot cloud agent 研讨会][cloud]。

## 资源

- [关于 GitHub Copilot CLI][about-cli]
- [Copilot CLI 命令参考][cli-reference]
- [自定义 Copilot CLI][customize-cli]
- [使用 Copilot CLI 管理拉取请求][manage-prs]

[previous-lesson]: ../9-cli-power-tools/
[foundry]: ../8-foundry-agent/
[vscode]: ../../vscode/
[app]: ../../app/
[cloud]: ../../cloud/
[about-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[customize-cli]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests

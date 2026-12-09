---
title: "练习 4 - 监控和管理智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

前两节练习中，你让 Copilot cloud agent 执行了三项不同任务，以改进用户体验并添加功能。Cloud agent 虽然异步自主工作，但监控这些任务仍然很重要。

你可以使用多种工具管理分配给 cloud agent 的任务，包括 GitHub.com 上的[智能体页面][agents-page]。在这个 mission control 中，可以查看所有创建了未关闭拉取请求（PR）的智能体任务，查看它们执行的操作，甚至引导进行中的会话。

本课将：

- 浏览智能体页面，监控 cloud agent 任务。
- 引导正在进行的会话，要求添加额外功能。

## 场景

将任务分配给智能体实现高对比度模式后，团队发现现在也是添加浅色模式的好时机。网站样式已经在更新，也在添加切换功能，因此可以顺便纳入浅色模式。你需要引导智能体，同时实现高对比度模式和浅色模式。

## 查看 Copilot cloud agent 任务

查看当前分配给 Copilot cloud agent 的所有任务状态。

1. 打开 [Copilot agents 页面](https://github.com/copilot/agents)。
2. 查看主区域和左侧区域中的任务列表。列表中应包含已分配给 Copilot 的任务，例如：
   - 更新代码文档。
   - 生成用于修改游戏的 API。
   - 为网站添加高对比度模式。
3. 选择一个正在运行的任务，查看 Copilot 已执行的操作，例如：
   - 从存储库检出代码。
   - 为 Copilot 创建环境。
   - 设置 MCP 服务器。
   - 执行完成任务所需的其他步骤。

> [!NOTE]
> 显示的具体步骤会根据 Copilot 的工作状态和执行方式而变化。

4. 还要查看右侧显示的 PR 面板，以便监控 PR 和已更改的文件。

## 引导 cloud agent

了解当前活动任务后，要求 Copilot 在实现高对比度模式时也添加浅色模式切换开关。

1. 选择有关添加高对比度模式的会话。会话标题取决于 Copilot 使用的名称和当前工作状态。

    ![mission control 中的无障碍访问会话](../../../_images/ex6-accessibility-session.png)

2. 观察会话几分钟，直到 Copilot 完成设置并开始工作。出现类似下方的消息时，表示已开始执行。
3. 在 **Steer active session while Copilot is working** 对话框中输入以下提示词：

    ```plaintext
    While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
    ```

    ![智能体页面中 cloud agent 任务的截图，突出显示 Steer active session while Copilot is working 对话框](../../../_images/ex6-steer-cloud-agent-task.png)

4. 按 <kbd>Enter</kbd> 发送提示词。
5. 注意 Copilot 会确认收到提示词，并将它纳入工作流程。

## 让 Copilot 继续工作

与之前一样，Copilot 会继续执行更新后的任务！收到消息时，Copilot 会先完成当前步骤，再将新请求纳入工作流程。

这需要几分钟，可以利用这段时间回顾目前学到和探索的内容。

## 总结与后续步骤

本课介绍了 Copilot agents 页面，这是监控和引导 GitHub Copilot cloud agent 任务的中心位置。通过这个 mission control，可以跟踪所有活动和已完成的任务、审查执行情况，并调整正在进行任务的范围或提供额外指导。

本课介绍了：

- 使用 mission control 和智能体页面监控 cloud agent 任务。
- 重定向正在进行的会话，要求添加额外功能。

Copilot 正在完成无障碍访问功能。接下来[迭代 Copilot 创建的拉取请求][next-lesson]。

## 资源

- [Copilot agents 页面][agents-page]
- [关于自定义智能体][custom-agents]

---

| [← 上一课：自定义智能体][previous-lesson] | [下一课：迭代 Copilot 的工作 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents

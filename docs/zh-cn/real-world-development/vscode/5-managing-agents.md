---
title: "练习 5 - 监控和管理智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

使用 GitHub Copilot 智能体模式时，Copilot 会自主探索代码库、提出更改、编辑文件并运行命令。由于工作会实时在本机执行，VS Code 中的 Copilot Chat 会持续显示每次工具调用和文件编辑。可以直接查看每个差异、接受或拒绝单项更改，并通过后续提示词调整或扩展工作，全程无需离开编辑器。

本练习将：

- 实时监控无障碍访问智能体的工作。
- 审查并接受它提出的文件编辑。
- 在会话进行中引导智能体，添加浅色模式切换。

## 场景

在[练习 4][previous-lesson]中使用的无障碍访问自定义智能体正在实现高对比度模式。工作进行期间，设计团队提出了额外需求：为觉得默认主题过暗的用户添加浅色模式切换。无需从头开始新对话，可以引导现有会话扩展工作范围。

## 监控 Copilot 的进度

Copilot Chat 视图会显示智能体执行的每个步骤，包括探索的文件、运行的命令和提出的编辑。每次文件编辑都会在聊天中以内联差异的形式显示，并提供 **Keep** / **Undo** 控件。

1. 返回练习 4 中打开的 Copilot Chat 视图。
2. 智能体工作时，滚动查看工具调用。你会看到文件读取、文件编辑以及需要运行的终端命令。
3. 智能体提出文件编辑时，差异会以内联方式显示：
   - 选择 **Keep** 接受更改。
   - 选择 **Undo** 撤销更改，让智能体重新尝试。
4. 也可以打开聊天顶部的 **Files changed** 指示器，查看该会话中智能体修改的所有文件。

> [!NOTE]
> 如果工具调用要求授权（例如运行终端命令），智能体会暂停并显示 **Allow** 提示。只批准你认可的命令。

5. 等待智能体完成高对比度模式实现。完成时应会看到总结更改内容的消息。

## 引导智能体添加浅色模式

高对比度模式完成后，在同一对话中添加浅色模式切换。继续当前聊天可保留智能体先前工作的上下文，包括修改的组件、样式方案和本地存储模式。

1. 在 Copilot Chat 输入框中发送以下后续提示词：

    ```plaintext
    Nice work! Now add a light-mode toggle alongside the high-contrast toggle. Light mode should follow the same pattern — persist via local storage and be accessible from the same area of the UI. The user should be able to enable high-contrast and light mode independently.
    ```

2. 智能体会从先前工作继续，探索现有更改并提出浅色模式相关修改。
3. 与高对比度模式一样，逐项审查新编辑，并使用 **Keep** 或 **Undo**。
4. 如果智能体的实现方向不符合预期（例如尝试重构切换 UI），可以选择聊天输入框旁的 **Stop** 按钮停止任务，然后发送补充说明。

> [!TIP]
> 引导进行中的会话通常比从头开始更快。可以用后续提示词提出调整（例如“简化 CSS，改用 CSS 变量，避免重复选择器”）、纠正方向（例如“不要添加第三个切换项，将浅色模式整合到现有设置面板”），或扩展范围（例如“为两个切换项添加键盘快捷键”）。

## 审查工作集

提交更改前，快速检查智能体修改的所有内容。

1. 在 VS Code 中打开 **Source Control** 视图。
2. 查看已更改文件的完整列表。应能看到 Astro 组件、样式和相关测试的更新。
3. 打开部分已更改文件并查看差异。确认其中体现了无障碍访问模式，例如 ARIA 属性、键盘导航、语义化 HTML 和本地存储。
4. 确认无误后，在 Source Control 面板中暂存并提交更改。下一课会发布这些更改。

## 总结与后续步骤

你使用 Copilot Chat 智能体模式监控并引导了正在进行的会话：查看每项文件编辑、接受或拒绝更改，并通过后续提示词扩展工作，同时保留上下文。

本课介绍了：

- 实时监控智能体工作。
- 接受或拒绝单项文件更改。
- 使用后续提示词引导进行中的会话。

下一课将把无障碍访问工作作为拉取请求发布，并审查本练习环境中本地自定义智能体的成果。

## 资源

- [VS Code 中的 Copilot Chat][copilot-chat-vscode]
- [使用智能体模式][agent-mode]

---

| [← 上一课：自定义智能体][previous-lesson] | [下一课：迭代改进 Copilot 的工作 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../4-custom-agents/
[next-lesson]: ../6-iterating/
[copilot-chat-vscode]: https://code.visualstudio.com/docs/copilot/chat/copilot-chat
[agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode

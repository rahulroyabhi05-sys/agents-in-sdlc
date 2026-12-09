---
title: "第 4 课 - 使用自定义说明引导 Copilot"
description: "查看存储库说明、添加文档规范，并将其应用于筛选功能代码。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

使用生成式 AI 时，上下文至关重要。如果任务必须以特定方式完成，就应确保 Copilot 能获取相应指导。[说明文件][instruction-files]不仅描述想要什么代码，也说明代码应如何组织。现在筛选功能已完成，你将探索 Copilot 使用的说明、添加文档规范并将其应用于代码。

本课将：

- 了解存储库说明和路径范围说明文件如何传递给智能体。
- 更新说明文件，确保遵循编码规范。
- 观察说明文件对代码的影响。

## 场景

Tailspin Toys 有一套开发实践指南和要求，包括：

- 注释应解释意图和不明显的决策，而不是复述代码。
- `db/` 和 `src/lib/` 中导出的函数应使用 TSDoc/JSDoc 说明其用途、参数和返回值（包括适用时可注入的 `db` 参数）。
- 可复用 Astro 组件应说明其 `Props` 接口；相关代码更改时，注释也应保持同步。
- 保留现有格式规范和 lint 指南。

通过说明文件，可以确保 Copilot 获取正确的信息，并按照这些实践完成任务。

## 说明文件

自定义说明为 Copilot 提供上下文和偏好设置，帮助它了解你的编码风格和要求。它可以指导 Copilot 提供更相关的建议和代码片段。你可以指定偏好的编码规范、库，甚至希望在代码中使用的注释类型。可以为整个存储库创建说明，也可以针对特定文件类型创建说明，为任务提供上下文。

说明文件分为两种：

- `.github/copilot-instructions.md`：单个说明文件，会随存储库的**每个**请求一起发送给 Copilot。此文件应包含适用于大多数请求的项目级信息。
- `.github/instructions/*.instructions.md`：可针对特定语言、文件类型或任务提供指南。

> [!NOTE]
> 不同环境对其他说明格式的支持情况各异。使用特定格式前，请参阅[自定义说明支持参考][custom-instructions-support]。

## 查看本项目的自定义说明文件

起始项目已包含一组说明文件。在修改前先了解现有内容，之后再查看更改的效果。

1. 返回 Codespace。
2. 在 Codespaces 编辑器（不是终端）中打开 `.github/copilot-instructions.md`。
3. 查看项目简介和编码指导。此文件适用于在此存储库中与 Copilot 的所有交互。
4. 打开 `.github/instructions` 文件夹并浏览其中的文件。你会看到针对 Astro 文件、Drizzle 数据层、测试等内容的说明。
5. 打开 `.github/instructions/unit-tests.instructions.md`。注意顶部的 `applyTo` 字段，它使用 glob 指定适用文件。
6. 打开 `.github/instructions/drizzle.instructions.md`，查看它指向的其他说明文件和项目现有文件。通过这种方式，可以拆分并复用说明，还能提供示例供 Copilot 参考。

## 更新说明文件以符合团队规范

现有文件已经是很好的起点，但仍有缺漏。接下来修改核心文件 `copilot-instructions.md`，确保新生成的 TypeScript 代码包含 TSDoc 注释。

1. 在 `.github/copilot-instructions.md` 中找到 **Code formatting guidance** 部分，约在第 35 行。
2. 在该部分末尾添加以下项目符号：

   ```markdown
   - All new TypeScript should contain TSDocs comments for documentation purposes.
   ```

文件会自动保存。

## 使用更新后的指导

Copilot CLI 会在开始对话时加载存储库说明。保存更新后，退出并恢复筛选功能对话，让 Copilot 在不丢失功能上下文的情况下读取新指导。

1. 如果筛选对话仍处于打开状态，输入 `/exit` 关闭。Copilot CLI 会自动保存对话。
2. 在存储库根目录的 `game-filters-cli` 分支上恢复已保存的对话：

   ```bash
   copilot --resume
   ```

   如果出现提示，请选择筛选对话，并确认当前检出的是 `game-filters-cli` 分支。
3. 要求 Copilot 应用更新后的指导：

   ```plaintext
   We just updated our instructions and code guidance. Can you please update the code you generated to match that guidance?
   ```

4. 输入 `/diff` 并检查已更改的 TypeScript 文件。查看新生成的 TSDoc 注释，并确认其准确说明了代码。

## 总结与后续步骤

你探索了 Copilot CLI 如何读取说明文件中的上下文，并将新规范应用到筛选功能。具体来说，你：

- 了解存储库说明和路径范围说明文件如何传递给智能体。
- 更新了说明文件，确保遵循编码规范。
- 观察了说明文件对代码的影响。

接下来，[自定义并运行可复用的 quality-checks 技能][next-lesson]，确保以一致的方式运行 lint 和测试。

## 资源

- [为 Copilot CLI 添加自定义说明][instruction-files]
- [自定义说明支持][custom-instructions-support]
- [创建自定义说明的最佳实践][instructions-best-practices]
- [Awesome Copilot：说明文件和其他资源合集][awesome-copilot]

[instruction-files]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-custom-instructions
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support
[instructions-best-practices]: https://docs.github.com/copilot/concepts/prompting/response-customization#writing-effective-custom-instructions
[awesome-copilot]: https://awesome-copilot.github.com/
[previous-lesson]: ../3-agent-modes/
[next-lesson]: ../5-agent-skills/

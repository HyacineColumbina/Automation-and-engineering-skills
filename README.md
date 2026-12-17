# 项目自动化与工程化

**`$engineer-project-workflow`** 是一个面向 Codex, deepseek harness 等的中文 Skill，适合需要分阶段交付、核验结果或跨会话接续的项目。

它帮助你和 Codex 先约定交付物与验收方式，再安排当前能执行的工作。遇到缺失材料时，Codex 会标明哪些结论受影响，继续处理其他可以独立验证的部分。

[查看完整工作流](engineer-project-workflow/SKILL.md) · [项目规划模板](engineer-project-workflow/assets/project-workflow-template.md) · [人工审阅模板](engineer-project-workflow/assets/human-review-template.md)

## 安装到 Codex

1. 下载并解压仓库，找到直接包含 `SKILL.md` 的 **`engineer-project-workflow`** 文件夹。
2. 把这个文件夹完整复制到下表中的一个位置。保留其中的 `agents/`、`assets/` 和 `references/`。
3. 在 Codex CLI 或 IDE 扩展中输入 `$`，查找 `engineer-project-workflow`。如果没有出现，检查目录层级并重启 Codex。

| 使用范围 | 复制完成后的入口文件 |
| --- | --- |
| 仅当前项目 | 项目根目录下的 `.agents/skills/engineer-project-workflow/SKILL.md` |
| 当前用户的所有项目 | 用户主目录下的 `.agents/skills/engineer-project-workflow/SKILL.md` |

只需选择一个位置。仓库名是 `automation-engineering-skill`，调用时使用 Skill 内部名称 `engineer-project-workflow`。有关加载位置和调用方式，见 [Codex 官方技能指南](https://learn.chatgpt.com/docs/build-skills)。

## 用一个小项目试用

假设项目里有两份用户指南，分别写给初次安装和升级的用户。你想统一术语、修复失效链接，同时保留两份指南各自适用的版本说明。

### 第一步，先看方案

```text
使用 $engineer-project-workflow，检查 docs/install.md 和 docs/upgrade.md。
目标是统一同一功能的名称，修复失效的相对链接，保留不同版本的操作差异。
本轮只读。请先展示两份指南各自的用途、项目流程图和验收方法。
列出需要我决定的术语冲突，等我确认后再修改文件。
```

下面是一种可能的项目流程。实际分支取决于两份指南的内容。

```mermaid
flowchart TD
    A[核对两份指南的读者和适用版本] --> B[列出术语差异和失效链接]
    B --> C[展示修改范围、保留项和验收方式]
    C --> D{用户确认方案}
    D -->|需要调整| C
    D -->|已确认| E[按版本核对术语并修复可确定的链接]
    E --> F[复查两份指南的术语、链接和版本说明]
    F --> G[交付修改结果、核验依据和剩余问题]
```

这里的人工确认来自示例中的明确要求。希望直接实施时，可以在首次请求中说明可修改的文件和验收条件，省去等待确认的步骤。

### 第二步，确认后实施

```text
我确认上述方案。继续使用 $engineer-project-workflow，按方案修改这两份指南。
只改能从现有资料确定的内容。遇到无法判断的链接目标，保留原文并列出位置。
完成后重新检查两份文件，说明修复了哪些问题、哪些差异有意保留，以及还有哪些未解决。
```

例如，若一个链接的目标文档缺失，交付说明应指出该链接的位置与缺失的材料。其他链接可以继续核验，两份指南中确有必要的版本差异也应保留。

### 在新会话中接续

把上次的进度记录或交付说明附在请求中，或者给出当前环境可以读取的记录位置。

```text
继续使用 $engineer-project-workflow。请对照我提供的上次交付说明和当前文件，
核实哪些结果仍然有效。缺失的目标文档已经补齐，请处理上次保留的链接，
再检查受影响的指南。若仍有未完成项，请给出原因和可直接复制的接续提示词。
```

## 工作方式与边界

| 需要解决的问题 | 对应说明 |
| --- | --- |
| 怎样把“更清晰、更可靠”变成可以检查的要求？ | [需求、证据与项目展开](engineer-project-workflow/references/project-design.md) |
| 发现一处问题后，如何检查其他同类问题？ | [任务拆分与同类问题处理](engineer-project-workflow/references/solution-strategy.md) |
| 有多个版本时，如何识别当前有效文件并从中断处继续？ | [运行、停止与恢复](engineer-project-workflow/references/control-loop.md) |
| 何时展示进度，哪些决定需要人工参与？ | [人机交互与人工审查](engineer-project-workflow/references/human-interaction.md) |

简单问答或单处小改可以直接处理。这个 Skill 提供工作指引和模板，实际读写、检索与验证取决于当前环境可用的工具和授权。它不会自行启动后台任务，也不会在会话结束后持续运行。

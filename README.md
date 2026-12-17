# Engineering Prose Standard · 工程写作与审校

一个遵循 [Agent Skills 规范](https://agentskills.io/specification) 的工程写作与审校技能，适用于支持该规范的 AI 编程助手。它帮助你在精简 README、API 文档、代码注释和 PR 描述时，保留读者做决定所需的条件、时序和失败行为。技能说明用中文编写，输出沿用目标项目的语言和格式。

An [Agent Skill](https://agentskills.io/specification) for editing technical prose without losing the details that change what a reader should do. The instructions are in Chinese. The output follows the project's language and style. [English quick start](#english-quick-start)

## 示例

假设一个导出接口在收到取消请求后仍可能写入文件。

**原文**

> 当用户执行取消操作的时候，系统会向后台工作进程发送取消请求。需要特别注意的是，在后台工作进程确认退出之前，它依然有可能继续写入临时文件，因此调用者应当在收到退出确认之后才能删除该文件。

**精简后**

> 取消操作会请求后台进程停止。进程退出前仍可能写入临时文件，调用者必须等到退出确认后再删除文件。

如果只写“取消后删除临时文件”，调用者就可能在进程仍在写入时删掉它。这个例子展示了为什么要区分请求和完成。

## 安装与调用

核心规则都在 [SKILL.md](SKILL.md) 中，无需额外脚本或模型 API。[agents/openai.yaml](agents/openai.yaml) 提供 Codex 界面上的显示名称和简介，其他工具可直接读取 SKILL.md。

| 工具 | 用户级安装目录 | 显式调用 |
| --- | --- | --- |
| [Codex](https://developers.openai.com/codex/skills/) | `~/.agents/skills/engineering-prose-standard` | `$engineering-prose-standard` |
| [Pi](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/skills.md) | `~/.agents/skills/engineering-prose-standard` | `/skill:engineering-prose-standard` |
| [Claude Code](https://code.claude.com/docs/en/skills) | `~/.claude/skills/engineering-prose-standard` | `/engineering-prose-standard` |

在 macOS 或 Linux 上使用 Git 安装。Codex 和 Pi 可以共用一份，已有同名技能时先检查安装位置，避免重复加载。

```sh
# Codex / Pi
git clone https://github.com/xbsheng/engineering-prose-standard.git "$HOME/.agents/skills/engineering-prose-standard"
```

```sh
# Claude Code
git clone https://github.com/xbsheng/engineering-prose-standard.git "$HOME/.claude/skills/engineering-prose-standard"
```

安装后打开新会话，在技能或命令列表中查找 `engineering-prose-standard`。更新时进入对应的克隆目录，运行 `git pull --ff-only`。

已验证 Codex 和 Pi 能加载本技能。Claude Code 的用法依据官方文档列出。使用其他工具时，将包含 `SKILL.md` 的完整目录放入该工具的技能搜索路径，保留目录名 `engineering-prose-standard`。

## 使用示例

在上表对应的调用命令后加上任务描述。若工具支持自动选择技能，也可以直接描述任务。

**只审阅**

```text
审阅当前分支的 API 文档变更，找出丢失的默认值、重试条件和错误处理说明。给出位置与建议，不改文件。
```

**直接修改**

```text
精简 README 的“快速开始”，核对命令，保留环境要求、成功标志和数据覆盖提示。
```

**撰写草稿**

```text
根据当前 diff 写一份英文 PR 描述，说明用户能看到的变化和实际运行过的测试。只输出草稿。
```

[SKILL.md](SKILL.md) 定义了写作和审校规则。它也适用于故障复盘、命令行报错和界面文案。核对技术行为时，编程助手需要能访问相关实现或你提供的材料。

## English quick start

Clone the repository into the user skills directory listed above for your agent. Codex and Pi can share one installation. Start a new session and append the following request to the invocation shown in the table.

```text
Review the retry policy in README.md against the implementation. Flag any missing limits or exceptions and suggest wording. Leave the files untouched.
```

Codex and Pi have been tested for skill discovery. The Claude Code instructions follow its documentation.

Ask for an edit when you want files changed. Specify the target language if it differs from the source.

## 来源与许可

本项目独立改编自 DeepSeek Harness 的 [dsh-prose-standard](https://github.com/deepseek-ai/deepseek-harness/tree/d87fa15ef2c744cab21b4684eb7bd3d882c36a39/.agents/skills/dsh-prose-standard)。通用版移除了原仓库专用的路径、配套技能和检查命令，按目标项目的约定处理文档与译文。

Independently adapted from DeepSeek Harness for use across projects. Distributed under the [MIT License](LICENSE), with the original DeepSeek copyright notice retained.

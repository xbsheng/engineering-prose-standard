# Engineering Prose Standard · 工程写作与审校

一个用于 Codex 的技术写作技能。它帮助你在精简 README、API 文档、代码注释和 PR 描述时，保留读者做决定所需的条件、时序和失败行为。技能说明用中文编写，输出沿用目标项目的语言和格式。

A Codex skill for editing technical prose without losing the details that change what a reader should do. The instructions are in Chinese. The output follows the project's language and style. [English quick start](#english-quick-start)

## 示例

假设一个导出接口在收到取消请求后仍可能写入文件。

**原文**

> 当用户执行取消操作的时候，系统会向后台工作进程发送取消请求。需要特别注意的是，在后台工作进程确认退出之前，它依然有可能继续写入临时文件，因此调用者应当在收到退出确认之后才能删除该文件。

**精简后**

> 取消操作会请求后台进程停止。进程退出前仍可能写入临时文件，调用者必须等到退出确认后再删除文件。

如果只写“取消后删除临时文件”，调用者就可能在进程仍在写入时删掉它。这个例子展示了为什么要区分请求和完成。

## 安装到 Codex

在装有 Git 的 macOS 或 Linux 上运行以下命令，为当前用户的所有项目安装。若已有同名技能，先确认它的位置，避免重复安装。

```sh
git clone https://github.com/xbsheng/engineering-prose-standard.git "$HOME/.agents/skills/engineering-prose-standard"
```

打开新的 Codex 会话，在技能列表中查找 `engineering-prose-standard`。如果尚未显示，重启 Codex。[Codex 技能目录说明](https://developers.openai.com/codex/skills/)

通过上面的命令安装后，可用以下命令更新。如果本地修改与上游产生分叉，Git 会停止并提示你处理。

```sh
git -C "$HOME/.agents/skills/engineering-prose-standard" pull --ff-only
```

## 使用

在 Codex 中输入 `$engineering-prose-standard` 并说明要处理的文件、差异或段落。也可以让 Codex 根据任务自行选择技能。

**只审阅**

```text
$engineering-prose-standard 审阅当前分支的 API 文档变更，找出丢失的默认值、重试条件和错误处理说明。给出位置与建议，不改文件。
```

**直接修改**

```text
$engineering-prose-standard 精简 README 的“快速开始”，核对命令，保留环境要求、成功标志和数据覆盖提示。
```

**撰写草稿**

```text
$engineering-prose-standard 根据当前 diff 写一份英文 PR 描述，说明用户能看到的变化和实际运行过的测试。只输出草稿。
```

[SKILL.md](SKILL.md) 定义了写作和审校规则。它也适用于故障复盘、命令行报错和界面文案。核对技术行为时，Codex 需要能访问相关实现或你提供的材料。

## English quick start

Run the Git clone command above to install the skill for your user account. In a new Codex session, try the following prompt.

```text
$engineering-prose-standard Review the retry policy in README.md against the implementation. Flag any missing limits or exceptions and suggest wording. Leave the files untouched.
```

Ask for an edit when you want files changed. Specify the target language if it differs from the source.

## 来源与许可

本项目独立改编自 DeepSeek Harness 的 [dsh-prose-standard](https://github.com/deepseek-ai/deepseek-harness/tree/d87fa15ef2c744cab21b4684eb7bd3d882c36a39/.agents/skills/dsh-prose-standard)。通用版移除了原仓库专用的路径、配套技能和检查命令，按目标项目的约定处理文档与译文。

Independently adapted from DeepSeek Harness for use across projects. Distributed under the [MIT License](LICENSE), with the original DeepSeek copyright notice retained.

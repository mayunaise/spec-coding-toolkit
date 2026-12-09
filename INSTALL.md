# 安装 Spec Coding 工具包

将完整的六个 Skill 目录放进你使用的编码工具的用户级 Skill 目录。

| 工具 | 用户级 Skill 目录 |
| --- | --- |
| Codex | `~/.agents/skills/` |
| Claude Code | `~/.claude/skills/` |
| OpenCode | `~/.agents/skills/` |

使用其他支持 Agent Skills 的工具时，选择其文档列出的用户级 Skill 目录。[Codex 的加载位置](https://learn.chatgpt.com/docs/build-skills#where-codex-loads-local-skills) · [Claude Code 的加载位置](https://code.claude.com/docs/en/skills#where-skills-live) · [OpenCode 的加载位置](https://opencode.ai/docs/skills#discovery)

1. 从 [GitHub 仓库](https://github.com/mayunaise/spec-coding-toolkit) 克隆工具包，或使用已有的同一仓库副本。
2. 将 `skills/` 下的 `spec-init`、`spec-workflow`、`spec-investigate`、`spec-plan`、`spec-review` 和 `spec-verify` 复制到所选目录。六个目录放在同一层，各自保留 `SKILL.md` 和随附的参考文件。遇到同名目录时先核对内容，一致的目录可以直接复用，有差异时请安装者决定如何处理。
3. 核对目标目录下有六个 `spec-*/SKILL.md`，在工具中按名称调用 `spec-init`，接入当前项目。[接入示例](README.md#2-接入一个项目)

## 终端命令

下面是在 macOS 或 Linux 上首次安装到 Claude Code 的命令。为 Codex 或 OpenCode 安装时，把命令里的两处 `~/.claude/skills` 换成 `~/.agents/skills`。

```sh
git clone --depth 1 https://github.com/mayunaise/spec-coding-toolkit.git ~/spec-coding-toolkit && mkdir -p ~/.claude/skills && cp -R ~/spec-coding-toolkit/skills/spec-* ~/.claude/skills/
```

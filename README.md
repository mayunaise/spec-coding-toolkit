# Spec Coding 工具包

用 Codex 给已有 Git 仓库做需求开发和缺陷修复。从确认行为和验收条件开始，走到代码改动、Review、测试结果和 PR 草稿。

**安装一套 Skill，各仓库维护自己的项目规则。** 测试命令、设计约束和 PR 要求来自当前项目。

[快速开始](#快速开始) · [六个 Skill](#六个-skill) · [开发流程](#开发流程) · [调用示例](#调用示例) · [目录结构](#目录结构)

## 适用场景

- **刚接手仓库。** 先查改动点的调用方、配置和下游，弄清方案会影响哪些路径，再决定从哪里改。
- **手上有几个方案。** 先确定用户能观察到的验收结果，再用同一组条件比较兼容性、改动范围和回归成本。
- **AI 已经改完代码。** 按需求和实际 diff 找越界改动、缺少依据的兜底和薄弱断言，再运行能验证问题的检查。
- **开发跨了几个会话。** 用任务记录接续已确认的范围和实测结果，随时查看阻塞与下一步。

## 快速开始

### 1. 安装到 Codex

在 macOS 或 Linux 上，把 `spec-coding-toolkit/` 放在便于长期保留的位置。在该目录下运行以下命令。

```bash
toolkit_root="$(pwd -P)"
mkdir -p ~/.agents/skills
for skill_dir in "$toolkit_root"/skills/spec-*; do
    ln -s "$skill_dir" ~/.agents/skills/
done
```

在 Codex 中输入 `$spec-` 或运行 `/skills` 查找入口。把工具包更新到同一路径时，已有链接会指向更新后的文件。[Codex Skill 安装与调用说明](https://learn.chatgpt.com/docs/build-skills#where-codex-loads-local-skills)

### 2. 接入一个项目

在 Codex 中打开要开发的 Git 仓库，发送下面这条请求。

```text
$spec-init 按当前仓库的开发约定接入 Spec Coding 工作流。
```

接入后，从仓库的 `AGENTS.md` 可以打开项目工作流说明，默认位置是 `.spec/project.md`。核对里面的模块边界、测试命令和 PR 要求。项目约定变动时，再运行 `$spec-init` 更新。

### 3. 用一个任务开始

```text
$spec-workflow 修复 worker 首次上报丢失。先确认实际调用顺序和复现条件，修复后从接收端核对首条上报，跑相关回归并准备 PR 草稿。
```

接手已有任务时，把已确认的规格或任务记录交给 `$spec-workflow`，并指定要接续的工作区或 diff。

## 六个 Skill

| Skill | 什么时候用 | 你会拿到什么 |
| --- | --- | --- |
| [`$spec-init`](skills/spec-init/SKILL.md) | 接入新仓库或刷新项目约定。 | 项目工作流说明及 `AGENTS.md` 入口。 |
| [`$spec-workflow`](skills/spec-workflow/SKILL.md) | 开始开发、接续已确认方案、整理 Prompt 或查看进度。 | 完整开发交付改动、验收记录和 PR 草稿。也可指定只交付查证、方案、Prompt 或进度。 |
| [`$spec-investigate`](skills/spec-investigate/SKILL.md) | 不熟悉仓库，或需要核实配置、版本、调用顺序和复现条件。 | 相关源码位置、受影响的调用方、已观察结果和待验证项。 |
| [`$spec-plan`](skills/spec-plan/SKILL.md) | 需求还有歧义，或正在比较实现方向。 | 可观察的验收条件、方案取舍、推荐及实施和回归安排。 |
| [`$spec-review`](skills/spec-review/SKILL.md) | 单独评审工作区 diff、指定提交或 PR。 | 按影响排列的审查发现，附代码位置、触发条件和验证方向。 |
| [`$spec-verify`](skills/spec-verify/SKILL.md) | 补跑验收、核对旧测试证据，或判断能否提 PR。 | 对应当前源码的验收结果、评审阻塞和 PR 就绪结论。 |

## 开发流程

```mermaid
flowchart LR
    S["Specify<br/>确认需求与验收"] --> P["Plan<br/>查证与选方案"]
    P --> T["Tasks<br/>安排改动与检查"]
    T --> I["Implement<br/>编码与自测"]
    I --> V["Verify<br/>Review 与验收"]
    V -->|评审与验收通过| R["PR 草稿"]
    V -->|发现范围内的问题| I
```

日常从 `$spec-workflow` 开始。范围和关键决定明确后，**在 Implement 阶段写代码**。涉及公共行为、兼容性或组件职责的未定选择时，先看方案和取舍。完整开发以当前改动的验收证据和 PR 草稿收尾，提交、推送或发起 PR 按本次任务授权执行。

## 调用示例

### 先比较方案

```text
$spec-workflow 先给方案。围绕 worker 首次上报丢失，比较调整初始化顺序和复用现有初始化入口。用同一组验收条件说明推荐、影响路径和还需要确认的决定。
```

只需核实当前行为时，用 `$spec-investigate` 追查实际入口。收到方案后，可以从同一个主入口继续实现。

### 单独 Review 和验收

```text
$spec-review 审查当前 diff，按已确认的验收条件和仓库约定，给出问题位置、触发条件和实际影响。
$spec-verify 验收当前 diff，从独立 worker 的首次调用开始，在接收端核对上报结果。说明跑了什么、结果对应哪个版本、是否可以提 PR。
```

### 优化 Prompt 或交接

```text
$spec-workflow 只优化这段 Prompt。先查 worker 首次上报丢失的复现条件，接手者交付复现办法和修复方案，交付范围限方案。
$spec-workflow 生成交接 Prompt，带上已确认的方案、当前基线、已跑的回归和待复验项。
```

### 查看开发进度

```text
$spec-workflow 查看进度，显示当前阻塞、验收证据和下一步。
```

下面是首次上报任务在接收端检查运行时可能看到的阶段表。

| 阶段 | 状态 | 依据或下一步 |
| --- | --- | --- |
| 查证 | 已完成 | 已确认独立 worker 的首次调用与配置来源。 |
| 方案 | 已完成 | 已确认 A1，接收端应看到该 worker 的首条上报。 |
| 实现 | 已完成 | 可查看当前 diff 和定向回归。 |
| Review | 已完成 | 已核对受影响的调用方与测试覆盖。 |
| 验收 | 进行中 | 正在检查接收端结果，结果返回后再判断能否提 PR。 |

短任务可在会话中记录进度。需要跨会话接手时，沿用项目的任务记录位置，默认可用 `.spec/tasks/<任务标识>.md`。

## 目录结构

```text
spec-coding-toolkit/
├── README.md
└── skills/
    ├── spec-init/
    ├── spec-workflow/
    ├── spec-investigate/
    ├── spec-plan/
    ├── spec-review/
    └── spec-verify/
```

每个 Skill 目录里的 `SKILL.md` 说明调用场景和交付结果。项目约定和任务记录放在各自的 Git 仓库中。

## 参考

项目接入和 Skill 分工参考了 Vibe Coding Template 的做法。[参考仓库](https://github.com/Philip-Cao-9527/code-note-helper/tree/main/vibe-coding-template)

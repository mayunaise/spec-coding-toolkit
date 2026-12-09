---
name: spec-verify
description: Use when validating acceptance criteria, rerunning affected tests, checking verification evidence, or deciding whether a change is ready for a PR.
---

# 验收当前改动

读取任务规格、项目规则、[共用工程规则](../spec-workflow/references/engineering-rules.md)和当前 [开发记录](../spec-workflow/references/task-record.md)。确认比较基线、实际待交付提交或 diff、相关组件版本和运行环境。独立调用时可直接依据用户给出的验收条件与核实的项目契约。

## 按规格验收

1. **逐项检查。** 按验收编号核对前置条件、操作和预期结果，优先使用项目现有测试入口。缺陷检查应能区分修复前后的行为，重构检查应验证原有契约。跨进程、异步或对外上报的验收在规格指定的接收端观察结果。
2. **核对证据适用范围。** 查看旧测试实际覆盖的条件、源码和环境，按授权重跑受变更影响的条目。为每项记录命令或操作、源码与环境、观察结果和证据位置。正在运行的检查标为进行中，条件变化影响旧结果时标为待复验。
3. **如实交付状态。** 按验收编号给出通过、失败、待验证或受阻的结果。说明失败的触发条件和已知原因，并给出下一步复验办法。环境受限时写清阻塞了哪项验收和需要的实际条件。

## PR 就绪检查

核对当前 diff 的关键验收均有适用的通过证据、对应的 [Review](../spec-review/SKILL.md) 阻塞已解决、PR 草稿已按项目要求准备。用户要求准备 PR 时，按任务授权补齐检查和草稿。仅要求判断时，交付真实的就绪状态及剩余条件。提交、推送和发起 PR 遵循任务授权。

例如原有测试只覆盖分别登记两个小批次时，若 A1 约定接受累计 65 条有效登记，就在当前源码上复现该输入，并检查登记结果。依据各自覆盖范围记录旧 smoke 与本次验收。

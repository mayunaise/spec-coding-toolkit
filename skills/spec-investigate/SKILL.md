---
name: spec-investigate
description: Use when a repository decision depends on actual callers, initialization order, backend configuration, dependency versions, or a reproducible failure.
---

# 查证仓库行为

读取目标仓库规则、项目工作流、[共用工程规则](../spec-workflow/references/engineering-rules.md)和已有规格。确认 checkout、比较基线、相关环境和要查的问题。有验收编号时，指出本次证据覆盖哪一条。

## 查证步骤

1. 从实际入口或失败点向上找可达的调用方，向下追到观察结果的接口或下游。核对当前调用读到的配置、后端、版本和顺序，记录状态由谁创建、持有和释放。
2. 把会改变结论的假设写成可查证的问题，核对实际可达的分支和项目已有保证。跨仓库或外部依赖的判断各自绑定源码版本，并使用对应的一手源码、文档或运行结果。
3. 在授权范围内从真实入口复现缺陷，在结果的接收层记录实际观察。写明触发条件、操作和得到的结果。只读走查可以使用源码与适用的已有实测。

## 证据交付

每个问题或验收编号附适用场景、代码位置、受影响调用方、观察与证据类型。把源码可推出的结论、实际运行结果和待验证推断标明。对仍会改变规格或方案的未知，给出下一步查证动作，或指出需要用户确认的取舍。交付前核对证据落在对应版本与路径。需要接续时，写入 [开发记录](../spec-workflow/references/task-record.md)。

例如查 worker 首次上报，记录首次入口、worker 自己能读到的配置、持有 Client 的进程，以及接收端观察到的首条事件。

# Engineering Values

## Traceable State

状态应携带来源、时间、坐标系、版本、置信度、有效期、权限和失效原因。

## Recoverable Autonomy

自主系统不仅要继续运行，还要识别不确定性、执行安全降级、暂停、恢复，并在必要时请求人工介入。

## Safety Boundaries

高层智能可以提出建议，但不能绕过规划约束、可达性检查、碰撞检查、执行租约、速度限制或 SafeStop。

## Evidence Before Claims

工程结论应区分：已实现代码、CI 验证、合成数据、仿真、数据集回放、真机验证、历史工程经验和未来假设。

## Reproducibility

重要结论应有明确输入、执行方式、指标口径和限制条件。

## Discussion Before Implementation

先明确问题、边界和证据，再选择实现；实现之后持续验证，而不是用复杂度替代证据。
